# Chapter 8: Custom Styling with .sty Files

## What is a Style File?

A style file (`.sty`) is a separate file containing all your formatting and styling commands. This separates content from presentation.

### Benefits

- **Reusability:** Use the same style across multiple documents
- **Maintainability:** Update styling in one place
- **Cleaner Code:** Keep content files focused on content
- **Collaboration:** Share styles with team members
- **Consistency:** Ensure uniform appearance

## Creating a Style File

### Step 1: Create the File

Create a new file with `.sty` extension, e.g., `mystyle.sty`

### Step 2: Declare the Package

Every style file starts with:

```latex
\ProvidesPackage{mystyle}
```

**Important:** Package name must match filename (without `.sty`)

### Step 3: Add Your Styling

```latex
% mystyle.sty
\ProvidesPackage{mystyle}

% Load required packages
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{xcolor}

% Define colors
\definecolor{myblue}{RGB}{0, 51, 102}
\definecolor{mygold}{RGB}{204, 153, 51}

% Custom commands
\newcommand{\highlight}[1]{\textcolor{myblue}{\textbf{#1}}}
```

### Step 4: Use in Your Document

```latex
% document.tex
\documentclass{article}
\usepackage{mystyle}  % Load your style file

\begin{document}
This is \highlight{important text}.
\end{document}
```

## Style File Structure

### Recommended Organization

```latex
% ===================================================================
% FILE: mystyle.sty
% DESCRIPTION: Custom style for my documents
% AUTHOR: Your Name
% DATE: 2024-01-15
% ===================================================================

\ProvidesPackage{mystyle}

% --- 1. REQUIRED PACKAGES ---
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{graphicx}
\usepackage{xcolor}

% --- 2. PAGE LAYOUT ---
\usepackage[margin=1in]{geometry}

% --- 3. COLORS ---
\definecolor{primarycolor}{RGB}{0, 51, 102}
\definecolor{accentcolor}{RGB}{204, 153, 51}

% --- 4. FONTS ---
\usepackage{helvet}
\renewcommand{\familydefault}{\sfdefault}

% --- 5. SECTION FORMATTING ---
\usepackage{titlesec}
\titleformat{\section}
  {\normalfont\Large\bfseries\color{primarycolor}}
  {\thesection}{1em}{}

% --- 6. CUSTOM COMMANDS ---
\newcommand{\highlight}[1]{\textcolor{primarycolor}{\textbf{#1}}}

% --- 7. CUSTOM ENVIRONMENTS ---
\usepackage{tcolorbox}
\newenvironment{notebox}{%
  \begin{tcolorbox}[colback=gray!10, colframe=primarycolor]
}{%
  \end{tcolorbox}
}

\endinput  % End of style file
```

## Custom Commands

### Creating Commands

```latex
\newcommand{\commandname}[num_args]{definition}
```

### Examples

**Simple command (no arguments):**
```latex
\newcommand{\companyname}{Acme Corporation}
```

Usage: `\companyname` → "Acme Corporation"

**Command with one argument:**
```latex
\newcommand{\important}[1]{\textcolor{red}{\textbf{#1}}}
```

Usage: `\important{Critical}` → **Critical** (in red)

**Command with multiple arguments:**
```latex
\newcommand{\colortext}[2]{\textcolor{#1}{#2}}
```

Usage: `\colortext{blue}{Hello}` → Hello (in blue)

**Command with optional argument:**
```latex
\newcommand{\heading}[2][blue]{\textcolor{#1}{\Large\textbf{#2}}}
```

Usage:
- `\heading{Title}` → Title in blue (default)
- `\heading[red]{Title}` → Title in red

## Custom Environments

### Creating Environments

```latex
\newenvironment{name}[args]{begin-code}{end-code}
```

### Examples

**Simple environment:**
```latex
\newenvironment{important}{%
  \begin{center}
  \textbf{IMPORTANT:}
}{%
  \end{center}
}
```

Usage:
```latex
\begin{important}
This is important information.
\end{important}
```

**Environment with argument:**
```latex
\usepackage{tcolorbox}

\newenvironment{colorbox}[1]{%
  \begin{tcolorbox}[colback=#1!10, colframe=#1]
}{%
  \end{tcolorbox}
}
```

Usage:
```latex
\begin{colorbox}{blue}
Content in blue box.
\end{colorbox}
```

## Complete Style File Example

```latex
% ===================================================================
% FILE: professional.sty
% DESCRIPTION: Professional document style
% ===================================================================

\ProvidesPackage{professional}

% --- PACKAGES ---
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[margin=1in, top=1.2in, bottom=1.2in]{geometry}
\usepackage{graphicx}
\usepackage{xcolor}
\usepackage{titlesec}
\usepackage{fancyhdr}
\usepackage{tcolorbox}
\usepackage{enumitem}

% --- COLORS ---
\definecolor{primaryblue}{RGB}{0, 51, 102}
\definecolor{accentgold}{RGB}{204, 153, 51}
\definecolor{lightgray}{RGB}{240, 240, 240}

% --- FONTS ---
\usepackage{helvet}
\renewcommand{\familydefault}{\sfdefault}

% --- SECTIONS ---
\titleformat{\section}
  {\normalfont\Large\bfseries\color{primaryblue}}
  {\thesection}{1em}{}

\titleformat{\subsection}
  {\normalfont\large\bfseries\color{accentgold}}
  {\thesubsection}{1em}{}

% --- HEADERS AND FOOTERS ---
\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\small\textcolor{gray}{Document Title}}
\fancyhead[R]{\small\textcolor{gray}{\leftmark}}
\fancyfoot[C]{\thepage}
\renewcommand{\headrulewidth}{0.5pt}
\renewcommand{\headrule}{\hbox to\headwidth{\color{primaryblue}\leaders\hrule height \headrulewidth\hfill}}

% --- LISTS ---
\setlist[itemize]{label=\textcolor{accentgold}{$\bullet$}}
\setlist[enumerate]{label=\textcolor{primaryblue}{\arabic*.}}

% --- CUSTOM COMMANDS ---
\newcommand{\highlight}[1]{\textcolor{primaryblue}{\textbf{#1}}}
\newcommand{\accent}[1]{\textcolor{accentgold}{\textit{#1}}}

% --- CUSTOM ENVIRONMENTS ---
\newenvironment{infobox}[1]{%
  \begin{tcolorbox}[colback=lightgray, colframe=primaryblue, title=#1]
}{%
  \end{tcolorbox}
}

\newenvironment{warningbox}{%
  \begin{tcolorbox}[colback=yellow!10, colframe=red, title=Warning]
}{%
  \end{tcolorbox}
}

\endinput
```

### Using the Style File

```latex
\documentclass[11pt, a4paper]{article}
\usepackage{professional}

\title{My Professional Document}
\author{John Doe}
\date{\today}

\begin{document}

\maketitle

\section{Introduction}

This document uses \highlight{custom styling} with \accent{accent colors}.

\begin{infobox}{Important Information}
This is an information box with a custom title.
\end{infobox}

\begin{warningbox}
This is a warning box.
\end{warningbox}

\section{Features}

\begin{itemize}
    \item Custom colors
    \item Styled sections
    \item Professional headers
    \item Custom commands
\end{itemize}

\end{document}
```

## Package Options

### Adding Options to Your Style

```latex
\ProvidesPackage{mystyle}

% Declare options
\DeclareOption{blue}{\def\@colorscheme{blue}}
\DeclareOption{red}{\def\@colorscheme{red}}
\DeclareOption*{\PackageWarning{mystyle}{Unknown option '\CurrentOption'}}

% Process options
\ProcessOptions\relax

% Use options
\ifx\@colorscheme\undefined
  \definecolor{maincolor}{RGB}{0, 51, 102}  % Default blue
\else
  \ifnum\pdfstrcmp{\@colorscheme}{red}=0
    \definecolor{maincolor}{RGB}{220, 53, 69}  % Red
  \fi
\fi
```

Usage:
```latex
\usepackage[red]{mystyle}  % Use red color scheme
```

## Best Practices

1. **Document Your Style:**
   - Add comments explaining each section
   - Include usage examples
   - List required packages

2. **Use Meaningful Names:**
   - `\highlight` not `\hl`
   - `\infobox` not `\ib`

3. **Provide Defaults:**
   - Set sensible default values
   - Allow customization through options

4. **Test Thoroughly:**
   - Test with different document classes
   - Check compatibility with common packages

5. **Version Control:**
   - Add version number and date
   - Document changes

## Practice Exercises

### Exercise 1: Basic Style File
Create a style file with:
- 2 custom colors
- Colored section headings
- One custom command

### Exercise 2: Complete Style
Create a comprehensive style file with:
- Page layout settings
- Custom colors
- Section formatting
- Header/footer
- 2 custom commands
- 1 custom environment

### Exercise 3: Reusable Style
Create a style file for:
- Academic papers
- Include title page formatting
- Bibliography style
- Figure/table captions

## Key Takeaways

- Style files separate content from formatting
- Use `.sty` extension
- Start with `\ProvidesPackage{name}`
- End with `\endinput`
- `\newcommand` creates custom commands
- `\newenvironment` creates custom environments
- Organize code into logical sections
- Document your style file thoroughly

## Next Steps

In Chapter 9, you'll learn about:
- Page layout and geometry
- Headers and footers with fancyhdr
- Watermarks
- Multi-column layouts

---

**Continue to:** [Chapter 9: Page Layout](chapter_09_page_layout.md)
