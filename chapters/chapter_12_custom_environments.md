# Chapter 12: Custom Environments

## What are Custom Environments?

Custom environments are reusable blocks of formatted content. They help maintain consistency and reduce repetitive code.

## Creating Basic Environments

### Syntax

```latex
\newenvironment{name}[args]{begin-code}{end-code}
```

### Simple Example

```latex
\newenvironment{important}{%
    \begin{center}
    \textbf{IMPORTANT:}\\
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

### Environment with Argument

```latex
\newenvironment{titled}[1]{%
    \begin{center}
    \textbf{#1}\\
    \hrule
}{%
    \end{center}
}
```

Usage:
```latex
\begin{titled}{My Title}
Content goes here.
\end{titled}
```

## Using tcolorbox

The `tcolorbox` package creates beautiful colored boxes.

### Loading the Package

```latex
\usepackage{tcolorbox}
```

### Basic Box

```latex
\begin{tcolorbox}
Content in a box.
\end{tcolorbox}
```

### Box with Options

```latex
\begin{tcolorbox}[
    colback=blue!10,      % Background color
    colframe=blue,        % Frame color
    title=Box Title       % Title
]
Content here.
\end{tcolorbox}
```

### Common Options

| Option | Description | Example |
|--------|-------------|---------|
| `colback` | Background color | `colback=gray!10` |
| `colframe` | Frame color | `colframe=blue` |
| `title` | Box title | `title=Important` |
| `fonttitle` | Title font | `fonttitle=\bfseries` |
| `coltitle` | Title text color | `coltitle=white` |
| `colbacktitle` | Title background | `colbacktitle=blue` |
| `rounded corners` | Rounded corners | `rounded corners` |
| `sharp corners` | Sharp corners | `sharp corners` |
| `boxrule` | Frame thickness | `boxrule=2pt` |

## Creating Custom Box Environments

### Information Box

```latex
\usepackage{tcolorbox}

\newenvironment{infobox}[1]{%
    \begin{tcolorbox}[
        colback=blue!5,
        colframe=blue!75!black,
        title=#1,
        fonttitle=\bfseries
    ]
}{%
    \end{tcolorbox}
}
```

Usage:
```latex
\begin{infobox}{Information}
This is important information.
\end{infobox}
```

### Warning Box

```latex
\newenvironment{warningbox}{%
    \begin{tcolorbox}[
        colback=yellow!10,
        colframe=red!75!black,
        title=Warning,
        fonttitle=\bfseries,
        coltitle=white,
        colbacktitle=red!75!black
    ]
}{%
    \end{tcolorbox}
}
```

### Success Box

```latex
\newenvironment{successbox}{%
    \begin{tcolorbox}[
        colback=green!5,
        colframe=green!75!black,
        title=Success,
        fonttitle=\bfseries
    ]
}{%
    \end{tcolorbox}
}
```

### Note Box

```latex
\newenvironment{notebox}{%
    \begin{tcolorbox}[
        colback=gray!5,
        colframe=gray!75!black,
        title=Note,
        fonttitle=\bfseries
    ]
}{%
    \end{tcolorbox}
}
```

## Advanced tcolorbox Features

### Box with Icon

```latex
\usepackage{fontawesome5}  % For icons

\newenvironment{tipbox}{%
    \begin{tcolorbox}[
        colback=blue!5,
        colframe=blue,
        title={\faLightbulb\ Tip},
        fonttitle=\bfseries
    ]
}{%
    \end{tcolorbox}
}
```

### Breakable Boxes

For boxes that can span multiple pages:

```latex
\begin{tcolorbox}[breakable]
Long content that may span multiple pages...
\end{tcolorbox}
```

### Box with Shadow

```latex
\begin{tcolorbox}[
    colback=white,
    colframe=blue,
    drop shadow
]
Content with shadow effect.
\end{tcolorbox}
```

## Complete Style File with Custom Environments

```latex
% customboxes.sty
\ProvidesPackage{customboxes}

\usepackage{tcolorbox}
\usepackage{xcolor}

% Define colors
\definecolor{infocolor}{RGB}{0, 102, 204}
\definecolor{warningcolor}{RGB}{220, 53, 69}
\definecolor{successcolor}{RGB}{40, 167, 69}
\definecolor{notecolor}{RGB}{108, 117, 125}

% Information box
\newenvironment{infobox}[1]{%
    \begin{tcolorbox}[
        colback=infocolor!5,
        colframe=infocolor,
        title=#1,
        fonttitle=\bfseries,
        coltitle=white,
        colbacktitle=infocolor
    ]
}{%
    \end{tcolorbox}
}

% Warning box
\newenvironment{warningbox}[1]{%
    \begin{tcolorbox}[
        colback=warningcolor!5,
        colframe=warningcolor,
        title=#1,
        fonttitle=\bfseries,
        coltitle=white,
        colbacktitle=warningcolor
    ]
}{%
    \end{tcolorbox}
}

% Success box
\newenvironment{successbox}[1]{%
    \begin{tcolorbox}[
        colback=successcolor!5,
        colframe=successcolor,
        title=#1,
        fonttitle=\bfseries,
        coltitle=white,
        colbacktitle=successcolor
    ]
}{%
    \end{tcolorbox}
}

% Note box
\newenvironment{notebox}[1]{%
    \begin{tcolorbox}[
        colback=notecolor!5,
        colframe=notecolor,
        title=#1,
        fonttitle=\bfseries
    ]
}{%
    \end{tcolorbox}
}

% Highlight box (no title)
\newenvironment{highlightbox}{%
    \begin{tcolorbox}[
        colback=yellow!10,
        colframe=yellow!75!black,
        boxrule=1pt
    ]
}{%
    \end{tcolorbox}
}

\endinput
```

### Using the Style File

```latex
\documentclass{article}
\usepackage{customboxes}

\begin{document}

\begin{infobox}{Information}
This is important information for the reader.
\end{infobox}

\begin{warningbox}{Warning}
Be careful with this operation!
\end{warningbox}

\begin{successbox}{Success}
Operation completed successfully.
\end{successbox}

\begin{notebox}{Note}
Remember to save your work regularly.
\end{notebox}

\begin{highlightbox}
This text is highlighted without a title.
\end{highlightbox}

\end{document}
```

## Practical Examples

### Example 1: Tutorial Document

```latex
\documentclass{article}
\usepackage{customboxes}

\title{LaTeX Tutorial}
\author{Instructor}
\date{\today}

\begin{document}

\maketitle

\section{Getting Started}

\begin{infobox}{Prerequisites}
Before starting, ensure you have:
\begin{itemize}
    \item LaTeX installed
    \item A text editor
    \item Basic computer skills
\end{itemize}
\end{infobox}

\section{Important Concepts}

\begin{warningbox}{Common Mistake}
Don't forget to compile your document twice when using cross-references!
\end{warningbox}

\begin{notebox}{Tip}
Use meaningful label names like \texttt{fig:diagram} instead of \texttt{fig:1}.
\end{notebox}

\section{Completion}

\begin{successbox}{Congratulations}
You've completed the tutorial!
\end{successbox}

\end{document}
```

### Example 2: Technical Documentation

```latex
\documentclass{article}
\usepackage{customboxes}

\begin{document}

\section{API Documentation}

\begin{infobox}{Endpoint Information}
\textbf{URL:} /api/users\\
\textbf{Method:} GET\\
\textbf{Auth required:} Yes
\end{infobox}

\begin{warningbox}{Rate Limiting}
This endpoint is rate-limited to 100 requests per hour.
\end{warningbox}

\begin{successbox}{Success Response}
\textbf{Code:} 200\\
\textbf{Content:} \texttt{\{"users": [...]\}}
\end{successbox}

\end{document}
```

## Practice Exercises

### Exercise 1: Basic Environment
Create a custom environment for:
- Quotes with italic text
- Centered with gray background

### Exercise 2: Colored Boxes
Create three custom box environments:
- Definition box (blue)
- Example box (green)
- Exercise box (orange)

### Exercise 3: Complete Style
Create a style file with:
- 4 different box types
- Consistent color scheme
- Use in a sample document

## Key Takeaways

- `\newenvironment{name}{begin}{end}` creates environments
- `tcolorbox` package for beautiful boxes
- `colback` for background, `colframe` for border
- `title` option for box titles
- Create reusable environments in style files
- Use semantic names (infobox, warningbox)
- Consistent styling improves document quality
- Custom environments reduce code repetition

## Congratulations!

You've completed all 12 chapters of the LaTeX tutorial! You now have the knowledge to:
- Create structured documents
- Format text and content
- Design tables and include images
- Use colors and custom styling
- Create style files
- Use TikZ for graphics
- Build custom environments

## Next Steps

- **Capstone Project:** Apply everything you've learned by building a professional college brochure
- **LaTeX Cheatsheet:** Quick reference for all commands

---

**Continue to:** [Capstone Project](capstone_project.md)
