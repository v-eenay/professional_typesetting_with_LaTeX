# Chapter 9: Page Layout

## Page Dimensions with geometry

The `geometry` package controls page layout.

```latex
\usepackage[options]{geometry}
```

### Common Options

```latex
% All margins
\usepackage[margin=1in]{geometry}

% Individual margins
\usepackage[top=1in, bottom=1in, left=1.5in, right=1in]{geometry}

% Paper size
\usepackage[a4paper]{geometry}
\usepackage[letterpaper]{geometry}

% Landscape orientation
\usepackage[landscape]{geometry}
```

### Complete Example

```latex
\usepackage[
    a4paper,
    margin=1in,
    top=1.2in,
    bottom=1.2in
]{geometry}
```

## Headers and Footers with fancyhdr

### Basic Setup

```latex
\usepackage{fancyhdr}
\pagestyle{fancy}
\fancyhf{}  % Clear all headers and footers
```

### Header Sections

```latex
\fancyhead[L]{Left header}   % Left
\fancyhead[C]{Center header} % Center
\fancyhead[R]{Right header}  % Right
```

### Footer Sections

```latex
\fancyfoot[L]{Left footer}
\fancyfoot[C]{Center footer}
\fancyfoot[R]{Right footer}
```

### Common Header/Footer Content

```latex
\fancyhead[L]{\leftmark}      % Current section
\fancyhead[R]{\rightmark}     % Current subsection
\fancyfoot[C]{\thepage}       % Page number
\fancyfoot[L]{\today}         % Date
\fancyfoot[R]{\textcopyright\ 2024 Company}  % Copyright
```

### Header/Footer Rules

```latex
\renewcommand{\headrulewidth}{0.5pt}  % Header line thickness
\renewcommand{\footrulewidth}{0.5pt}  % Footer line thickness
```

Remove rules:
```latex
\renewcommand{\headrulewidth}{0pt}
\renewcommand{\footrulewidth}{0pt}
```

### Colored Rules

```latex
\usepackage{xcolor}

\renewcommand{\headrule}{
    \hbox to\headwidth{
        \color{blue}\leaders\hrule height \headrulewidth\hfill
    }
}
```

### Different Headers for Odd/Even Pages

```latex
\fancyhead[LE,RO]{\thepage}      % Page number: Left on Even, Right on Odd
\fancyhead[LO,RE]{Document Title} % Title: Left on Odd, Right on Even
```

### Complete Example

```latex
\usepackage{fancyhdr}
\usepackage{xcolor}

\pagestyle{fancy}
\fancyhf{}

% Header
\fancyhead[L]{\small\textcolor{gray}{My Document}}
\fancyhead[R]{\small\textcolor{gray}{\leftmark}}

% Footer
\fancyfoot[L]{\tiny\textcopyright\ 2024 Company Name}
\fancyfoot[C]{\thepage}
\fancyfoot[R]{\tiny\today}

% Colored rule
\renewcommand{\headrulewidth}{1pt}
\renewcommand{\headrule}{
    \hbox to\headwidth{\color{blue}\leaders\hrule height \headrulewidth\hfill}
}
```

## Removing Headers/Footers from Specific Pages

### Title Page

```latex
\maketitle
\thispagestyle{empty}  % No header/footer on this page
```

### Custom Command

```latex
\newcommand{\coverpage}{\thispagestyle{empty}}
```

Usage:
```latex
\coverpage
% Title page content
\newpage
```

## Watermarks

### Using eso-pic Package

```latex
\usepackage{eso-pic}
\usepackage{graphicx}

\AddToShipoutPictureBG{%
    \AtPageCenter{%
        \includegraphics[width=0.5\paperwidth, opacity=0.1]{logo.png}
    }
}
```

### Text Watermark

```latex
\usepackage{eso-pic}
\usepackage{tikz}

\AddToShipoutPictureBG{%
    \begin{tikzpicture}[remember picture, overlay]
        \node[
            opacity=0.1,
            rotate=45,
            scale=5,
            text=gray
        ] at (current page.center) {DRAFT};
    \end{tikzpicture}
}
```

### Watermark on Specific Pages Only

```latex
\usepackage{eso-pic}

% Add watermark
\AddToShipoutPictureBG{watermark code}

% Remove watermark
\ClearShipoutPictureBG
```

## Multi-Column Layout

### Two-Column Document

```latex
\documentclass[twocolumn]{article}
```

### Switching Between Columns

```latex
\documentclass{article}
\usepackage{multicol}

\begin{document}

Single column text here.

\begin{multicols}{2}
This text appears in two columns.
\end{multicols}

Back to single column.

\begin{multicols}{3}
This text appears in three columns.
\end{multicols}

\end{document}
```

### Column Separation

```latex
\setlength{\columnsep}{1cm}  % Space between columns
\setlength{\columnseprule}{0.5pt}  % Vertical line between columns
```

## Line Spacing

### Using setspace Package

```latex
\usepackage{setspace}

\singlespacing      % Single spacing (default)
\onehalfspacing     % 1.5 spacing
\doublespacing      % Double spacing
```

### Custom Spacing

```latex
\setstretch{1.25}   % 1.25 line spacing
```

### Local Spacing Changes

```latex
\begin{singlespace}
This paragraph is single-spaced.
\end{singlespace}

\begin{doublespace}
This paragraph is double-spaced.
\end{doublespace}
```

## Page Breaks and Spacing

### Page Breaks

```latex
\newpage        % Start new page
\clearpage      % New page + process floats
\pagebreak      % Suggest page break
\nopagebreak    % Discourage page break
```

### Vertical Space

```latex
\vspace{1cm}        % Add 1cm vertical space
\vspace*{1cm}       % Space that won't disappear at page breaks
\vfill              % Fill remaining vertical space
```

### Preventing Orphans and Widows

```latex
\usepackage{needspace}

\needspace{5\baselineskip}  % Ensure 5 lines available
\section{New Section}
```

## Complete Page Layout Example

```latex
\documentclass[11pt, a4paper]{article}

% Page layout
\usepackage[
    margin=1in,
    top=1.2in,
    bottom=1.2in
]{geometry}

% Headers and footers
\usepackage{fancyhdr}
\usepackage{xcolor}

\pagestyle{fancy}
\fancyhf{}

\fancyhead[L]{\small\textcolor{gray}{Professional Document}}
\fancyhead[R]{\small\textcolor{gray}{\leftmark}}

\fancyfoot[L]{\tiny\textcopyright\ 2024 Company}
\fancyfoot[C]{\thepage}
\fancyfoot[R]{\tiny\today}

\renewcommand{\headrulewidth}{1pt}
\renewcommand{\headrule}{
    \hbox to\headwidth{\color{blue}\leaders\hrule height \headrulewidth\hfill}
}

% Watermark
\usepackage{eso-pic}
\usepackage{tikz}

\AddToShipoutPictureBG{%
    \begin{tikzpicture}[remember picture, overlay]
        \node[opacity=0.05] at (current page.center) {
            \includegraphics[width=0.6\paperwidth]{logo.png}
        };
    \end{tikzpicture}
}

% Line spacing
\usepackage{setspace}
\setstretch{1.25}

\title{Professional Document}
\author{John Doe}
\date{\today}

\begin{document}

% Title page without header/footer
\thispagestyle{empty}
\maketitle
\newpage

% Table of contents
\tableofcontents
\newpage

% Main content with headers/footers
\section{Introduction}
Content here...

\section{Main Content}
More content...

\end{document}
```

## Practice Exercises

### Exercise 1: Custom Layout
Create a document with:
- 1-inch margins on all sides
- Custom header with document title
- Footer with page numbers
- Colored header rule

### Exercise 2: Watermark
Add a watermark to a document:
- Use an image or text
- Set appropriate opacity
- Center on page

### Exercise 3: Multi-Column
Create a document with:
- Single-column introduction
- Two-column main content
- Single-column conclusion

## Key Takeaways

- `geometry` package controls page dimensions
- `fancyhdr` for custom headers/footers
- `\fancyhead[L/C/R]{}` for header sections
- `\fancyfoot[L/C/R]{}` for footer sections
- `\thispagestyle{empty}` removes header/footer from one page
- `eso-pic` for watermarks
- `multicol` for multi-column layouts
- `setspace` for line spacing
- `needspace` prevents orphaned headings

## Next Steps

In Chapter 10, you'll learn about:
- Including images
- Image positioning
- Figure captions
- Image formats

---

**Continue to:** [Chapter 10: Images and Graphics](chapter_10_images.md)
