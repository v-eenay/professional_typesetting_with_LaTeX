# Chapter 2: Document Structure

## The Preamble

The preamble is everything before `\begin{document}`. This is where you configure your document.

## Document Classes

Every LaTeX document starts with `\documentclass`:

```latex
\documentclass[options]{class}
```

### Common Document Classes

| Class | Purpose | Use For |
|-------|---------|---------|
| `article` | Short documents | Papers, articles, reports |
| `report` | Longer documents | Theses, long reports |
| `book` | Books | Books, long manuscripts |
| `letter` | Letters | Correspondence |
| `beamer` | Presentations | Slides |

### Document Class Options

Options go in square brackets `[...]`:

```latex
\documentclass[11pt, a4paper, twocolumn]{article}
```

**Font Size Options:**
- `10pt` - Default, small (1pt = 1/72 inch)
- `11pt` - Medium
- `12pt` - Large

**Paper Size Options:**
- `a4paper` - 210mm × 297mm (international standard)
- `letterpaper` - 8.5in × 11in (US standard)
- `a5paper`, `b5paper`, `legalpaper`

**Layout Options:**
- `oneside` - Single-sided printing (default for article)
- `twoside` - Double-sided printing (default for book)
- `onecolumn` - Single column (default)
- `twocolumn` - Two columns

**Examples:**
```latex
\documentclass{article}                    % Basic article, 10pt, letter paper
\documentclass[12pt]{article}              % Larger font
\documentclass[11pt, a4paper]{article}     % 11pt font, A4 paper
\documentclass[12pt, a4paper, twoside]{report}  % Report with multiple options
```

## Essential Packages

Packages extend LaTeX's functionality. Load them with `\usepackage`:

```latex
\usepackage[options]{packagename}
```

### Character Encoding Packages

**inputenc** - How you type characters:
```latex
\usepackage[utf8]{inputenc}
```
- `utf8` - Unicode standard, supports all languages (é, ñ, ü, 中, العربية)
- Always use `utf8` for modern documents

**fontenc** - How characters appear in PDF:
```latex
\usepackage[T1]{fontenc}
```
- `T1` - Extended encoding (256 characters vs 128 in default)
- Enables better hyphenation and searchable PDFs
- Always use `T1` for better quality

### Graphics Package

```latex
\usepackage{graphicx}
```
- Enables `\includegraphics{filename}` command
- Supports PNG, JPG, PDF formats
- Essential for including images

### Example Preamble

```latex
\documentclass[11pt, a4paper]{article}

% Essential packages
\usepackage[utf8]{inputenc}  % Character encoding
\usepackage[T1]{fontenc}     % Font encoding
\usepackage{graphicx}        % Images

% More packages as needed...
```

## Document Metadata

Define document information in the preamble:

```latex
\title{Document Title}
\author{Your Name}
\date{\today}  % or specific date: \date{January 15, 2024}
```

Then use `\maketitle` in the document body to display it:

```latex
\begin{document}

\maketitle  % Creates title page from metadata

% Rest of content...

\end{document}
```

### Date Options

```latex
\date{\today}           % Current date (auto-updates)
\date{January 15, 2024} % Specific date
\date{}                 % No date
```

### Multiple Authors

```latex
\author{John Doe \and Jane Smith \and Bob Johnson}
```

## Table of Contents

LaTeX can automatically generate a table of contents:

```latex
\tableofcontents
```

**How it works:**
1. LaTeX scans your document for `\section`, `\subsection`, etc.
2. Collects titles and page numbers
3. Generates formatted table of contents

**Important:** You need to compile twice:
- First compile: LaTeX collects section information
- Second compile: LaTeX inserts the table of contents

### Example with TOC

```latex
\documentclass[11pt, a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}

\title{My Research Paper}
\author{John Doe}
\date{\today}

\begin{document}

\maketitle

\tableofcontents
\newpage  % Start content on new page

\section{Introduction}
This is the introduction...

\section{Methods}
This is the methods section...

\section{Results}
This is the results section...

\section{Conclusion}
This is the conclusion...

\end{document}
```

## Page Breaks

Control where pages break:

```latex
\newpage      % Simple page break
\clearpage    % Page break + process pending figures/tables
\pagebreak    % Suggests a page break (LaTeX decides)
\nopagebreak  % Discourages page break at this point
```

**When to use:**
- `\newpage` - Most common, forces new page
- `\clearpage` - When you have figures/tables that need to be placed
- `\pagebreak` - Let LaTeX optimize the break
- `\nopagebreak` - Keep heading with following content

## Comments and Documentation

### Single-Line Comments

```latex
% This is a comment
This is visible text  % This part is ignored
```

### Multi-Line Comments

Use the `comment` package:

```latex
\usepackage{comment}

\begin{comment}
This entire block
is commented out
and won't appear
in the PDF
\end{comment}
```

### Documentation Best Practices

```latex
% ===================================================================
% FILE: document.tex
% DESCRIPTION: Research paper on machine learning
% AUTHOR: John Doe
% DATE: 2024-01-15
% ===================================================================

\documentclass[11pt, a4paper]{article}

% --- Essential Packages ---
\usepackage[utf8]{inputenc}  % Character encoding
\usepackage[T1]{fontenc}     % Font encoding
\usepackage{graphicx}        % Images

% --- Document Metadata ---
\title{Machine Learning Research}
\author{John Doe}
\date{\today}

% ===================================================================
% DOCUMENT BEGINS
% ===================================================================
\begin{document}

% --- Title Page ---
\maketitle
\newpage

% --- Table of Contents ---
\tableofcontents
\newpage

% --- Main Content ---
\section{Introduction}
Content here...

\end{document}
```

## Complete Example

Here's a well-structured document incorporating everything:

```latex
% ===================================================================
% FILE: research_paper.tex
% DESCRIPTION: Sample research paper structure
% ===================================================================

\documentclass[11pt, a4paper]{article}

% --- Essential Packages ---
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{graphicx}

% --- Document Metadata ---
\title{The Impact of Climate Change on Marine Ecosystems}
\author{Dr. Jane Smith \and Prof. John Doe}
\date{January 15, 2024}

% ===================================================================
% DOCUMENT BEGINS
% ===================================================================
\begin{document}

% --- Title Page ---
\maketitle

% --- Abstract ---
\begin{abstract}
This paper examines the effects of climate change on marine ecosystems,
focusing on coral reefs and fish populations. Our findings suggest
significant impacts over the next decade.
\end{abstract}

\newpage

% --- Table of Contents ---
\tableofcontents
\newpage

% --- Main Content ---
\section{Introduction}
Climate change poses significant threats to marine ecosystems worldwide.
This study investigates...

\section{Literature Review}
Previous research has shown...

\section{Methodology}
We conducted our research using...

\section{Results}
Our findings indicate...

\section{Discussion}
The results suggest...

\section{Conclusion}
In conclusion, climate change significantly impacts...

% --- References ---
\section{References}
[References would go here]

\end{document}
```

## Practice Exercises

### Exercise 1: Basic Structure
Create a document with:
- 12pt font, A4 paper
- Title: "My First Structured Document"
- Your name as author
- Today's date
- A table of contents
- Three sections: Introduction, Body, Conclusion

### Exercise 2: Multiple Authors
Create a document with three authors and include an abstract.

### Exercise 3: Comments
Add documentation comments to your preamble explaining what each package does.

## Common Issues and Solutions

### Issue 1: Table of Contents is Empty
**Problem:** TOC shows no entries
**Solution:** Compile twice - first pass collects data, second pass generates TOC

### Issue 2: Wrong Paper Size
**Problem:** Document doesn't fit on page
**Solution:** Check document class options: `\documentclass[a4paper]{article}`

### Issue 3: Special Characters Don't Display
**Problem:** Characters like é, ñ don't show correctly
**Solution:** Add `\usepackage[utf8]{inputenc}` to preamble

### Issue 4: Title Doesn't Appear
**Problem:** Defined `\title{}` but nothing shows
**Solution:** Add `\maketitle` in document body after `\begin{document}`

## Key Takeaways

- Document class defines the document type and basic layout
- Options control font size, paper size, and layout
- Essential packages: `inputenc`, `fontenc`, `graphicx`
- Metadata: `\title`, `\author`, `\date` + `\maketitle`
- `\tableofcontents` auto-generates TOC (compile twice!)
- Use comments `%` to document your code
- `\newpage` forces page breaks

## Next Steps

In Chapter 3, you'll learn about:
- Text formatting (bold, italic, underline)
- Font sizes and families
- Special characters and symbols
- Spacing and alignment

---

**Continue to:** [Chapter 3: Text Formatting](chapter_03_text_formatting.md)
