# LaTeX Cheatsheet

Quick reference for common LaTeX commands and packages.

## Document Structure

```latex
\documentclass[options]{class}
\usepackage{package}
\title{Title}
\author{Author}
\date{\today}

\begin{document}
\maketitle
\tableofcontents
\newpage

% Content here

\end{document}
```

### Document Classes
- `article` - Short documents
- `report` - Longer documents with chapters
- `book` - Books
- `letter` - Letters
- `beamer` - Presentations

### Common Options
- `10pt`, `11pt`, `12pt` - Font size
- `a4paper`, `letterpaper` - Paper size
- `oneside`, `twoside` - Printing
- `onecolumn`, `twocolumn` - Columns

## Essential Packages

```latex
\usepackage[utf8]{inputenc}      % Character encoding
\usepackage[T1]{fontenc}         % Font encoding
\usepackage{graphicx}            % Images
\usepackage{xcolor}              % Colors
\usepackage{geometry}            % Page layout
\usepackage{fancyhdr}            % Headers/footers
\usepackage{titlesec}            % Section styling
\usepackage{enumitem}            % List customization
\usepackage{booktabs}            % Professional tables
\usepackage{tikz}                % Graphics
\usepackage{tcolorbox}           % Colored boxes
\usepackage{hyperref}            % Hyperlinks
```

## Text Formatting

### Styles
```latex
\textbf{bold}
\textit{italic}
\underline{underlined}
\texttt{monospace}
\textsc{Small Caps}
\emph{emphasis}
```

### Font Sizes
```latex
{\tiny text}
{\scriptsize text}
{\footnotesize text}
{\small text}
{\normalsize text}
{\large text}
{\Large text}
{\LARGE text}
{\huge text}
{\Huge text}
```

### Font Families
```latex
\textrm{roman}
\textsf{sans serif}
\texttt{typewriter}
```

## Special Characters

```latex
\&  →  &
\%  →  %
\$  →  $
\_  →  _
\#  →  #
\{  →  {
\}  →  }
\textbackslash  →  \
\textcopyright  →  ©
\textregistered →  ®
\texttrademark  →  ™
```

### Quotes and Dashes
```latex
``quote''           % Proper quotes
`single'            % Single quotes
-                   % Hyphen
--                  % En-dash (ranges)
---                 % Em-dash (breaks)
```

## Sections

```latex
\section{Title}
\subsection{Title}
\subsubsection{Title}
\paragraph{Title}
\subparagraph{Title}

% Unnumbered
\section*{Title}
```

## Lists

### Itemize (Bullets)
```latex
\begin{itemize}
    \item First item
    \item Second item
\end{itemize}
```

### Enumerate (Numbers)
```latex
\begin{enumerate}
    \item First item
    \item Second item
\end{enumerate}
```

### Description
```latex
\begin{description}
    \item[Term] Definition
\end{description}
```

### Custom Lists (enumitem)
```latex
\begin{itemize}[label=$\star$]
    \item Star bullet
\end{itemize}

\begin{enumerate}[label=\alph*)]
    \item a) First
    \item b) Second
\end{enumerate}
```

## Tables

### Basic Table
```latex
\begin{tabular}{|l|c|r|}
    \hline
    Left & Center & Right \\
    \hline
    A & B & C \\
    \hline
\end{tabular}
```

### Professional Table (booktabs)
```latex
\begin{table}[h]
    \centering
    \begin{tabular}{lcc}
        \toprule
        \textbf{Header 1} & \textbf{Header 2} & \textbf{Header 3} \\
        \midrule
        Data 1 & Data 2 & Data 3 \\
        Data 4 & Data 5 & Data 6 \\
        \bottomrule
    \end{tabular}
    \caption{Table caption}
    \label{tab:label}
\end{table}
```

### Column Types
- `l` - Left aligned
- `c` - Center aligned
- `r` - Right aligned
- `p{width}` - Paragraph (wraps)
- `|` - Vertical line

### Table with Colors
```latex
\usepackage{colortbl}

\rowcolor{blue}           % Color one row
\cellcolor{red}           % Color one cell
\rowcolors{2}{gray!20}{white}  % Alternating rows
```

## Images

### Basic Image
```latex
\usepackage{graphicx}

\includegraphics[width=5cm]{image.png}
\includegraphics[width=0.5\textwidth]{image.jpg}
```

### Figure Environment
```latex
\begin{figure}[h]
    \centering
    \includegraphics[width=0.6\textwidth]{image.png}
    \caption{Image caption}
    \label{fig:label}
\end{figure}
```

### Image Options
- `width=5cm` - Set width
- `height=3cm` - Set height
- `scale=0.5` - Scale factor
- `angle=90` - Rotation
- `keepaspectratio` - Maintain ratio

## Colors

### Define Colors
```latex
\usepackage{xcolor}

\definecolor{myblue}{RGB}{0, 51, 102}
\definecolor{mygold}{HTML}{CC9933}
\definecolor{mygray}{gray}{0.5}
```

### Use Colors
```latex
\textcolor{red}{colored text}
\colorbox{yellow}{highlighted}
\fcolorbox{red}{yellow}{framed box}
{\color{blue} All text blue until closing brace}
```

## Page Layout

### Margins (geometry)
```latex
\usepackage[margin=1in]{geometry}
\usepackage[top=1in, bottom=1in, left=1.5in, right=1in]{geometry}
```

### Headers and Footers (fancyhdr)
```latex
\usepackage{fancyhdr}
\pagestyle{fancy}
\fancyhf{}

\fancyhead[L]{Left header}
\fancyhead[C]{Center header}
\fancyhead[R]{Right header}

\fancyfoot[L]{Left footer}
\fancyfoot[C]{\thepage}
\fancyfoot[R]{Right footer}

\renewcommand{\headrulewidth}{0.5pt}
\renewcommand{\footrulewidth}{0.5pt}
```

## Spacing

### Horizontal
```latex
\,              % Thin space
\quad           % 1em space
\qquad          % 2em space
\hspace{2cm}    % Custom space
~               % Non-breaking space
```

### Vertical
```latex
\smallskip
\medskip
\bigskip
\vspace{1cm}
\\[0.5cm]       % Line break with space
```

### Page Breaks
```latex
\newpage        % New page
\clearpage      % New page + process floats
\pagebreak      % Suggest page break
\nopagebreak    % Discourage page break
```

## Cross-References

### Labels and References
```latex
\section{Introduction}\label{sec:intro}
\begin{figure}...\label{fig:diagram}
\begin{table}...\label{tab:data}

As shown in Section~\ref{sec:intro}...
See Figure~\ref{fig:diagram} on page~\pageref{fig:diagram}.
```

## TikZ Basics

### Basic Shapes
```latex
\usepackage{tikz}

\begin{tikzpicture}
    \draw (0,0) -- (2,0);              % Line
    \draw (0,0) rectangle (2,1);       % Rectangle
    \draw (0,0) circle (1cm);          % Circle
    \node at (0,0) {Text};             % Text node
\end{tikzpicture}
```

### Page Positioning
```latex
\begin{tikzpicture}[remember picture, overlay]
    \node at (current page.center) {Centered};
    \node[anchor=north west, xshift=1cm, yshift=-1cm] 
        at (current page.north west) {Top left};
\end{tikzpicture}
```

## Custom Commands

### Simple Command
```latex
\newcommand{\companyname}{Acme Corp}
```

### Command with Arguments
```latex
\newcommand{\highlight}[1]{\textcolor{blue}{\textbf{#1}}}
\newcommand{\colortext}[2]{\textcolor{#1}{#2}}
```

### Command with Optional Argument
```latex
\newcommand{\heading}[2][blue]{\textcolor{#1}{\Large\textbf{#2}}}
```

## Custom Environments

### Basic Environment
```latex
\newenvironment{important}{%
    \begin{center}\textbf{IMPORTANT:}\\
}{%
    \end{center}
}
```

### Environment with Argument
```latex
\usepackage{tcolorbox}

\newenvironment{colorbox}[1]{%
    \begin{tcolorbox}[colback=#1!10, colframe=#1]
}{%
    \end{tcolorbox}
}
```

## Style Files

### Create .sty File
```latex
% mystyle.sty
\ProvidesPackage{mystyle}

% Load packages
\usepackage{xcolor}

% Define colors
\definecolor{mycolor}{RGB}{0, 51, 102}

% Custom commands
\newcommand{\highlight}[1]{\textcolor{mycolor}{\textbf{#1}}}

\endinput
```

### Use Style File
```latex
\documentclass{article}
\usepackage{mystyle}

\begin{document}
\highlight{Important text}
\end{document}
```

## Common Packages Reference

| Package | Purpose |
|---------|---------|
| `inputenc` | Character encoding |
| `fontenc` | Font encoding |
| `graphicx` | Images |
| `xcolor` | Colors |
| `geometry` | Page layout |
| `fancyhdr` | Headers/footers |
| `titlesec` | Section styling |
| `enumitem` | List customization |
| `booktabs` | Professional tables |
| `tabularx` | Flexible tables |
| `colortbl` | Colored tables |
| `tikz` | Graphics/diagrams |
| `tcolorbox` | Colored boxes |
| `hyperref` | Hyperlinks |
| `amsmath` | Math equations |
| `setspace` | Line spacing |
| `microtype` | Typography |
| `needspace` | Page break control |

## Units of Measurement

| Unit | Meaning |
|------|---------|
| `pt` | Point (1/72 inch) |
| `mm` | Millimeter |
| `cm` | Centimeter |
| `in` | Inch |
| `em` | Width of 'M' |
| `ex` | Height of 'x' |

## Troubleshooting

### Common Errors

**Undefined control sequence**
- Typo in command name
- Missing package

**Missing $ inserted**
- Math symbol outside math mode
- Use `\$` for dollar sign

**File not found**
- Check filename spelling
- Verify file location
- Use `\graphicspath{}`

**Reference undefined**
- Compile twice for cross-references
- Check label spelling

**Overfull/Underfull hbox**
- LaTeX can't break line properly
- Usually safe to ignore
- Add `\sloppy` if needed

## Best Practices

1. **Compile twice** for TOC and references
2. **Use meaningful labels**: `fig:diagram` not `fig:1`
3. **Comment your code** with `%`
4. **Separate content from style** with .sty files
5. **Use relative sizes**: `0.5\textwidth` not `5cm`
6. **Backup regularly**
7. **Test frequently**
8. **Use version control** (Git)

## Quick Start Template

```latex
\documentclass[11pt, a4paper]{article}

% Essential packages
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{graphicx}
\usepackage{xcolor}
\usepackage[margin=1in]{geometry}

% Document info
\title{Document Title}
\author{Your Name}
\date{\today}

\begin{document}

\maketitle
\tableofcontents
\newpage

\section{Introduction}
Your content here...

\section{Main Content}
More content...

\section{Conclusion}
Final thoughts...

\end{document}
```

---

## Additional Resources

- **Overleaf Documentation**: https://www.overleaf.com/learn
- **CTAN (Package Repository)**: https://ctan.org/
- **TeX Stack Exchange**: https://tex.stackexchange.com/
- **LaTeX Wikibook**: https://en.wikibooks.org/wiki/LaTeX

---

**Keep this cheatsheet handy for quick reference while working on LaTeX documents!**
