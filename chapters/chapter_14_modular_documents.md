# Chapter 14: Modular Documents

## Why Split Documents?

For large documents (thesis, book, long report), keeping everything in one file becomes difficult:

**Problems with single file:**
- Hard to navigate (thousands of lines)
- Slow compilation
- Difficult collaboration
- Hard to reuse sections
- Version control conflicts

**Benefits of modular approach:**
- Easy navigation (one file per chapter)
- Faster compilation (compile only what changed)
- Easy collaboration (different people work on different files)
- Reusable content
- Better organization

## Two Methods: `\input` vs `\include`

LaTeX provides two commands for including external files:

### `\input{filename}`

**What it does:** Inserts the content of the file exactly where the command is
**Like:** Copy-pasting the file content

**Characteristics:**
- Can be used anywhere
- Can be nested (file can `\input` another file)
- No page break before or after
- Always processes the file

**Example:**
```latex
\section{Introduction}
\input{intro_content}

\section{Methods}
\input{methods_content}
```

### `\include{filename}`

**What it does:** Inserts content with page breaks and smart compilation
**Like:** Inserting a chapter

**Characteristics:**
- Always starts new page before content
- Always starts new page after content
- Cannot be nested
- Can be selectively compiled with `\includeonly`
- Creates `.aux` files for each included file

**Example:**
```latex
\include{chapter1}
\include{chapter2}
\include{chapter3}
```

### When to Use Which?

**Use `\input` for:**
- Small sections within a chapter
- Preamble content
- Custom commands
- Tables and figures
- Content that shouldn't force page breaks

**Use `\include` for:**
- Chapters
- Major sections
- Content that should start on new page
- When you want selective compilation

## Basic Modular Structure

### Simple Project Structure

```
my_thesis/
├── main.tex              # Main document
├── preamble.tex          # Packages and settings
├── chapters/
│   ├── chapter1.tex      # Chapter 1 content
│   ├── chapter2.tex      # Chapter 2 content
│   └── chapter3.tex      # Chapter 3 content
├── images/
│   ├── fig1.png
│   └── fig2.png
└── references.bib        # Bibliography
```

### Main File (main.tex)

```latex
\documentclass[12pt, a4paper]{report}

% Load preamble (packages and settings)
\input{preamble}

\title{My Thesis Title}
\author{Student Name}
\date{\today}

\begin{document}

\maketitle
\tableofcontents

% Include chapters
\include{chapters/chapter1}
\include{chapters/chapter2}
\include{chapters/chapter3}

% Bibliography
\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

### Preamble File (preamble.tex)

```latex
% ===================================================================
% PREAMBLE: Packages and Settings
% ===================================================================

% --- Essential Packages ---
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[margin=1in]{geometry}

% --- Graphics ---
\usepackage{graphicx}
\graphicspath{{images/}}

% --- Colors ---
\usepackage{xcolor}
\definecolor{primaryblue}{RGB}{0, 51, 102}

% --- Headers and Footers ---
\usepackage{fancyhdr}
\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\leftmark}
\fancyhead[R]{\thepage}

% --- Section Formatting ---
\usepackage{titlesec}
\titleformat{\chapter}
    {\normalfont\huge\bfseries\color{primaryblue}}
    {\thechapter}{1em}{}

% --- Custom Commands ---
\newcommand{\highlight}[1]{\textcolor{primaryblue}{\textbf{#1}}}
```

### Chapter File (chapters/chapter1.tex)

```latex
% ===================================================================
% CHAPTER 1: Introduction
% ===================================================================

\chapter{Introduction}
\label{chap:intro}

This is the introduction chapter. We can reference other chapters
like Chapter~\ref{chap:methods}.

\section{Background}
Background information goes here...

\section{Objectives}
The objectives of this research are:
\begin{enumerate}
    \item First objective
    \item Second objective
    \item Third objective
\end{enumerate}

\section{Organization}
This thesis is organized as follows:
\begin{itemize}
    \item Chapter~\ref{chap:intro} introduces the topic
    \item Chapter~\ref{chap:methods} describes methodology
    \item Chapter~\ref{chap:results} presents results
\end{itemize}
```

**Important Notes:**
- Don't include `\documentclass` or `\begin{document}` in chapter files
- Only include the content
- Labels work across files
- References work across files (compile twice!)

## Selective Compilation with `\includeonly`

When working on large documents, you don't always want to compile everything.

### Using `\includeonly`

In your main file:

```latex
\documentclass{report}
\input{preamble}

% Only compile chapter 2
\includeonly{chapters/chapter2}

\begin{document}
\maketitle
\tableofcontents

\include{chapters/chapter1}  % Skipped
\include{chapters/chapter2}  % Compiled
\include{chapters/chapter3}  % Skipped

\end{document}
```

**What happens:**
- Only chapter 2 is compiled
- Page numbers remain correct
- Cross-references still work
- Much faster compilation

**Multiple files:**
```latex
\includeonly{chapters/chapter1, chapters/chapter3}
```

**To compile everything:**
- Comment out `\includeonly`
- Or remove the line

## Advanced Modular Structure

### Complex Project Structure

```
thesis_project/
├── main.tex                    # Main document
├── settings/
│   ├── preamble.tex           # Packages
│   ├── commands.tex           # Custom commands
│   └── formatting.tex         # Formatting settings
├── frontmatter/
│   ├── titlepage.tex          # Custom title page
│   ├── abstract.tex           # Abstract
│   ├── acknowledgments.tex    # Acknowledgments
│   └── dedication.tex         # Dedication
├── chapters/
│   ├── chapter1_intro.tex
│   ├── chapter2_literature.tex
│   ├── chapter3_methodology.tex
│   ├── chapter4_results.tex
│   └── chapter5_conclusion.tex
├── appendices/
│   ├── appendixA.tex
│   └── appendixB.tex
├── images/
│   ├── chapter1/
│   ├── chapter2/
│   └── chapter3/
├── tables/
│   ├── table1.tex
│   └── table2.tex
└── references.bib
```

### Main File for Complex Structure

```latex
\documentclass[12pt, a4paper, twoside]{report}

% ===================================================================
% SETTINGS
% ===================================================================
\input{settings/preamble}
\input{settings/commands}
\input{settings/formatting}

% ===================================================================
% DOCUMENT INFORMATION
% ===================================================================
\title{Impact of Climate Change on Agriculture in Eastern Nepal}
\author{Ramesh Kumar Yadav}
\date{January 2024}

% ===================================================================
% SELECTIVE COMPILATION (comment out to compile all)
% ===================================================================
% \includeonly{chapters/chapter3_methodology}

\begin{document}

% ===================================================================
% FRONT MATTER
% ===================================================================
\frontmatter

\input{frontmatter/titlepage}
\input{frontmatter/dedication}
\input{frontmatter/acknowledgments}
\input{frontmatter/abstract}

\tableofcontents
\listoffigures
\listoftables

% ===================================================================
% MAIN MATTER
% ===================================================================
\mainmatter

\include{chapters/chapter1_intro}
\include{chapters/chapter2_literature}
\include{chapters/chapter3_methodology}
\include{chapters/chapter4_results}
\include{chapters/chapter5_conclusion}

% ===================================================================
% BACK MATTER
% ===================================================================
\backmatter

\appendix
\include{appendices/appendixA}
\include{appendices/appendixB}

\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

## Organizing Content Files

### Chapter Template

Create a template for consistent chapter structure:

**File: chapter_template.tex**
```latex
% ===================================================================
% CHAPTER X: [CHAPTER TITLE]
% Author: [Your Name]
% Last Modified: [Date]
% ===================================================================

\chapter{[Chapter Title]}
\label{chap:[shortname]}

% Chapter introduction
[Introduction paragraph]

% ===================================================================
% SECTION 1
% ===================================================================
\section{[Section Title]}
\label{sec:[shortname]}

[Content]

% ===================================================================
% SECTION 2
% ===================================================================
\section{[Section Title]}
\label{sec:[shortname]}

[Content]

% ===================================================================
% CHAPTER SUMMARY
% ===================================================================
\section{Summary}

This chapter discussed...
```

### Separating Tables

For complex tables, keep them in separate files:

**File: tables/comparison_table.tex**
```latex
% Table: Comparison of Methods
\begin{table}[h]
    \centering
    \caption{Comparison of Different Methods}
    \label{tab:comparison}
    \begin{tabular}{lccc}
        \toprule
        \textbf{Method} & \textbf{Accuracy} & \textbf{Speed} & \textbf{Cost} \\
        \midrule
        Method A & 85\% & Fast & Low \\
        Method B & 92\% & Medium & Medium \\
        Method C & 95\% & Slow & High \\
        \bottomrule
    \end{tabular}
\end{table}
```

**Usage in chapter:**
```latex
\section{Comparison}
Table~\ref{tab:comparison} shows the comparison of different methods.

\input{tables/comparison_table}

As we can see from the table...
```

## Managing Images Across Files

### Organized Image Structure

```
images/
├── chapter1/
│   ├── intro_diagram.png
│   └── flowchart.png
├── chapter2/
│   ├── literature_map.png
│   └── timeline.png
└── chapter3/
    ├── methodology.png
    └── process.png
```

### Setting Multiple Image Paths

In preamble:
```latex
\usepackage{graphicx}
\graphicspath{
    {images/}
    {images/chapter1/}
    {images/chapter2/}
    {images/chapter3/}
}
```

Now you can use:
```latex
\includegraphics{intro_diagram.png}
```

Instead of:
```latex
\includegraphics{images/chapter1/intro_diagram.png}
```

## Subfiles Package (Alternative Approach)

The `subfiles` package allows each chapter to be compiled independently.

### Setup

**Main file (main.tex):**
```latex
\documentclass{report}
\usepackage{subfiles}
\usepackage{graphicx}

\begin{document}

\subfile{chapters/chapter1}
\subfile{chapters/chapter2}

\end{document}
```

**Chapter file (chapters/chapter1.tex):**
```latex
\documentclass[../main.tex]{subfiles}

\begin{document}

\chapter{Introduction}
This is chapter 1 content...

\end{document}
```

**Benefits:**
- Each chapter can be compiled independently
- Useful for checking individual chapters
- Good for collaboration

**To compile:**
- Compile `main.tex` for full document
- Compile `chapter1.tex` for just that chapter

## Practical Example: Thesis Project

Let's build a complete modular thesis structure:

### File: main.tex

```latex
\documentclass[12pt, a4paper]{report}

% Load settings
\input{settings/preamble}

% Document info
\title{Machine Learning for Crop Yield Prediction in Morang District}
\author{Sita Kumari Thapa}
\date{January 2024}

\begin{document}

% Front matter
\frontmatter
\input{frontmatter/titlepage}
\input{frontmatter/abstract}
\tableofcontents

% Main content
\mainmatter
\include{chapters/ch1_introduction}
\include{chapters/ch2_literature}
\include{chapters/ch3_methodology}
\include{chapters/ch4_results}
\include{chapters/ch5_conclusion}

% Back matter
\backmatter
\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

### File: settings/preamble.tex

```latex
% Packages
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[margin=1in]{geometry}
\usepackage{graphicx}
\usepackage{xcolor}
\usepackage{booktabs}
\usepackage{fancyhdr}
\usepackage{titlesec}

% Image path
\graphicspath{{images/}}

% Colors
\definecolor{thesisblue}{RGB}{0, 51, 102}

% Headers
\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\leftmark}
\fancyhead[R]{\thepage}

% Chapter formatting
\titleformat{\chapter}
    {\normalfont\huge\bfseries\color{thesisblue}}
    {\thechapter}{1em}{}
```

### File: frontmatter/titlepage.tex

```latex
\begin{titlepage}
    \centering
    \vspace*{2cm}
    
    {\Large\bfseries Tribhuvan University\par}
    {\large Institute of Engineering\par}
    {\large Purwanchal Campus, Dharan\par}
    \vspace{2cm}
    
    {\Huge\bfseries\color{thesisblue}\@title\par}
    \vspace{2cm}
    
    {\large A thesis submitted in partial fulfillment of the\\
    requirements for the degree of\par}
    \vspace{0.5cm}
    {\Large\bfseries Master of Science in Computer Science\par}
    \vspace{2cm}
    
    {\large by\par}
    {\Large\bfseries\@author\par}
    \vfill
    
    {\large\@date\par}
\end{titlepage}
```

### File: chapters/ch1_introduction.tex

```latex
\chapter{Introduction}
\label{chap:intro}

Agriculture is the backbone of Nepal's economy, with over 65\% of the
population engaged in farming activities. In Morang district, located
in eastern Nepal, rice and wheat are the primary crops.

\section{Background}
\label{sec:background}

The Morang district, situated in Province 1 of Nepal, has a total area
of 1,855 square kilometers. The district experiences a subtropical climate
with three distinct seasons: summer, monsoon, and winter.

\section{Problem Statement}

Farmers in Morang district face challenges in predicting crop yields due to:
\begin{itemize}
    \item Unpredictable weather patterns
    \item Lack of historical data analysis
    \item Limited access to modern forecasting tools
    \item Climate change impacts
\end{itemize}

\section{Research Objectives}

The main objectives of this research are:
\begin{enumerate}
    \item To collect and analyze historical crop yield data from Morang district
    \item To develop a machine learning model for yield prediction
    \item To evaluate the model's accuracy using real-world data
    \item To provide recommendations for farmers
\end{enumerate}

\section{Thesis Organization}

This thesis is organized as follows:
\begin{itemize}
    \item Chapter~\ref{chap:intro} introduces the research problem
    \item Chapter~\ref{chap:literature} reviews existing literature
    \item Chapter~\ref{chap:methodology} describes the research methodology
    \item Chapter~\ref{chap:results} presents the results
    \item Chapter~\ref{chap:conclusion} concludes the thesis
\end{itemize}
```

## Best Practices for Modular Documents

### 1. Consistent File Naming

Use clear, descriptive names:
```
✓ Good:
  chapter1_introduction.tex
  chapter2_literature_review.tex
  table_yield_comparison.tex

✗ Bad:
  ch1.tex
  c2.tex
  t1.tex
```

### 2. Use Comments

Add headers to each file:
```latex
% ===================================================================
% CHAPTER 3: METHODOLOGY
% Description: Research methods and data collection procedures
% Author: Sita Thapa
% Last Modified: 2024-01-15
% ===================================================================
```

### 3. Consistent Labels

Use prefixes for different types:
```latex
\label{chap:intro}      % Chapters
\label{sec:background}  % Sections
\label{fig:diagram}     % Figures
\label{tab:results}     % Tables
\label{eq:formula}      % Equations
```

### 4. Relative Paths

Use relative paths for portability:
```latex
✓ Good:
  \input{chapters/chapter1}
  \includegraphics{images/fig1.png}

✗ Bad:
  \input{C:/Users/Name/Documents/thesis/chapters/chapter1}
```

### 5. Version Control

Use Git for version control:
```bash
git init
git add main.tex chapters/ images/
git commit -m "Initial thesis structure"
```

## Practice Exercises

### Exercise 1: Basic Modular Document
Create a modular report with:
- Main file
- Separate preamble
- 3 chapter files
- Compile successfully

### Exercise 2: Selective Compilation
Using your document from Exercise 1:
- Use `\includeonly` to compile only chapter 2
- Verify page numbers are correct
- Verify cross-references work

### Exercise 3: Complex Structure
Create a thesis structure with:
- Settings folder (preamble, commands)
- Frontmatter folder (title, abstract)
- Chapters folder (5 chapters)
- Images organized by chapter
- Separate tables folder

## Common Issues and Solutions

### Issue 1: File Not Found
**Problem:** `File 'chapter1.tex' not found`
**Solutions:**
- Check file path is correct
- Use forward slashes: `chapters/chapter1`
- Ensure file exists in specified location

### Issue 2: Cross-References Not Working
**Problem:** References show ??
**Solution:**
- Compile main document twice
- Don't compile chapter files individually (unless using subfiles)
- Check label names match

### Issue 3: Images Not Found
**Problem:** Images don't appear
**Solution:**
- Set `\graphicspath` in preamble
- Use relative paths
- Check image file names (case-sensitive on Linux)

### Issue 4: Duplicate Labels
**Problem:** `Label 'sec:intro' multiply defined`
**Solution:**
- Use unique labels across all files
- Use prefixes: `chap1:intro`, `chap2:intro`

## Key Takeaways

- Split large documents into multiple files
- Use `\input` for small sections, `\include` for chapters
- `\includeonly` for selective compilation
- Organize files in logical folder structure
- Use consistent naming and labeling
- Add comments and documentation
- Use version control (Git)
- Compile main file, not individual chapters
- Cross-references work across files

## Next Steps

In Chapter 15, you'll learn about:
- Bibliography management
- BibTeX basics
- Citation styles
- Managing references

---

**Continue to:** [Chapter 15: Bibliography Management](chapter_15_bibliography.md)
