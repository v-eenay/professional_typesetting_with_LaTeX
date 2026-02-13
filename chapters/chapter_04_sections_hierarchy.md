# Chapter 4: Sections and Hierarchy

## Document Hierarchy

LaTeX provides commands to organize your document into logical sections.

## Section Commands

### For Articles

```latex
\section{Title}           % Level 1: 1, 2, 3...
\subsection{Title}        % Level 2: 1.1, 1.2, 2.1...
\subsubsection{Title}     % Level 3: 1.1.1, 1.1.2...
\paragraph{Title}         % Level 4: Usually unnumbered
\subparagraph{Title}      % Level 5: Usually unnumbered
```

### For Reports and Books

```latex
\chapter{Title}           % Level 0: 1, 2, 3... (not in article)
\section{Title}           % Level 1
\subsection{Title}        % Level 2
\subsubsection{Title}     % Level 3
```

## Numbered Sections

### Basic Usage

```latex
\section{Introduction}
This is the introduction section.

\section{Methods}
This is the methods section.

\subsection{Data Collection}
Details about data collection.

\subsection{Analysis}
Details about analysis.

\section{Results}
This is the results section.
```

**Output:**
```
1 Introduction
This is the introduction section.

2 Methods
This is the methods section.

2.1 Data Collection
Details about data collection.

2.2 Analysis
Details about analysis.

3 Results
This is the results section.
```

### Automatic Numbering

LaTeX automatically:
- Numbers sections sequentially
- Updates numbers if you add/remove sections
- Creates hierarchical numbering (1.1, 1.2, 2.1, etc.)

## Unnumbered Sections

Add an asterisk `*` after the command:

```latex
\section*{Abstract}
This section has no number.

\section{Introduction}
This section is numbered as 1.

\subsection*{Background}
This subsection has no number.
```

**When to use unnumbered sections:**
- Abstract
- Acknowledgments
- Appendices (sometimes)
- Preface
- Any section you don't want in TOC

## Table of Contents

### Basic TOC

```latex
\tableofcontents
```

Automatically includes:
- All numbered sections
- Page numbers
- Hierarchical indentation

### Controlling TOC Depth

```latex
\setcounter{tocdepth}{2}  % Show up to subsections
```

| Value | Shows |
|-------|-------|
| 0 | Chapters only (books) or nothing (articles) |
| 1 | Sections |
| 2 | Subsections |
| 3 | Subsubsections |

### Adding Unnumbered Sections to TOC

```latex
\section*{Acknowledgments}
\addcontentsline{toc}{section}{Acknowledgments}
```

## Preventing Page Breaks

### Keep Section with Content

```latex
\section{Important Section}\nopagebreak
This content stays with the heading.
```

### Ensure Minimum Space

Use the `needspace` package:

```latex
\usepackage{needspace}

\needspace{5\baselineskip}
\section{New Section}
```

- `\baselineskip` = height of one line
- `5\baselineskip` = needs 5 lines of space
- If not available, starts new page

## Labels and Cross-References

### Creating Labels

```latex
\section{Introduction}\label{sec:intro}
\section{Methods}\label{sec:methods}
\subsection{Data Collection}\label{subsec:data}
```

**Label naming conventions:**
- `sec:` for sections
- `subsec:` for subsections
- `fig:` for figures
- `tab:` for tables
- `eq:` for equations

### Referencing Sections

```latex
As discussed in Section~\ref{sec:intro}...
See Section~\ref{sec:methods} for details.
The data collection process (Section~\ref{subsec:data}) was...
```

**Output:**
```
As discussed in Section 1...
See Section 2 for details.
The data collection process (Section 2.1) was...
```

### Page References

```latex
See page~\pageref{sec:intro} for the introduction.
```

**Note:** Use `~` (non-breaking space) before `\ref` and `\pageref` to keep "Section" and the number together.

## Complete Example

```latex
\documentclass[11pt, a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{needspace}

\title{Research Paper Structure}
\author{John Doe}
\date{\today}

\begin{document}

\maketitle

% Unnumbered abstract
\section*{Abstract}
\addcontentsline{toc}{section}{Abstract}
This is the abstract of the paper.

\newpage
\tableofcontents
\newpage

% Main content with hierarchy
\section{Introduction}\label{sec:intro}
This paper discusses various topics. The methodology is described 
in Section~\ref{sec:methods}.

\subsection{Background}\label{subsec:background}
Historical context goes here.

\subsection{Motivation}
Why this research matters.

\needspace{5\baselineskip}
\section{Literature Review}\label{sec:literature}
Previous work is reviewed here.

\subsection{Theoretical Framework}
Theories and models.

\subsection{Related Work}
Similar studies.

\section{Methods}\label{sec:methods}
As mentioned in Section~\ref{sec:intro}, we use the following methods.

\subsection{Data Collection}\label{subsec:data}
How we collected data.

\subsubsection{Sampling Method}
Details about sampling.

\subsubsection{Instruments}
Tools and equipment used.

\subsection{Analysis Techniques}
Statistical methods employed.

\section{Results}\label{sec:results}
Our findings are presented here.

\section{Discussion}
Interpretation of results from Section~\ref{sec:results}.

\section{Conclusion}
Summary and future work.

% Unnumbered acknowledgments
\section*{Acknowledgments}
\addcontentsline{toc}{section}{Acknowledgments}
We thank our supporters.

% Unnumbered references
\section*{References}
\addcontentsline{toc}{section}{References}
[1] Author, A. (2024). Title. Journal.

\end{document}
```

## Customizing Section Appearance

### Using titlesec Package

```latex
\usepackage{titlesec}

% Customize section format
\titleformat{\section}
  {\normalfont\Large\bfseries\color{blue}}  % Format
  {\thesection}  % Label
  {1em}  % Space between label and title
  {}  % Before-code

% Customize spacing
\titlespacing{\section}
  {0pt}  % Left margin
  {14pt plus 2pt minus 2pt}  % Space before
  {6pt plus 2pt minus 2pt}  % Space after
```

## Practice Exercises

### Exercise 1: Basic Hierarchy
Create a document with:
- 3 sections
- Each section has 2 subsections
- One subsection has 2 subsubsections
- Include a table of contents

### Exercise 2: Cross-References
Create a document where:
- Section 1 references Section 3
- Section 2 references a subsection in Section 1
- Use proper labels and references

### Exercise 3: Mixed Numbering
Create a document with:
- Unnumbered abstract
- Numbered main sections
- Unnumbered acknowledgments
- All appear in TOC

## Common Issues

### Issue 1: References Show ??
**Problem:** `\ref{sec:intro}` shows ??
**Solution:** Compile twice - first pass creates labels, second pass resolves references

### Issue 2: TOC is Empty
**Problem:** Table of contents has no entries
**Solution:** Compile twice and ensure you have `\section` commands

### Issue 3: Section Not in TOC
**Problem:** Unnumbered section doesn't appear in TOC
**Solution:** Add `\addcontentsline{toc}{section}{Title}` after the section command

### Issue 4: Page Break After Heading
**Problem:** Section heading at bottom, content on next page
**Solution:** Use `\needspace{5\baselineskip}` before the section

## Key Takeaways

- Section hierarchy: `\section`, `\subsection`, `\subsubsection`
- Add `*` for unnumbered sections
- `\tableofcontents` auto-generates TOC (compile twice!)
- `\label{}` creates reference points
- `\ref{}` references section numbers
- `\pageref{}` references page numbers
- Use `~` before `\ref` for non-breaking space
- `\needspace{}` prevents orphaned headings

## Next Steps

In Chapter 5, you'll learn about:
- Itemized lists (bullets)
- Enumerated lists (numbers)
- Description lists
- Nested lists
- Custom list formatting

---

**Continue to:** [Chapter 5: Lists and Enumerations](chapter_05_lists.md)
