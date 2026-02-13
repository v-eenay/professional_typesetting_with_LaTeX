# Capstone Part 3: Creating the Style Package

## 🎯 Overview

In this part, you'll create a custom style package (`.sty` file) that handles all the visual styling of your prospectus.

**Time Required:** 45-60 minutes  
**Difficulty:** Intermediate

## 📋 What You'll Learn

- Structure of a `.sty` file
- Section and heading formatting
- Headers and footers design
- Custom environments
- List customization
- Table styling

## 📝 Step 1: Create the Style File

Create a new file named `ktistyle.sty` in your main project folder.

**Location:** `kti_prospectus/ktistyle.sty`

### Why a Separate Style File?

**Benefits:**
- **Separation of concerns:** Content in `.tex`, styling in `.sty`
- **Reusability:** Use same style for multiple documents
- **Maintainability:** Update styling in one place
- **Cleaner code:** Main document stays focused on content

## 🏗️ Step 2: Package Declaration

Start your `ktistyle.sty` file:

```latex
% ===================================================================
% FILE: ktistyle.sty
% DESCRIPTION: Custom style package for KTI Prospectus
% AUTHOR: Your Name
% DATE: 2024-01-15
% VERSION: 1.0
% ===================================================================

\ProvidesPackage{ktistyle}[2024/01/15 v1.0 KTI Style Package]
```

### Understanding Package Declaration

**`\ProvidesPackage{ktistyle}[...]`**
- **What it does:** Declares this is a package named "ktistyle"
- **ktistyle:** Must match filename (without .sty)
- **Date and version:** For tracking changes
- **Why:** Tells LaTeX this is a loadable package

## 🎨 Step 3: Section Formatting

Add section styling using `titlesec` package:

```latex
% --- SECTION FORMATTING ---
\RequirePackage{titlesec}

% Chapter formatting
\titleformat{\chapter}[display]
    {\normalfont\huge\bfseries\color{KTIBlue}}
    {\chaptertitlename\ \thechapter}{20pt}{\Huge}

% Section formatting
\titleformat{\section}
    {\normalfont\Large\bfseries\color{KTIBlue}}
    {\thesection}{1em}{}

% Subsection formatting
\titleformat{\subsection}
    {\normalfont\large\bfseries\color{KTIGold}}
    {\thesubsection}{1em}{}

% Subsubsection formatting
\titleformat{\subsubsection}
    {\normalfont\normalsize\bfseries\color{KTIGray}}
    {\thesubsubsection}{1em}{}
```

### Line-by-Line Explanation

**Chapter Formatting:**
```latex
\titleformat{\chapter}[display]
    {\normalfont\huge\bfseries\color{KTIBlue}}
    {\chaptertitlename\ \thechapter}{20pt}{\Huge}
```

Breaking it down:
- **\titleformat{\chapter}:** Format chapter headings
- **[display]:** Display style (title on separate line from number)
- **{\normalfont\huge\bfseries\color{KTIBlue}}:** Font settings
  - `\normalfont` - Reset to default font
  - `\huge` - Very large size
  - `\bfseries` - Bold weight
  - `\color{KTIBlue}` - Blue color
- **{\chaptertitlename\ \thechapter}:** Label format
  - `\chaptertitlename` - "Chapter" text
  - `\ ` - Space
  - `\thechapter` - Chapter number
- **{20pt}:** Space between number and title
- **{\Huge}:** Title text size

**Section Formatting:**
```latex
\titleformat{\section}
    {\normalfont\Large\bfseries\color{KTIBlue}}
    {\thesection}{1em}{}
```

- **\Large:** Large size (smaller than chapter)
- **\thesection:** Section number (1, 2, 3...)
- **{1em}:** 1em space between number and title
- **{}:** No code before title

## 📏 Step 4: Section Spacing

Add spacing control:

```latex
% --- SECTION SPACING ---

% Chapter spacing
\titlespacing*{\chapter}
    {0pt}  % Left margin
    {50pt} % Space before
    {40pt} % Space after

% Section spacing
\titlespacing{\section}
    {0pt}  % Left margin
    {14pt plus 2pt minus 2pt}  % Space before (flexible)
    {6pt plus 2pt minus 2pt}   % Space after (flexible)

% Subsection spacing
\titlespacing{\subsection}
    {0pt}  % Left margin
    {12pt plus 2pt minus 2pt}  % Space before
    {4pt plus 2pt minus 2pt}   % Space after
```

### Understanding Flexible Spacing

**`{14pt plus 2pt minus 2pt}`**
- **14pt:** Base spacing
- **plus 2pt:** Can stretch up to 16pt
- **minus 2pt:** Can shrink down to 12pt
- **Why:** LaTeX adjusts for optimal page breaks

## 📄 Step 5: Headers and Footers

Configure page headers and footers:

```latex
% --- HEADERS AND FOOTERS ---
\RequirePackage{fancyhdr}

% Set page style
\pagestyle{fancy}
\fancyhf{}  % Clear all headers and footers

% Header configuration
\fancyhead[LE,RO]{\small\thepage}  % Page number: Left on Even, Right on Odd
\fancyhead[LO]{\small\nouppercase{\rightmark}}  % Section on odd pages
\fancyhead[RE]{\small\nouppercase{\leftmark}}   % Chapter on even pages

% Footer configuration
\fancyfoot[C]{\small\textcolor{KTIGray}{Koshi Technical Institute}}

% Header/footer rules
\renewcommand{\headrulewidth}{0.5pt}
\renewcommand{\footrulewidth}{0.5pt}

% Colored rules
\renewcommand{\headrule}{
    \hbox to\headwidth{\color{KTIBlue}\leaders\hrule height \headrulewidth\hfill}
}

\renewcommand{\footrule}{
    \hbox to\headwidth{\color{KTIBlue}\leaders\hrule height \footrulewidth\hfill}
}

% Plain style for chapter pages
\fancypagestyle{plain}{
    \fancyhf{}
    \fancyfoot[C]{\small\thepage}
    \renewcommand{\headrulewidth}{0pt}
    \renewcommand{\footrulewidth}{0pt}
}
```

### Understanding Headers/Footers

**Page Sections:**
- **L:** Left
- **C:** Center
- **R:** Right
- **E:** Even pages
- **O:** Odd pages

**Examples:**
- **LE:** Left on Even pages
- **RO:** Right on Odd pages
- **LO:** Left on Odd pages

**Special Commands:**
- **\leftmark:** Current chapter name
- **\rightmark:** Current section name
- **\nouppercase:** Don't capitalize
- **\thepage:** Page number

## 🎁 Step 6: Custom Environments

Create reusable styled boxes:

```latex
% --- CUSTOM ENVIRONMENTS ---
\RequirePackage{tcolorbox}

% Info box (blue)
\newtcolorbox{infobox}[1][]{
    colback=KTIBlue!5,
    colframe=KTIBlue,
    fonttitle=\bfseries,
    title=#1,
    arc=3mm,
    boxrule=1pt
}

% Highlight box (gold)
\newtcolorbox{highlightbox}[1][]{
    colback=KTIGold!10,
    colframe=KTIGold,
    fonttitle=\bfseries,
    title=#1,
    arc=3mm,
    boxrule=1pt
}

% Note box (gray)
\newtcolorbox{notebox}[1][]{
    colback=LightGray,
    colframe=KTIGray,
    fonttitle=\bfseries,
    title=#1,
    arc=3mm,
    boxrule=1pt
}
```

### Understanding tcolorbox

**`\newtcolorbox{infobox}[1][]`**
- **\newtcolorbox:** Creates new colored box environment
- **{infobox}:** Name of environment
- **[1]:** Takes one argument (the title)
- **[]:** Argument is optional

**Options:**
- **colback:** Background color
- **colframe:** Border color
- **fonttitle:** Title font style
- **title=#1:** Title from argument
- **arc:** Corner rounding (3mm = slightly rounded)
- **boxrule:** Border thickness

**Usage:**
```latex
\begin{infobox}[Important Information]
This is important content.
\end{infobox}
```

## 📋 Step 7: List Customization

Style lists with custom bullets and numbers:

```latex
% --- LIST CUSTOMIZATION ---
\RequirePackage{enumitem}

% Itemize (bullet) lists
\setlist[itemize]{
    label=\textcolor{KTIGold}{$\bullet$},
    leftmargin=*,
    itemsep=3pt,
    parsep=0pt
}

% Enumerate (numbered) lists
\setlist[enumerate]{
    label=\textcolor{KTIBlue}{\arabic*.},
    leftmargin=*,
    itemsep=3pt,
    parsep=0pt
}

% Description lists
\setlist[description]{
    font=\bfseries\color{KTIBlue},
    leftmargin=2em,
    itemsep=3pt
}
```

### List Options Explained

**Common Options:**
- **label:** What appears before each item
- **leftmargin=*:** Auto-calculate left margin
- **itemsep:** Space between items
- **parsep:** Space between paragraphs in items

**Label Formats:**
- **\arabic*:** 1, 2, 3...
- **\alph*:** a, b, c...
- **\roman*:** i, ii, iii...
- **$\bullet$:** Bullet symbol (needs math mode)

## 📊 Step 8: Table Styling

Create professional table formatting:

```latex
% --- TABLE STYLING ---
\RequirePackage{booktabs}
\RequirePackage{array}
\RequirePackage{colortbl}

% Increase row height
\renewcommand{\arraystretch}{1.3}

% Custom table rules
\newcommand{\ktitoprule}{
    \arrayrulecolor{KTIBlue}\specialrule{1.2pt}{0pt}{0pt}
}

\newcommand{\ktimidrule}{
    \arrayrulecolor{KTIGray}\specialrule{0.5pt}{0pt}{0pt}
}

\newcommand{\ktibottomrule}{
    \arrayrulecolor{KTIBlue}\specialrule{1.2pt}{0pt}{0pt}
}

% Table colors
\definecolor{TableHeader}{RGB}{0, 51, 102}
\definecolor{TableRowAlt}{RGB}{235, 241, 250}
```

### Table Commands Explained

**\arraystretch:**
```latex
\renewcommand{\arraystretch}{1.3}
```
- **What it does:** Increases row height by 30%
- **Default:** 1.0 (tight)
- **1.3:** More breathing room
- **Why:** Makes tables more readable

**Custom Rules:**
```latex
\newcommand{\ktitoprule}{
    \arrayrulecolor{KTIBlue}\specialrule{1.2pt}{0pt}{0pt}
}
```
- **\arrayrulecolor{KTIBlue}:** Set rule color
- **\specialrule{1.2pt}{0pt}{0pt}:** Create rule
  - `1.2pt` - Thickness
  - `0pt` - Space above
  - `0pt` - Space below

**Usage:**
```latex
\begin{tabular}{lcc}
    \ktitoprule
    Header 1 & Header 2 & Header 3 \\
    \ktimidrule
    Data 1 & Data 2 & Data 3 \\
    \ktibottomrule
\end{tabular}
```

## ✅ Step 9: Complete Style File

Here's your complete `ktistyle.sty`:

```latex
% ===================================================================
% FILE: ktistyle.sty
% DESCRIPTION: Custom style package for KTI Prospectus
% ===================================================================

\ProvidesPackage{ktistyle}[2024/01/15 v1.0 KTI Style Package]

% --- SECTION FORMATTING ---
\RequirePackage{titlesec}

\titleformat{\chapter}[display]
    {\normalfont\huge\bfseries\color{KTIBlue}}
    {\chaptertitlename\ \thechapter}{20pt}{\Huge}

\titleformat{\section}
    {\normalfont\Large\bfseries\color{KTIBlue}}
    {\thesection}{1em}{}

\titleformat{\subsection}
    {\normalfont\large\bfseries\color{KTIGold}}
    {\thesubsection}{1em}{}

\titleformat{\subsubsection}
    {\normalfont\normalsize\bfseries\color{KTIGray}}
    {\thesubsubsection}{1em}{}

% --- SECTION SPACING ---
\titlespacing*{\chapter}{0pt}{50pt}{40pt}
\titlespacing{\section}{0pt}{14pt plus 2pt minus 2pt}{6pt plus 2pt minus 2pt}
\titlespacing{\subsection}{0pt}{12pt plus 2pt minus 2pt}{4pt plus 2pt minus 2pt}

% --- HEADERS AND FOOTERS ---
\RequirePackage{fancyhdr}

\pagestyle{fancy}
\fancyhf{}

\fancyhead[LE,RO]{\small\thepage}
\fancyhead[LO]{\small\nouppercase{\rightmark}}
\fancyhead[RE]{\small\nouppercase{\leftmark}}

\fancyfoot[C]{\small\textcolor{KTIGray}{Koshi Technical Institute}}

\renewcommand{\headrulewidth}{0.5pt}
\renewcommand{\footrulewidth}{0.5pt}

\renewcommand{\headrule}{
    \hbox to\headwidth{\color{KTIBlue}\leaders\hrule height \headrulewidth\hfill}
}

\renewcommand{\footrule}{
    \hbox to\headwidth{\color{KTIBlue}\leaders\hrule height \footrulewidth\hfill}
}

\fancypagestyle{plain}{
    \fancyhf{}
    \fancyfoot[C]{\small\thepage}
    \renewcommand{\headrulewidth}{0pt}
    \renewcommand{\footrulewidth}{0pt}
}

% --- CUSTOM ENVIRONMENTS ---
\RequirePackage{tcolorbox}

\newtcolorbox{infobox}[1][]{
    colback=KTIBlue!5,
    colframe=KTIBlue,
    fonttitle=\bfseries,
    title=#1,
    arc=3mm,
    boxrule=1pt
}

\newtcolorbox{highlightbox}[1][]{
    colback=KTIGold!10,
    colframe=KTIGold,
    fonttitle=\bfseries,
    title=#1,
    arc=3mm,
    boxrule=1pt
}

\newtcolorbox{notebox}[1][]{
    colback=LightGray,
    colframe=KTIGray,
    fonttitle=\bfseries,
    title=#1,
    arc=3mm,
    boxrule=1pt
}

% --- LIST CUSTOMIZATION ---
\RequirePackage{enumitem}

\setlist[itemize]{
    label=\textcolor{KTIGold}{$\bullet$},
    leftmargin=*,
    itemsep=3pt,
    parsep=0pt
}

\setlist[enumerate]{
    label=\textcolor{KTIBlue}{\arabic*.},
    leftmargin=*,
    itemsep=3pt,
    parsep=0pt
}

\setlist[description]{
    font=\bfseries\color{KTIBlue},
    leftmargin=2em,
    itemsep=3pt
}

% --- TABLE STYLING ---
\RequirePackage{booktabs}
\RequirePackage{array}
\RequirePackage{colortbl}

\renewcommand{\arraystretch}{1.3}

\newcommand{\ktitoprule}{
    \arrayrulecolor{KTIBlue}\specialrule{1.2pt}{0pt}{0pt}
}

\newcommand{\ktimidrule}{
    \arrayrulecolor{KTIGray}\specialrule{0.5pt}{0pt}{0pt}
}

\newcommand{\ktibottomrule}{
    \arrayrulecolor{KTIBlue}\specialrule{1.2pt}{0pt}{0pt}
}

\definecolor{TableHeader}{RGB}{0, 51, 102}
\definecolor{TableRowAlt}{RGB}{235, 241, 250}
```

## 🧪 Step 10: Test the Style

Create `test_style.tex`:

```latex
\documentclass{kticlass}
\usepackage{ktistyle}

\title{Style Test Document}

\begin{document}

\chapter{Test Chapter}

\section{Test Section}
This tests section formatting.

\subsection{Test Subsection}
This tests subsection formatting.

\begin{infobox}[Information]
This is an info box.
\end{infobox}

\begin{itemize}
    \item First item
    \item Second item
\end{itemize}

\begin{enumerate}
    \item First number
    \item Second number
\end{enumerate}

\begin{tabular}{lcc}
    \ktitoprule
    Header 1 & Header 2 & Header 3 \\
    \ktimidrule
    Data 1 & Data 2 & Data 3 \\
    \ktibottomrule
\end{tabular}

\end{document}
```

**Compile and check:**
- Sections are colored correctly
- Headers and footers appear
- Boxes display properly
- Lists use custom bullets
- Table rules are colored

## ✅ Verification Checklist

- [ ] ktistyle.sty file created
- [ ] All code sections added
- [ ] No syntax errors
- [ ] Test file compiles
- [ ] Sections formatted correctly
- [ ] Headers/footers display
- [ ] Custom boxes work
- [ ] Lists styled properly
- [ ] Tables formatted correctly

## 🎯 What's Next?

In **Part 4**, you'll create:
- The main document structure
- File inclusion system
- Document organization
- Compilation workflow

---

**Continue to:** [Part 4: Main Document](part4_main_document.md)

**Need help?** Contact: Vinay Koirala (binaya.koirala@iic.edu.np)
