# Capstone Part 2: Creating the Document Class

## 🎯 Overview

In this part, you'll create a custom document class (`.cls` file) that defines the structure and default formatting of your prospectus.

**Time Required:** 45-60 minutes  
**Difficulty:** Intermediate

## 📋 What You'll Learn

- Structure of a `.cls` file
- Declaring and processing options
- Loading base classes
- Creating custom commands
- Setting up document metadata

## 📝 Step 1: Create the Class File

Create a new file named `kticlass.cls` in your main project folder.

**Location:** `kti_prospectus/kticlass.cls`

### Why a Custom Class?

A custom class allows you to:
- Enforce consistent formatting across documents
- Create reusable templates
- Define institution-specific commands
- Simplify document creation for users

## 🔨 Step 2: File Header

Start your `kticlass.cls` file with this header:

```latex
% ===================================================================
% FILE: kticlass.cls
% DESCRIPTION: Custom document class for Koshi Technical Institute
% AUTHOR: Your Name
% DATE: 2024-01-15
% VERSION: 1.0
% ===================================================================
```

### What This Does
- Documents the file purpose
- Helps others (and future you) understand the file
- Provides version tracking

## 🏗️ Step 3: Class Identification

Add the class identification:

```latex
% --- CLASS IDENTIFICATION ---
\NeedsTeXFormat{LaTeX2e}
\ProvidesClass{kticlass}[2024/01/15 v1.0 KTI Prospectus Class]
```

### Line-by-Line Explanation

**`\NeedsTeXFormat{LaTeX2e}`**
- **What it does:** Specifies this class requires LaTeX2e
- **Why:** Ensures compatibility with modern LaTeX
- **LaTeX2e:** Current version of LaTeX (since 1994)

**`\ProvidesClass{kticlass}[2024/01/15 v1.0 KTI Prospectus Class]`**
- **What it does:** Declares this is a class named "kticlass"
- **kticlass:** Must match filename (without .cls)
- **2024/01/15:** Date in YYYY/MM/DD format
- **v1.0:** Version number
- **KTI Prospectus Class:** Description

## ⚙️ Step 4: Declare Options

Add option declarations:

```latex
% --- OPTIONS ---
% Font size options
\DeclareOption{10pt}{\PassOptionsToClass{10pt}{report}}
\DeclareOption{11pt}{\PassOptionsToClass{11pt}{report}}
\DeclareOption{12pt}{\PassOptionsToClass{12pt}{report}}

% Paper size options
\DeclareOption{a4paper}{\PassOptionsToClass{a4paper}{report}}
\DeclareOption{letterpaper}{\PassOptionsToClass{letterpaper}{report}}

% Binding option (extra left margin for binding)
\newif\if@binding
\DeclareOption{binding}{\@bindingtrue}
\DeclareOption{nobinding}{\@bindingfalse}

% Pass unknown options to base class
\DeclareOption*{\PassOptionsToClass{\CurrentOption}{report}}

% Set default options
\ExecuteOptions{12pt, a4paper, nobinding}

% Process all options
\ProcessOptions\relax
```

### Understanding Options

**What are options?**
Options let users customize the class when they use it:
```latex
\documentclass[12pt, a4paper, binding]{kticlass}
```

**Line-by-Line Breakdown:**

**Font Size Options:**
```latex
\DeclareOption{10pt}{\PassOptionsToClass{10pt}{report}}
```
- **\DeclareOption{10pt}:** When user writes `[10pt]`
- **\PassOptionsToClass{10pt}{report}:** Pass this to report class
- **Why:** We're building on top of report class

**Binding Option:**
```latex
\newif\if@binding
\DeclareOption{binding}{\@bindingtrue}
```
- **\newif\if@binding:** Creates a true/false switch
- **\@bindingtrue:** Sets switch to true
- **Why:** We'll use this later to add extra left margin

**Unknown Options:**
```latex
\DeclareOption*{\PassOptionsToClass{\CurrentOption}{report}}
```
- **\DeclareOption*:** Catches any option we didn't define
- **\CurrentOption:** The option user provided
- **Why:** Allows flexibility for future options

**Default Options:**
```latex
\ExecuteOptions{12pt, a4paper, nobinding}
```
- **What it does:** Sets defaults if user doesn't specify
- **Why:** Sensible defaults for most users

**Process Options:**
```latex
\ProcessOptions\relax
```
- **What it does:** Executes all option declarations
- **\relax:** Tells LaTeX we're done with options
- **Must come after all \DeclareOption commands**

## 📦 Step 5: Load Base Class

Load the report class as our foundation:

```latex
% --- LOAD BASE CLASS ---
\LoadClass{report}
```

### Why Report Class?

**Report class provides:**
- Chapter structure (perfect for prospectus)
- Automatic numbering
- Table of contents support
- Professional formatting

**Alternatives:**
- `article` - No chapters (too simple for us)
- `book` - Two-sided printing (overkill for prospectus)
- `report` - Perfect balance ✓

## 📚 Step 6: Load Required Packages

Add essential packages:

```latex
% --- REQUIRED PACKAGES ---

% Encoding and fonts
\RequirePackage[utf8]{inputenc}
\RequirePackage[T1]{fontenc}

% Page layout
\if@binding
    \RequirePackage[left=1.5in, right=1in, top=1in, bottom=1in]{geometry}
\else
    \RequirePackage[margin=1in, top=1.2in, bottom=1.2in]{geometry}
\fi

% Graphics
\RequirePackage{graphicx}
\graphicspath{{images/}}

% Colors
\RequirePackage{xcolor}

% Tables
\RequirePackage{booktabs}
\RequirePackage{tabularx}
\RequirePackage{array}
\RequirePackage{colortbl}

% Lists
\RequirePackage{enumitem}

% Headers and footers
\RequirePackage{fancyhdr}

% Section formatting
\RequirePackage{titlesec}

% Spacing
\RequirePackage{setspace}

% TikZ for graphics
\RequirePackage{tikz}

% Custom boxes
\RequirePackage{tcolorbox}

% Bibliography
\RequirePackage{natbib}
```

### Understanding Package Loading

**Why \RequirePackage instead of \usepackage?**
- **\RequirePackage:** Works in both classes and packages
- **\usepackage:** Only works in documents
- **In .cls files:** Always use \RequirePackage

**Conditional Geometry:**
```latex
\if@binding
    \RequirePackage[left=1.5in, right=1in, top=1in, bottom=1in]{geometry}
\else
    \RequirePackage[margin=1in, top=1.2in, bottom=1.2in]{geometry}
\fi
```
- **\if@binding:** Checks if binding option was used
- **left=1.5in:** Extra space for binding
- **\else:** If no binding option
- **\fi:** Ends the if statement

**Graphics Path:**
```latex
\graphicspath{{images/}}
```
- **What it does:** Tells LaTeX where to find images
- **Double braces:** Required syntax {{path/}}
- **Why:** Can use `\includegraphics{logo.png}` instead of `\includegraphics{images/logo.png}`

## 🎨 Step 7: Define Colors

Add color definitions:

```latex
% --- COLORS ---
\definecolor{KTIBlue}{RGB}{0, 51, 102}      % Deep navy blue
\definecolor{KTIGold}{RGB}{204, 153, 51}    % Warm gold
\definecolor{KTIGray}{RGB}{128, 128, 128}   % Medium gray
\definecolor{LightGray}{RGB}{240, 240, 240} % Very light gray
```

### Understanding Colors

**RGB Color Model:**
- **R:** Red (0-255)
- **G:** Green (0-255)
- **B:** Blue (0-255)

**Our Colors:**
- **KTIBlue (0, 51, 102):** Professional dark blue for headings
- **KTIGold (204, 153, 51):** Warm accent color
- **KTIGray (128, 128, 128):** For subtle text
- **LightGray (240, 240, 240):** For backgrounds

**How to Use:**
```latex
\textcolor{KTIBlue}{This text is blue}
\colorbox{LightGray}{Highlighted text}
```

## 👤 Step 8: Custom Metadata Commands

Create commands for document information:

```latex
% --- CUSTOM METADATA COMMANDS ---

% College information
\newcommand{\@collegename}{Koshi Technical Institute}
\newcommand{\collegename}[1]{\renewcommand{\@collegename}{#1}}

\newcommand{\@collegeaddress}{Biratnagar-5, Morang District}
\newcommand{\collegeaddress}[1]{\renewcommand{\@collegeaddress}{#1}}

\newcommand{\@collegephone}{+977 021-535678}
\newcommand{\collegephone}[1]{\renewcommand{\@collegephone}{#1}}

\newcommand{\@collegeemail}{info@kti.edu.np}
\newcommand{\collegeemail}[1]{\renewcommand{\@collegeemail}{#1}}

% Affiliation
\newcommand{\@affiliation}{Purbanchal University}
\newcommand{\affiliation}[1]{\renewcommand{\@affiliation}{#1}}

% Academic year
\newcommand{\@academicyear}{2024}
\newcommand{\academicyear}[1]{\renewcommand{\@academicyear}{#1}}
```

### How This Works

**Two-Step Process:**

**Step 1: Internal Storage**
```latex
\newcommand{\@collegename}{Koshi Technical Institute}
```
- **\@collegename:** Internal variable (@ makes it "private")
- **{Koshi Technical Institute}:** Default value
- **Why:** Stores the value for later use

**Step 2: User Command**
```latex
\newcommand{\collegename}[1]{\renewcommand{\@collegename}{#1}}
```
- **\collegename:** Command users can call
- **[1]:** Takes one argument
- **#1:** The argument user provides
- **\renewcommand{\@collegename}{#1}:** Updates internal variable

**Usage in Document:**
```latex
\documentclass{kticlass}
\collegename{Koshi Technical Institute}
\collegeaddress{Biratnagar-5, Morang}
\begin{document}
% Now \@collegename contains "Koshi Technical Institute"
\end{document}
```

## 📄 Step 9: Custom Title Page

Create a custom title page command:

```latex
% --- CUSTOM TITLE PAGE ---
\renewcommand{\maketitle}{
    \begin{titlepage}
        \centering
        \vspace*{1cm}
        
        % College name
        {\Large\bfseries\@collegename\par}
        {\large\@collegeaddress\par}
        \vspace{0.5cm}
        {\large Affiliated with \@affiliation\par}
        \vspace{2cm}
        
        % Document title
        {\Huge\bfseries\color{KTIBlue}\@title\par}
        \vspace{1cm}
        
        % Subtitle if defined
        \ifdef{\@subtitle}{
            {\Large\@subtitle\par}
            \vspace{0.5cm}
        }{}
        
        % Academic year
        {\large Academic Year: \@academicyear\par}
        \vfill
        
        % Contact information
        {\small
        \begin{tabular}{rl}
            Phone: & \@collegephone \\
            Email: & \@collegeemail \\
        \end{tabular}
        \par}
        
        \vspace{1cm}
    \end{titlepage}
}
```

### Understanding the Title Page

**\renewcommand{\maketitle}:**
- **What it does:** Replaces default \maketitle
- **Why:** We want custom formatting

**titlepage Environment:**
```latex
\begin{titlepage}
    ...
\end{titlepage}
```
- **What it does:** Creates a full page for title
- **Automatic:** Page break after

**Vertical Spacing:**
- **\vspace*{1cm}:** Fixed 1cm space (even at page top)
- **\vspace{2cm}:** 2cm space
- **\vfill:** Fill remaining space (pushes content apart)

**Using Our Variables:**
- **\@collegename:** Inserts college name
- **\@title:** Inserts document title (from \title{})
- **\@academicyear:** Inserts academic year

## ✅ Step 10: Complete Class File

Here's your complete `kticlass.cls` file:

```latex
% ===================================================================
% FILE: kticlass.cls
% DESCRIPTION: Custom document class for Koshi Technical Institute
% ===================================================================

\NeedsTeXFormat{LaTeX2e}
\ProvidesClass{kticlass}[2024/01/15 v1.0 KTI Prospectus Class]

% --- OPTIONS ---
\DeclareOption{10pt}{\PassOptionsToClass{10pt}{report}}
\DeclareOption{11pt}{\PassOptionsToClass{11pt}{report}}
\DeclareOption{12pt}{\PassOptionsToClass{12pt}{report}}
\DeclareOption{a4paper}{\PassOptionsToClass{a4paper}{report}}
\DeclareOption{letterpaper}{\PassOptionsToClass{letterpaper}{report}}

\newif\if@binding
\DeclareOption{binding}{\@bindingtrue}
\DeclareOption{nobinding}{\@bindingfalse}

\DeclareOption*{\PassOptionsToClass{\CurrentOption}{report}}
\ExecuteOptions{12pt, a4paper, nobinding}
\ProcessOptions\relax

% --- LOAD BASE CLASS ---
\LoadClass{report}

% --- PACKAGES ---
\RequirePackage[utf8]{inputenc}
\RequirePackage[T1]{fontenc}

\if@binding
    \RequirePackage[left=1.5in, right=1in, top=1in, bottom=1in]{geometry}
\else
    \RequirePackage[margin=1in, top=1.2in, bottom=1.2in]{geometry}
\fi

\RequirePackage{graphicx}
\graphicspath{{images/}}
\RequirePackage{xcolor}
\RequirePackage{booktabs}
\RequirePackage{tabularx}
\RequirePackage{array}
\RequirePackage{colortbl}
\RequirePackage{enumitem}
\RequirePackage{fancyhdr}
\RequirePackage{titlesec}
\RequirePackage{setspace}
\RequirePackage{tikz}
\RequirePackage{tcolorbox}
\RequirePackage{natbib}

% --- COLORS ---
\definecolor{KTIBlue}{RGB}{0, 51, 102}
\definecolor{KTIGold}{RGB}{204, 153, 51}
\definecolor{KTIGray}{RGB}{128, 128, 128}
\definecolor{LightGray}{RGB}{240, 240, 240}

% --- METADATA COMMANDS ---
\newcommand{\@collegename}{Koshi Technical Institute}
\newcommand{\collegename}[1]{\renewcommand{\@collegename}{#1}}

\newcommand{\@collegeaddress}{Biratnagar-5, Morang District}
\newcommand{\collegeaddress}[1]{\renewcommand{\@collegeaddress}{#1}}

\newcommand{\@collegephone}{+977 021-535678}
\newcommand{\collegephone}[1]{\renewcommand{\@collegephone}{#1}}

\newcommand{\@collegeemail}{info@kti.edu.np}
\newcommand{\collegeemail}[1]{\renewcommand{\@collegeemail}{#1}}

\newcommand{\@affiliation}{Purbanchal University}
\newcommand{\affiliation}[1]{\renewcommand{\@affiliation}{#1}}

\newcommand{\@academicyear}{2024}
\newcommand{\academicyear}[1]{\renewcommand{\@academicyear}{#1}}

% --- TITLE PAGE ---
\renewcommand{\maketitle}{
    \begin{titlepage}
        \centering
        \vspace*{1cm}
        
        {\Large\bfseries\@collegename\par}
        {\large\@collegeaddress\par}
        \vspace{0.5cm}
        {\large Affiliated with \@affiliation\par}
        \vspace{2cm}
        
        {\Huge\bfseries\color{KTIBlue}\@title\par}
        \vspace{1cm}
        
        {\large Academic Year: \@academicyear\par}
        \vfill
        
        {\small
        \begin{tabular}{rl}
            Phone: & \@collegephone \\
            Email: & \@collegeemail \\
        \end{tabular}
        \par}
        
        \vspace{1cm}
    \end{titlepage}
}
```

## 🧪 Step 11: Test the Class

Create a simple test file `test.tex`:

```latex
\documentclass{kticlass}

\title{Test Document}
\academicyear{2024}

\begin{document}

\maketitle

\chapter{Test Chapter}
This is a test to verify the class works.

\end{document}
```

**Compile it:**
1. Save both files in same folder
2. Compile `test.tex`
3. Check for errors

**Expected Result:**
- Title page with college information
- Chapter heading
- No errors

## ✅ Verification Checklist

- [ ] kticlass.cls file created
- [ ] All code sections added
- [ ] No syntax errors
- [ ] Test file compiles successfully
- [ ] Title page displays correctly
- [ ] Colors defined
- [ ] Packages load without errors

## 🎯 What's Next?

In **Part 3**, you'll create:
- The style package (`.sty` file)
- Section formatting
- Headers and footers
- Custom environments

## 💡 Key Takeaways

- `.cls` files define document structure
- Options provide flexibility
- Custom commands store metadata
- Base classes provide foundation
- Testing early prevents problems

## 🆘 Troubleshooting

**Error: "File kticlass.cls not found"**
- Ensure file is in same folder as your document
- Check filename spelling (case-sensitive on Linux/Mac)

**Error: "Unknown option"**
- Check \DeclareOption spelling
- Ensure \ProcessOptions\relax is present

**Error: "Undefined control sequence"**
- Check for typos in command names
- Ensure all packages are loaded

---

**Ready to continue?** Proceed to [Part 3: Style Package](part3_style_package.md)

**Need help?** Contact: Vinay Koirala (binaya.koirala@iic.edu.np)
