# Chapter 13: Custom Document Classes (.cls files)

## What is a Document Class?

A document class (`.cls` file) defines the overall structure and default formatting of your document. While style files (`.sty`) add features, class files define the fundamental document type.

### Difference Between .cls and .sty

**Document Class (.cls):**
- Defines document structure (article, book, report)
- Sets default page layout
- Defines section commands
- One per document (you can only use one `\documentclass`)
- Examples: `article.cls`, `book.cls`, `report.cls`

**Style Package (.sty):**
- Adds specific features or styling
- Can use multiple packages
- Loaded with `\usepackage{}`
- Examples: `graphicx.sty`, `xcolor.sty`

### When to Create a Custom Class

Create a custom class when:
- You need a specific document type (thesis, resume, invoice)
- You want to enforce institutional formatting standards
- You're creating templates for repeated use
- You need to modify fundamental document structure

## Creating a Basic Document Class

### Step 1: Understanding the Structure

Every `.cls` file has this basic structure:

```latex
\NeedsTeXFormat{LaTeX2e}
\ProvidesClass{classname}[date description]

% Class options
\DeclareOption{...}{...}
\ProcessOptions\relax

% Load base class
\LoadClass[options]{baseclass}

% Load packages
\RequirePackage{package}

% Define commands and environments
\newcommand{...}{...}
```

Let's break down each part:

### Step 2: File Header

```latex
\NeedsTeXFormat{LaTeX2e}
```
**What it does:** Specifies that this class requires LaTeX2e (the current LaTeX version)
**Why:** Ensures compatibility and prevents errors with older LaTeX versions

```latex
\ProvidesClass{myclass}[2024/01/15 v1.0 My Custom Class]
```
**What it does:** Declares the class name, version, and description
**Breakdown:**
- `myclass` - Class name (must match filename without .cls)
- `2024/01/15` - Date (YYYY/MM/DD format)
- `v1.0` - Version number
- `My Custom Class` - Description

### Step 3: Declaring Options

Options allow users to customize the class:

```latex
\DeclareOption{draft}{
    \PassOptionsToClass{draft}{article}
}

\DeclareOption{final}{
    \PassOptionsToClass{final}{article}
}

\DeclareOption*{
    \PassOptionsToClass{\CurrentOption}{article}
}

\ProcessOptions\relax
```

**Breakdown:**
- `\DeclareOption{optionname}{code}` - Defines what happens when option is used
- `\PassOptionsToClass{option}{class}` - Passes option to base class
- `\DeclareOption*` - Handles unknown options
- `\CurrentOption` - The option being processed
- `\ProcessOptions\relax` - Executes all declared options

### Step 4: Loading Base Class

```latex
\LoadClass[11pt, a4paper]{article}
```

**What it does:** Loads an existing class as foundation
**Common base classes:**
- `article` - For short documents
- `report` - For longer documents
- `book` - For books

**Why use a base class:** Inherit all standard functionality, then customize

### Step 5: Loading Packages

Use `\RequirePackage` instead of `\usepackage` in class files:

```latex
\RequirePackage[utf8]{inputenc}
\RequirePackage[T1]{fontenc}
\RequirePackage{graphicx}
\RequirePackage{xcolor}
```

**Why `\RequirePackage`:** Works in both class and package files, `\usepackage` only works in documents

## Complete Example: Simple Report Class

Let's create a custom class for college reports:

### File: collegereport.cls

```latex
% ===================================================================
% FILE: collegereport.cls
% DESCRIPTION: Custom class for college reports
% AUTHOR: Your Name
% DATE: 2024/01/15
% VERSION: 1.0
% ===================================================================

% --- IDENTIFICATION ---
\NeedsTeXFormat{LaTeX2e}
\ProvidesClass{collegereport}[2024/01/15 v1.0 College Report Class]

% --- PRELIMINARY DECLARATIONS ---
% Declare class options
\DeclareOption{draft}{
    \PassOptionsToClass{draft}{article}
}

\DeclareOption{final}{
    \PassOptionsToClass{final}{article}
}

% Pass unknown options to article class
\DeclareOption*{
    \PassOptionsToClass{\CurrentOption}{article}
}

% Process options
\ProcessOptions\relax

% --- LOAD BASE CLASS ---
\LoadClass[11pt, a4paper]{article}

% --- REQUIRED PACKAGES ---
\RequirePackage[utf8]{inputenc}
\RequirePackage[T1]{fontenc}
\RequirePackage[margin=1in]{geometry}
\RequirePackage{graphicx}
\RequirePackage{xcolor}
\RequirePackage{fancyhdr}
\RequirePackage{titlesec}

% --- DEFINE COLORS ---
\definecolor{primarycolor}{RGB}{0, 51, 102}
\definecolor{secondarycolor}{RGB}{204, 153, 51}

% --- PAGE STYLE ---
\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\small\@title}
\fancyhead[R]{\small\@author}
\fancyfoot[C]{\thepage}
\renewcommand{\headrulewidth}{0.5pt}

% --- SECTION FORMATTING ---
\titleformat{\section}
    {\normalfont\Large\bfseries\color{primarycolor}}
    {\thesection}{1em}{}

\titleformat{\subsection}
    {\normalfont\large\bfseries\color{secondarycolor}}
    {\thesubsection}{1em}{}

% --- CUSTOM TITLE PAGE ---
\renewcommand{\maketitle}{
    \begin{titlepage}
        \centering
        \vspace*{2cm}
        
        {\Huge\bfseries\color{primarycolor}\@title\par}
        \vspace{1cm}
        
        {\Large\@author\par}
        \vspace{0.5cm}
        
        {\large\@date\par}
        \vfill
        
        {\large College Name\par}
        {\large Department Name\par}
    \end{titlepage}
}

% --- END OF CLASS ---
```

### Using the Custom Class

Create a document using your class:

```latex
\documentclass{collegereport}

\title{Research Report on Climate Change}
\author{Rajesh Kumar Sharma}
\date{\today}

\begin{document}

\maketitle

\section{Introduction}
This report examines climate change impacts...

\section{Methodology}
We conducted research using...

\section{Results}
Our findings indicate...

\section{Conclusion}
In conclusion...

\end{document}
```

## Advanced Class Features

### Custom Commands in Classes

Define commands that users of your class can use:

```latex
% Define college name command
\newcommand{\@collegename}{Default College}
\newcommand{\collegename}[1]{\renewcommand{\@collegename}{#1}}

% Define department command
\newcommand{\@department}{Default Department}
\newcommand{\department}[1]{\renewcommand{\@department}{#1}}

% Define supervisor command
\newcommand{\@supervisor}{Not specified}
\newcommand{\supervisor}[1]{\renewcommand{\@supervisor}{#1}}
```

**Usage in document:**
```latex
\documentclass{collegereport}

\title{My Report}
\author{Student Name}
\collegename{Biratnagar Technical College}
\department{Computer Science}
\supervisor{Dr. Prakash Adhikari}

\begin{document}
\maketitle
...
\end{document}
```

### Custom Title Page with More Information

```latex
\renewcommand{\maketitle}{
    \begin{titlepage}
        \centering
        
        % Logo (if available)
        \includegraphics[width=3cm]{logo.png}\\[1cm]
        
        % College name
        {\Large\bfseries\@collegename\par}
        {\large\@department\par}
        \vspace{2cm}
        
        % Title
        {\Huge\bfseries\color{primarycolor}\@title\par}
        \vspace{1cm}
        
        % Subtitle (if defined)
        \ifdef{\@subtitle}{
            {\Large\@subtitle\par}
            \vspace{0.5cm}
        }{}
        
        % Author
        {\large Submitted by:\par}
        {\Large\bfseries\@author\par}
        \vspace{1cm}
        
        % Supervisor
        {\large Supervised by:\par}
        {\Large\@supervisor\par}
        \vfill
        
        % Date
        {\large\@date\par}
    \end{titlepage}
}
```

## Complete Example: Thesis Class

Here's a more complex class for thesis documents:

### File: mythesis.cls

```latex
% ===================================================================
% FILE: mythesis.cls
% DESCRIPTION: Custom thesis class for university submissions
% ===================================================================

\NeedsTeXFormat{LaTeX2e}
\ProvidesClass{mythesis}[2024/01/15 v1.0 Thesis Class]

% --- OPTIONS ---
% Font size options
\DeclareOption{10pt}{\PassOptionsToClass{10pt}{report}}
\DeclareOption{11pt}{\PassOptionsToClass{11pt}{report}}
\DeclareOption{12pt}{\PassOptionsToClass{12pt}{report}}

% Paper size options
\DeclareOption{a4paper}{\PassOptionsToClass{a4paper}{report}}
\DeclareOption{letterpaper}{\PassOptionsToClass{letterpaper}{report}}

% Binding options
\newif\if@binding
\DeclareOption{binding}{\@bindingtrue}
\DeclareOption{nobinding}{\@bindingfalse}

% Default options
\ExecuteOptions{12pt, a4paper, nobinding}

% Process options
\ProcessOptions\relax

% --- LOAD BASE CLASS ---
\LoadClass{report}

% --- PACKAGES ---
\RequirePackage[utf8]{inputenc}
\RequirePackage[T1]{fontenc}
\RequirePackage{graphicx}
\RequirePackage{xcolor}
\RequirePackage{fancyhdr}
\RequirePackage{titlesec}
\RequirePackage{tocloft}
\RequirePackage{setspace}

% --- PAGE GEOMETRY ---
\if@binding
    \RequirePackage[left=1.5in, right=1in, top=1in, bottom=1in]{geometry}
\else
    \RequirePackage[margin=1in]{geometry}
\fi

% --- LINE SPACING ---
\onehalfspacing

% --- COLORS ---
\definecolor{thesisblue}{RGB}{0, 51, 102}
\definecolor{thesisgold}{RGB}{204, 153, 51}

% --- CHAPTER FORMATTING ---
\titleformat{\chapter}[display]
    {\normalfont\huge\bfseries\color{thesisblue}}
    {\chaptertitlename\ \thechapter}{20pt}{\Huge}

\titleformat{\section}
    {\normalfont\Large\bfseries\color{thesisblue}}
    {\thesection}{1em}{}

% --- HEADERS AND FOOTERS ---
\pagestyle{fancy}
\fancyhf{}
\fancyhead[LE,RO]{\thepage}
\fancyhead[LO]{\nouppercase{\rightmark}}
\fancyhead[RE]{\nouppercase{\leftmark}}
\renewcommand{\headrulewidth}{0.5pt}

% Plain style for chapter pages
\fancypagestyle{plain}{
    \fancyhf{}
    \fancyfoot[C]{\thepage}
    \renewcommand{\headrulewidth}{0pt}
}

% --- CUSTOM COMMANDS ---
\newcommand{\@university}{University Name}
\newcommand{\university}[1]{\renewcommand{\@university}{#1}}

\newcommand{\@faculty}{Faculty Name}
\newcommand{\faculty}[1]{\renewcommand{\@faculty}{#1}}

\newcommand{\@department}{Department Name}
\newcommand{\department}[1]{\renewcommand{\@department}{#1}}

\newcommand{\@degree}{Degree Name}
\newcommand{\degree}[1]{\renewcommand{\@degree}{#1}}

\newcommand{\@supervisor}{Supervisor Name}
\newcommand{\supervisor}[1]{\renewcommand{\@supervisor}{#1}}

\newcommand{\@submissiondate}{\today}
\newcommand{\submissiondate}[1]{\renewcommand{\@submissiondate}{#1}}

% --- TITLE PAGE ---
\renewcommand{\maketitle}{
    \begin{titlepage}
        \centering
        
        % University name
        {\Large\bfseries\@university\par}
        {\large\@faculty\par}
        {\large\@department\par}
        \vspace{2cm}
        
        % Title
        {\Huge\bfseries\color{thesisblue}\@title\par}
        \vspace{2cm}
        
        % Thesis statement
        {\large A thesis submitted in partial fulfillment of the\\
        requirements for the degree of\par}
        \vspace{0.5cm}
        {\Large\bfseries\@degree\par}
        \vspace{2cm}
        
        % Author
        {\large by\par}
        {\Large\bfseries\@author\par}
        \vspace{1cm}
        
        % Supervisor
        {\large Supervised by\par}
        {\Large\@supervisor\par}
        \vfill
        
        % Date
        {\large\@submissiondate\par}
    \end{titlepage}
}

% --- ABSTRACT ENVIRONMENT ---
\newenvironment{abstract}{
    \chapter*{Abstract}
    \addcontentsline{toc}{chapter}{Abstract}
}{
    \clearpage
}

% --- ACKNOWLEDGMENTS ENVIRONMENT ---
\newenvironment{acknowledgments}{
    \chapter*{Acknowledgments}
    \addcontentsline{toc}{chapter}{Acknowledgments}
}{
    \clearpage
}

% --- DEDICATION ENVIRONMENT ---
\newenvironment{dedication}{
    \clearpage
    \thispagestyle{empty}
    \vspace*{\fill}
    \begin{center}
    \itshape
}{
    \end{center}
    \vspace*{\fill}
    \clearpage
}
```

### Using the Thesis Class

```latex
\documentclass[12pt, a4paper, binding]{mythesis}

% Document information
\title{Machine Learning Applications in Agriculture}
\author{Sita Kumari Thapa}
\university{Tribhuvan University}
\faculty{Institute of Engineering}
\department{Department of Computer Science}
\degree{Master of Science in Computer Science}
\supervisor{Dr. Ram Prasad Sharma}
\submissiondate{January 2024}

\begin{document}

% --- FRONT MATTER ---
\frontmatter

\maketitle

\begin{dedication}
To my parents and teachers
\end{dedication}

\begin{acknowledgments}
I would like to thank my supervisor, Dr. Ram Prasad Sharma,
for his guidance and support throughout this research...
\end{acknowledgments}

\begin{abstract}
This thesis explores the application of machine learning
techniques in agricultural prediction systems...
\end{abstract}

\tableofcontents
\listoffigures
\listoftables

% --- MAIN MATTER ---
\mainmatter

\chapter{Introduction}
Agriculture is a vital sector...

\chapter{Literature Review}
Previous research has shown...

\chapter{Methodology}
This research employs...

\chapter{Results and Discussion}
Our findings indicate...

\chapter{Conclusion}
In conclusion...

% --- BACK MATTER ---
\backmatter

\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

## Class File Best Practices

### 1. Documentation

Always include comprehensive comments:

```latex
% ===================================================================
% CLASS DOCUMENTATION
% ===================================================================
% This class provides formatting for college reports
%
% OPTIONS:
%   draft    - Draft mode with placeholder images
%   final    - Final mode (default)
%   binding  - Extra left margin for binding
%
% COMMANDS:
%   \collegename{name}   - Set college name
%   \department{name}    - Set department
%   \supervisor{name}    - Set supervisor
%
% EXAMPLE USAGE:
%   \documentclass[binding]{collegereport}
%   \title{My Report}
%   \author{Student Name}
%   \collegename{Biratnagar College}
%   \begin{document}
%   \maketitle
%   ...
%   \end{document}
% ===================================================================
```

### 2. Provide Defaults

Always set sensible defaults:

```latex
\newcommand{\@collegename}{College Name}
\newcommand{\@department}{Department Name}
\newcommand{\@supervisor}{Not Specified}
```

### 3. Error Checking

Add error messages for required information:

```latex
\AtBeginDocument{
    \@ifundefined{@supervisor}{
        \ClassWarning{mythesis}{No supervisor specified. Use \supervisor{name}}
    }{}
}
```

### 4. Compatibility

Test with common packages:

```latex
% Ensure compatibility with hyperref
\AtEndOfClass{
    \@ifpackageloaded{hyperref}{
        \hypersetup{
            colorlinks=true,
            linkcolor=thesisblue
        }
    }{}
}
```

## Practice Exercises

### Exercise 1: Simple Class
Create a class file for lab reports with:
- Custom title page
- Colored section headings
- Header with report title

### Exercise 2: Resume Class
Create a resume class with:
- Custom commands for contact info
- Section formatting for experience, education
- No page numbers

### Exercise 3: Invoice Class
Create an invoice class with:
- Company information commands
- Custom table for items
- Automatic total calculation

## Common Issues and Solutions

### Issue 1: Class Not Found
**Problem:** `File 'myclass.cls' not found`
**Solution:** 
- Ensure .cls file is in same directory as .tex file
- Or install in local texmf tree
- Check filename matches `\documentclass{}`

### Issue 2: Option Conflicts
**Problem:** Options not working as expected
**Solution:**
- Use `\ExecuteOptions{}` for defaults
- Process options with `\ProcessOptions\relax`
- Check option order

### Issue 3: Package Load Order
**Problem:** Package conflicts or errors
**Solution:**
- Load packages in correct order
- Some packages must load last (hyperref)
- Use `\RequirePackage` not `\usepackage`

## Key Takeaways

- `.cls` files define document structure
- Use `\NeedsTeXFormat` and `\ProvidesClass`
- Load base class with `\LoadClass`
- Use `\RequirePackage` for packages
- Define options with `\DeclareOption`
- Create custom commands for user input
- Always provide documentation
- Test thoroughly with different options

## Next Steps

In Chapter 14, you'll learn about:
- Splitting documents into multiple files
- Using `\input` and `\include`
- Managing large projects
- Modular document structure

---

**Continue to:** [Chapter 14: Modular Documents](chapter_14_modular_documents.md)
