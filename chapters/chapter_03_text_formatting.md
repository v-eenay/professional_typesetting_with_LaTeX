# Chapter 3: Text Formatting

## Text Styles

LaTeX provides commands to change text appearance.

### Basic Text Styles

**Bold Text:**
```latex
\textbf{This text is bold}
```
Output: **This text is bold**

**Italic Text:**
```latex
\textit{This text is italic}
```
Output: *This text is italic*

**Underlined Text:**
```latex
\underline{This text is underlined}
```
Output: <u>This text is underlined</u>

**Monospace/Typewriter Text:**
```latex
\texttt{This looks like code}
```
Output: `This looks like code`

Use for: code snippets, email addresses, URLs

**Small Caps:**
```latex
\textsc{This is Small Caps}
```
Output: THIS IS SMALL CAPS (but smaller)

### Combining Styles

You can nest commands:

```latex
\textbf{\textit{Bold and italic}}
\textit{\texttt{Italic monospace}}
\underline{\textbf{Bold and underlined}}
```

## Font Sizes

LaTeX provides relative font size commands:

```latex
{\tiny Tiny text}
{\scriptsize Script size}
{\footnotesize Footnote size}
{\small Small text}
{\normalsize Normal text}  % Default
{\large Large text}
{\Large Larger text}
{\LARGE Even larger}
{\huge Huge text}
{\Huge Hugest text}
```

### Size Comparison

From smallest to largest:
1. `\tiny` - Smallest
2. `\scriptsize` - For superscripts
3. `\footnotesize` - For footnotes
4. `\small` - Slightly smaller
5. `\normalsize` - Default body text
6. `\large` - Slightly larger
7. `\Large` - Larger
8. `\LARGE` - Even larger
9. `\huge` - Very large
10. `\Huge` - Largest

### Using Font Sizes

**Method 1: Curly Braces (Local)**
```latex
This is normal text. {\large This is large.} Back to normal.
```

**Method 2: Declaration (Until Changed)**
```latex
\large
All text from here is large.

\normalsize
Back to normal size.
```

## Font Families

LaTeX has three main font families:

### Roman (Serif) - Default
```latex
\textrm{Roman text} or {\rmfamily Roman text}
```
Use for: Body text, traditional documents

### Sans Serif
```latex
\textsf{Sans serif text} or {\sffamily Sans serif text}
```
Use for: Headings, modern documents, presentations

### Monospace (Typewriter)
```latex
\texttt{Monospace text} or {\ttfamily Monospace text}
```
Use for: Code, technical content

### Changing Default Font

```latex
\renewcommand{\familydefault}{\sfdefault}  % Sans serif default
\renewcommand{\familydefault}{\ttdefault}  % Monospace default
\renewcommand{\familydefault}{\rmdefault}  % Roman default (original)
```

## Special Characters

### Characters Requiring Escape

These characters have special meaning in LaTeX:

```latex
\&  →  &   (ampersand)
\%  →  %   (percent)
\$  →  $   (dollar)
\_  →  _   (underscore)
\#  →  #   (hash)
\{  →  {   (left brace)
\}  →  }   (right brace)
\textbackslash  →  \  (backslash)
```

**Example:**
```latex
The price is \$50, a 10\% discount. Email: user\_name@example.com
```

### Quotation Marks

**Wrong:**
```latex
"Hello"  % Produces ugly quotes
```

**Correct:**
```latex
``Hello''  % Two backticks and two apostrophes
`Single quotes'  % One backtick and one apostrophe
```

### Dashes and Hyphens

LaTeX has different dash lengths:

```latex
-        →  -   (hyphen: in-text)
--       →  –   (en-dash: ranges like 1–10)
---      →  —   (em-dash: punctuation—like this)
```

**Examples:**
```latex
state-of-the-art        % Hyphen in compound words
pages 10--25            % En-dash for ranges
LaTeX is great---really!  % Em-dash for breaks
```

### Special Symbols

```latex
\textcopyright  →  ©   (copyright)
\textregistered →  ®   (registered)
\texttrademark  →  ™   (trademark)
\pounds         →  £   (British pound)
\euro           →  €   (Euro - requires textcomp package)
\dots or \ldots →  …   (ellipsis)
```

## Spacing

### Horizontal Spacing

**Small Spaces:**
```latex
\,      % Thin space
\:      % Medium space
\;      % Thick space
\quad   % 1em space (width of 'M')
\qquad  % 2em space
```

**Custom Space:**
```latex
\hspace{2cm}    % 2 centimeter space
\hspace{10mm}   % 10 millimeter space
\hspace{1in}    % 1 inch space
```

**Example:**
```latex
Word1\quad Word2\qquad Word3\hspace{2cm}Word4
```

### Vertical Spacing

**Small Spaces:**
```latex
\smallskip   % Small vertical space
\medskip     % Medium vertical space
\bigskip     % Large vertical space
```

**Custom Space:**
```latex
\vspace{1cm}     % 1 centimeter vertical space
\vspace{5mm}     % 5 millimeter vertical space
\vspace{0.5in}   % Half inch vertical space
```

**Line Break with Space:**
```latex
First line\\[0.5cm]Second line  % Line break + 0.5cm space
```

### Units of Measurement

| Unit | Meaning | Example |
|------|---------|---------|
| `pt` | Point (1/72 inch) | `12pt` |
| `mm` | Millimeter | `10mm` |
| `cm` | Centimeter | `2cm` |
| `in` | Inch | `1in` |
| `em` | Width of 'M' in current font | `2em` |
| `ex` | Height of 'x' in current font | `1ex` |

### Preventing Line Breaks

**Non-Breaking Space:**
```latex
Dr.~Smith    % ~ creates space that won't break across lines
Figure~5     % Keeps "Figure" and "5" together
```

## Text Alignment

### Center Alignment

```latex
\begin{center}
This text is centered.
\end{center}
```

### Left Alignment

```latex
\begin{flushleft}
This text is left-aligned.
\end{flushleft}
```

### Right Alignment

```latex
\begin{flushright}
This text is right-aligned.
\end{flushright}
```

### Example

```latex
\begin{center}
{\Large \textbf{Centered Title}}\\[0.5cm]
{\large Subtitle}
\end{center}

\begin{flushright}
Author Name\\
Date: \today
\end{flushright}
```

## Line and Paragraph Spacing

### Line Spacing

Use the `setspace` package:

```latex
\usepackage{setspace}

\singlespacing      % Single spacing
\onehalfspacing     % 1.5 spacing
\doublespacing      % Double spacing
```

**Custom Spacing:**
```latex
\setstretch{1.25}   % 1.25 line spacing
```

### Paragraph Spacing

**Paragraph Indentation:**
```latex
\setlength{\parindent}{0pt}     % No indentation
\setlength{\parindent}{1cm}     % 1cm indentation
```

**Space Between Paragraphs:**
```latex
\setlength{\parskip}{1em}       % 1em space between paragraphs
```

### Starting New Paragraphs

**Method 1: Blank Line**
```latex
First paragraph.

Second paragraph.
```

**Method 2: `\par` Command**
```latex
First paragraph.\par
Second paragraph.
```

## Emphasis

### Semantic Emphasis

```latex
\emph{emphasized text}
```

- In roman text, produces italic
- In italic text, produces roman (switches back)
- Better than `\textit{}` for semantic emphasis

**Example:**
```latex
This is \emph{important}. 
\textit{This is italic with \emph{emphasis} inside.}
```

## Complete Example

```latex
\documentclass[11pt, a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{setspace}

\begin{document}

% Title with different sizes and styles
\begin{center}
{\Huge \textbf{Text Formatting Guide}}\\[0.5cm]
{\Large \textit{A Comprehensive Overview}}\\[0.3cm]
{\large by John Doe}
\end{center}

\vspace{1cm}

% Body text with various formatting
\section{Introduction}

This document demonstrates \textbf{bold}, \textit{italic}, and 
\underline{underlined} text. You can also use \texttt{monospace} 
for code or \textsc{Small Caps} for emphasis.

\subsection{Special Characters}

The price is \$50 with a 10\% discount. Contact us at 
\texttt{info@example.com}. Copyright \textcopyright\ 2024.

\subsection{Quotations}

As Einstein said, ``Imagination is more important than knowledge.''

\subsection{Dashes}

\begin{itemize}
    \item Hyphen: state-of-the-art
    \item En-dash: pages 10--25
    \item Em-dash: LaTeX is powerful---and free!
\end{itemize}

\subsection{Font Sizes}

{\tiny Tiny} {\small Small} {\normalsize Normal} 
{\large Large} {\Large Larger} {\huge Huge}

\subsection{Alignment}

\begin{center}
This is centered text.
\end{center}

\begin{flushright}
This is right-aligned.
\end{flushright}

\end{document}
```

## Practice Exercises

### Exercise 1: Text Styles
Create a document with:
- A bold title
- An italic subtitle
- A paragraph with bold, italic, and underlined words
- A monospace email address

### Exercise 2: Special Characters
Write a sentence containing: $, %, &, _, #, and proper quotation marks.

### Exercise 3: Font Sizes
Create a title page with:
- Huge title
- Large subtitle
- Normal author name
- Small date

### Exercise 4: Alignment
Create a document with:
- Centered title
- Left-aligned body text
- Right-aligned signature

## Common Mistakes

1. **Using straight quotes:** Use `` and '' instead of "
2. **Wrong dash:** Use `--` for ranges, not `-`
3. **Forgetting to escape:** `$50` won't work, use `\$50`
4. **Inconsistent spacing:** Use `~` for non-breaking spaces
5. **Overusing underline:** Prefer bold or italic for emphasis

## Key Takeaways

- `\textbf{}` for bold, `\textit{}` for italic
- Font sizes: `\tiny` to `\Huge`
- Escape special characters: `\$`, `\%`, `\&`, `\_`, `\#`
- Proper quotes: `` and ''
- Three dash types: `-`, `--`, `---`
- Spacing: `\hspace{}`, `\vspace{}`, `~`
- Alignment: `center`, `flushleft`, `flushright`

## Next Steps

In Chapter 4, you'll learn about:
- Section hierarchy
- Numbered and unnumbered sections
- Cross-referencing
- Document organization

---

**Continue to:** [Chapter 4: Sections and Hierarchy](chapter_04_sections_hierarchy.md)
