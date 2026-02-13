# Chapter 6: Tables

## Table Basics

Tables in LaTeX use two environments:
- `table` - Container for positioning and captions
- `tabular` - The actual grid of rows and columns

## Simple Tables

### Basic Syntax

```latex
\begin{tabular}{column specification}
    content & content & content \\
    content & content & content \\
\end{tabular}
```

### Column Specifications

| Code | Meaning |
|------|---------|
| `l` | Left-aligned column |
| `c` | Center-aligned column |
| `r` | Right-aligned column |
| `p{width}` | Paragraph column (text wraps) |
| `\|` | Vertical line |

### Table Syntax

- `&` - Separates columns (like Tab key)
- `\\` - Ends a row (new line)
- `\hline` - Horizontal line across all columns

### Example 1: Simple Table

```latex
\begin{tabular}{l c r}
    Left & Center & Right \\
    A & B & C \\
    1 & 2 & 3 \\
\end{tabular}
```

### Example 2: Table with Lines

```latex
\begin{tabular}{|l|c|r|}
    \hline
    Name & Age & Score \\
    \hline
    Alice & 20 & 95 \\
    Bob & 21 & 87 \\
    Charlie & 19 & 92 \\
    \hline
\end{tabular}
```

## The Table Environment

### Adding Captions and Positioning

```latex
\begin{table}[placement]
    \centering
    \begin{tabular}{|l|c|}
        \hline
        Item & Price \\
        \hline
        Apple & \$1.00 \\
        Banana & \$0.50 \\
        \hline
    \end{tabular}
    \caption{Fruit Prices}
    \label{tab:prices}
\end{table}
```

### Placement Options

| Option | Meaning |
|--------|---------|
| `h` | Here (approximately) |
| `t` | Top of page |
| `b` | Bottom of page |
| `p` | Separate page |
| `!` | Override LaTeX's placement rules |

**Common combinations:**
- `[h]` - Try to place here
- `[ht]` - Here or top
- `[htbp]` - Here, top, bottom, or separate page
- `[h!]` - Force here (override rules)

### Table Components

```latex
\centering          % Center table on page
\caption{Title}     % Table title (auto-numbered)
\label{tab:name}    % For cross-referencing
```

## Professional Tables with booktabs

### Loading the Package

```latex
\usepackage{booktabs}
```

### Professional Rules

Instead of `\hline`, use:
- `\toprule` - Thick top line
- `\midrule` - Medium middle line
- `\bottomrule` - Thick bottom line

### Example

```latex
\begin{table}[h]
    \centering
    \begin{tabular}{lcc}
        \toprule
        \textbf{Name} & \textbf{Age} & \textbf{Score} \\
        \midrule
        Alice & 20 & 95 \\
        Bob & 21 & 87 \\
        Charlie & 19 & 92 \\
        \bottomrule
    \end{tabular}
    \caption{Student Scores}
\end{table}
```

## Paragraph Columns

For text that needs to wrap:

```latex
\begin{tabular}{l p{6cm}}
    \toprule
    \textbf{Term} & \textbf{Definition} \\
    \midrule
    LaTeX & A document preparation system for high-quality typesetting \\
    Compiler & Software that converts source code into a PDF document \\
    \bottomrule
\end{tabular}
```

- `p{6cm}` - Column is 6cm wide, text wraps automatically

## Adjusting Table Appearance

### Font Size

```latex
\begin{table}[h]
    \centering
    \small  % or \footnotesize, \tiny
    \begin{tabular}{lcc}
        ...
    \end{tabular}
\end{table}
```

### Row Height

```latex
\renewcommand{\arraystretch}{1.5}  % 1.5x row height
```

### Column Width with tabularx

```latex
\usepackage{tabularx}

\begin{tabularx}{\textwidth}{l X c}
    \toprule
    Name & Description & Value \\
    \midrule
    Item 1 & Long description that will wrap & 100 \\
    Item 2 & Another long description & 200 \\
    \bottomrule
\end{tabularx}
```

- `X` column expands to fill available space
- `\textwidth` - Table spans full text width

## Colored Tables

### Loading Packages

```latex
\usepackage{xcolor}
\usepackage{colortbl}
```

### Defining Colors

```latex
\definecolor{headercolor}{RGB}{0, 51, 102}
\definecolor{rowcolor1}{RGB}{235, 241, 250}
```

### Coloring Rows

```latex
\begin{tabular}{lcc}
    \toprule
    \rowcolor{headercolor}
    \textcolor{white}{\textbf{Name}} & 
    \textcolor{white}{\textbf{Age}} & 
    \textcolor{white}{\textbf{Score}} \\
    \midrule
    \rowcolor{rowcolor1}
    Alice & 20 & 95 \\
    Bob & 21 & 87 \\
    \rowcolor{rowcolor1}
    Charlie & 19 & 92 \\
    \bottomrule
\end{tabular}
```

### Alternating Row Colors

```latex
\rowcolors{2}{rowcolor1}{white}  % Start at row 2, alternate colors

\begin{tabular}{lcc}
    \toprule
    \rowcolor{headercolor}
    \textcolor{white}{\textbf{Name}} & 
    \textcolor{white}{\textbf{Age}} & 
    \textcolor{white}{\textbf{Score}} \\
    \midrule
    Alice & 20 & 95 \\
    Bob & 21 & 87 \\
    Charlie & 19 & 92 \\
    \bottomrule
\end{tabular}
```

## Multi-Column and Multi-Row

### Multi-Column Cells

```latex
\usepackage{multirow}

\begin{tabular}{|l|c|c|}
    \hline
    \multicolumn{3}{|c|}{\textbf{Student Data}} \\
    \hline
    Name & Age & Score \\
    \hline
    Alice & 20 & 95 \\
    \hline
\end{tabular}
```

Syntax: `\multicolumn{num_cols}{alignment}{content}`

### Multi-Row Cells

```latex
\begin{tabular}{|l|c|c|}
    \hline
    \multirow{2}{*}{Group A} & Alice & 95 \\
                              & Bob & 87 \\
    \hline
\end{tabular}
```

Syntax: `\multirow{num_rows}{width}{content}`

## Complete Example

```latex
\documentclass[11pt, a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{booktabs}
\usepackage{tabularx}
\usepackage{xcolor}
\usepackage{colortbl}

% Define colors
\definecolor{headercolor}{RGB}{0, 51, 102}
\definecolor{rowcolor1}{RGB}{235, 241, 250}

% Increase row height
\renewcommand{\arraystretch}{1.3}

\begin{document}

\section{Student Performance}

\begin{table}[h]
    \centering
    \rowcolors{2}{rowcolor1}{white}
    \begin{tabular}{lcc}
        \toprule
        \rowcolor{headercolor}
        \textcolor{white}{\textbf{Student}} & 
        \textcolor{white}{\textbf{Midterm}} & 
        \textcolor{white}{\textbf{Final}} \\
        \midrule
        Alice Johnson & 85 & 92 \\
        Bob Smith & 78 & 84 \\
        Charlie Brown & 92 & 95 \\
        Diana Prince & 88 & 90 \\
        \bottomrule
    \end{tabular}
    \caption{Exam Scores}
    \label{tab:scores}
\end{table}

As shown in Table~\ref{tab:scores}, student performance improved 
from midterm to final exams.

\section{Course Schedule}

\begin{table}[h]
    \centering
    \small
    \begin{tabularx}{\textwidth}{l X c}
        \toprule
        \textbf{Week} & \textbf{Topic} & \textbf{Hours} \\
        \midrule
        1 & Introduction to LaTeX and document structure & 3 \\
        2 & Text formatting, fonts, and special characters & 3 \\
        3 & Lists, tables, and figures & 4 \\
        4 & Mathematical equations and symbols & 4 \\
        \bottomrule
    \end{tabularx}
    \caption{Course Outline}
\end{table}

\end{document}
```

## Practice Exercises

### Exercise 1: Basic Table
Create a table with 3 columns and 4 rows showing:
- Product names
- Prices
- Quantities

### Exercise 2: Professional Table
Create a table using `booktabs` with:
- Header row
- 5 data rows
- Caption and label
- Reference it in text

### Exercise 3: Colored Table
Create a table with:
- Colored header (dark blue, white text)
- Alternating row colors
- Professional rules

## Common Issues

### Issue 1: Table Too Wide
**Problem:** Table extends beyond page margins
**Solutions:**
- Use smaller font: `\small` or `\footnotesize`
- Use `tabularx` with `X` columns
- Rotate table: `\usepackage{rotating}` and `\begin{sidewaystable}`

### Issue 2: Text Doesn't Wrap
**Problem:** Long text in cell doesn't wrap
**Solution:** Use `p{width}` column instead of `l`, `c`, or `r`

### Issue 3: Uneven Row Heights
**Problem:** Rows have different heights
**Solution:** Add `\renewcommand{\arraystretch}{1.5}`

### Issue 4: Table Not Where Expected
**Problem:** Table appears on different page
**Solution:** Use `[h!]` placement or `\usepackage{float}` with `[H]`

## Key Takeaways

- Two environments: `table` (container) and `tabular` (grid)
- Column specs: `l` (left), `c` (center), `r` (right), `p{width}` (paragraph)
- `&` separates columns, `\\` ends rows
- `\hline` for basic lines, `booktabs` for professional tables
- `\caption{}` and `\label{}` for referencing
- `tabularx` with `X` columns for flexible width
- `colortbl` for colored rows and cells
- `\arraystretch` for row height

## Next Steps

In Chapter 7, you'll learn about:
- Defining custom colors
- Color models (RGB, HTML)
- Applying colors to text and backgrounds
- Design principles

---

**Continue to:** [Chapter 7: Colors and Design](chapter_07_colors_design.md)
