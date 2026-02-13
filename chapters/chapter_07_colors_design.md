# Chapter 7: Colors and Design

## Introduction to Colors in LaTeX

The `xcolor` package provides comprehensive color support.

```latex
\usepackage{xcolor}
```

## Using Predefined Colors

LaTeX includes many predefined colors:

```latex
\textcolor{red}{This text is red}
\textcolor{blue}{This text is blue}
\textcolor{green}{This text is green}
```

### Available Predefined Colors

**Basic colors:**
- `red`, `green`, `blue`
- `cyan`, `magenta`, `yellow`
- `black`, `white`, `gray`

**Extended colors (with xcolor):**
- `brown`, `lime`, `olive`, `orange`
- `pink`, `purple`, `teal`, `violet`
- `darkgray`, `lightgray`

## Defining Custom Colors

### RGB Color Model

RGB uses Red, Green, Blue values (0-255):

```latex
\definecolor{myblue}{RGB}{0, 51, 102}
\definecolor{mygold}{RGB}{204, 153, 51}
\definecolor{lightgray}{RGB}{240, 240, 240}
```

**Usage:**
```latex
\textcolor{myblue}{Custom blue text}
```

### HTML Color Model

Use hex codes:

```latex
\definecolor{webblue}{HTML}{003366}
\definecolor{webgold}{HTML}{CC9933}
```

### Gray Scale

Values from 0 (black) to 1 (white):

```latex
\definecolor{mediumgray}{gray}{0.5}
\definecolor{lightgray}{gray}{0.9}
```

## Applying Colors

### Colored Text

```latex
\textcolor{color}{text}
```

**Example:**
```latex
This is \textcolor{red}{red text} in a sentence.
```

### Colored Backgrounds

```latex
\colorbox{color}{text}
```

**Example:**
```latex
\colorbox{yellow}{Highlighted text}
```

### Colored Box with Frame

```latex
\fcolorbox{frame-color}{background-color}{text}
```

**Example:**
```latex
\fcolorbox{red}{yellow}{Warning!}
```

### Changing Text Color for Block

```latex
{\color{blue}
All text in this block is blue.
This continues until the closing brace.
}
Back to normal color.
```

## Page Background Color

```latex
\pagecolor{color}
```

**Example:**
```latex
\pagecolor{lightgray}  % Sets page background to light gray
```

## Color in Document Elements

### Colored Sections

```latex
\usepackage{titlesec}

\titleformat{\section}
  {\normalfont\Large\bfseries\color{blue}}
  {\thesection}{1em}{}
```

### Colored Lists

```latex
\usepackage{enumitem}

\setlist[itemize]{label=\textcolor{blue}{$\bullet$}}
\setlist[enumerate]{label=\textcolor{red}{\arabic*.}}
```

### Colored Tables

```latex
\usepackage{colortbl}

\rowcolor{blue}  % Color one row
\cellcolor{red}  % Color one cell
\columncolor{green}  % Color entire column
```

## Design Principles

### Color Harmony

**Monochromatic:** Variations of one color
```latex
\definecolor{darkblue}{RGB}{0, 51, 102}
\definecolor{medblue}{RGB}{51, 102, 153}
\definecolor{lightblue}{RGB}{153, 204, 255}
```

**Complementary:** Opposite colors
```latex
\definecolor{blue}{RGB}{0, 51, 102}
\definecolor{orange}{RGB}{255, 153, 51}
```

**Analogous:** Adjacent colors
```latex
\definecolor{blue}{RGB}{0, 102, 204}
\definecolor{purple}{RGB}{102, 0, 204}
\definecolor{cyan}{RGB}{0, 204, 204}
```

### Professional Color Schemes

**Academic/Professional:**
```latex
\definecolor{darkblue}{RGB}{0, 51, 102}      % Headers
\definecolor{mediumgray}{RGB}{128, 128, 128}  % Body text
\definecolor{lightgray}{RGB}{240, 240, 240}   % Backgrounds
```

**Modern/Tech:**
```latex
\definecolor{techblue}{RGB}{0, 123, 255}
\definecolor{techgray}{RGB}{108, 117, 125}
\definecolor{techlight}{RGB}{248, 249, 250}
```

**Warm/Creative:**
```latex
\definecolor{warmred}{RGB}{220, 53, 69}
\definecolor{warmorange}{RGB}{253, 126, 20}
\definecolor{warmyellow}{RGB}{255, 193, 7}
```

### Accessibility Guidelines

1. **Sufficient Contrast:** Ensure text is readable
   - Dark text on light background
   - Light text on dark background

2. **Don't Rely on Color Alone:** Use icons, patterns, or text labels

3. **Color-Blind Friendly:**
   - Avoid red-green combinations
   - Use blue-orange instead

4. **Test Your Colors:**
   ```latex
   % Good contrast
   \textcolor{black}{Text} on white background
   \colorbox{darkblue}{\textcolor{white}{Text}}
   
   % Poor contrast (avoid)
   \textcolor{yellow}{Text} on white background
   ```

## Complete Example

```latex
\documentclass[11pt, a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{xcolor}
\usepackage{titlesec}
\usepackage{enumitem}

% Define custom colors
\definecolor{primaryblue}{RGB}{0, 51, 102}
\definecolor{accentgold}{RGB}{204, 153, 51}
\definecolor{lightgray}{RGB}{240, 240, 240}
\definecolor{darkgray}{RGB}{64, 64, 64}

% Customize sections
\titleformat{\section}
  {\normalfont\Large\bfseries\color{primaryblue}}
  {\thesection}{1em}{}

\titleformat{\subsection}
  {\normalfont\large\bfseries\color{accentgold}}
  {\thesubsection}{1em}{}

% Customize lists
\setlist[itemize]{label=\textcolor{accentgold}{$\bullet$}}

\begin{document}

\begin{center}
{\Huge \textcolor{primaryblue}{\textbf{Color Design Guide}}}\\[0.5cm]
{\Large \textcolor{darkgray}{Professional Document Styling}}
\end{center}

\vspace{1cm}

\section{Introduction}

This document demonstrates \textcolor{primaryblue}{professional color usage} 
in LaTeX documents. Colors can enhance readability and visual appeal.

\subsection{Key Features}

\begin{itemize}
    \item \textcolor{primaryblue}{Consistent color scheme}
    \item \textcolor{accentgold}{Strategic accent colors}
    \item High contrast for readability
\end{itemize}

\section{Color Applications}

\subsection{Text Highlighting}

Important information can be \colorbox{lightgray}{highlighted with backgrounds} 
or \textcolor{primaryblue}{colored text}.

\subsection{Warnings and Notes}

\fcolorbox{accentgold}{lightgray}{%
    \parbox{0.9\textwidth}{%
        \textbf{Note:} This is an important note with a colored border.
    }
}

\section{Best Practices}

\begin{enumerate}
    \item Use colors consistently throughout the document
    \item Maintain sufficient contrast for readability
    \item Limit your color palette to 2-3 main colors
    \item Test colors in both print and digital formats
\end{enumerate}

\end{document}
```

## Practice Exercises

### Exercise 1: Define Colors
Create a document with:
- 3 custom colors (RGB)
- Use them for headings, text, and backgrounds

### Exercise 2: Color Scheme
Design a color scheme for:
- A technical report (blues and grays)
- A creative portfolio (warm colors)

### Exercise 3: Colored Elements
Create a document with:
- Colored section headings
- Colored bullet points
- Highlighted text boxes

## Key Takeaways

- `\usepackage{xcolor}` for color support
- `\definecolor{name}{model}{values}` to create colors
- RGB model: values 0-255 for Red, Green, Blue
- `\textcolor{color}{text}` for colored text
- `\colorbox{color}{text}` for backgrounds
- Use 2-3 colors maximum for professional look
- Ensure sufficient contrast for readability
- Consider accessibility and color-blind users

## Next Steps

In Chapter 8, you'll learn about:
- Creating custom style files (.sty)
- Separating content from formatting
- Reusable styling
- Package development basics

---

**Continue to:** [Chapter 8: Custom Styling](chapter_08_custom_styling.md)
