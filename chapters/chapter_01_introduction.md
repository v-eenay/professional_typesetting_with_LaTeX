# Chapter 1: Introduction to LaTeX

## What is LaTeX?

LaTeX (pronounced "LAY-tek" or "LAH-tek") is a document preparation system used for creating professional-looking documents. Unlike word processors like Microsoft Word where you see the final result as you type (WYSIWYG - What You See Is What You Get), LaTeX uses a different approach:

1. You write plain text with special commands
2. LaTeX compiles your text into a beautifully formatted PDF
3. LaTeX handles all the formatting automatically

Think of it like this:
- **Word Processor**: You're a painter directly painting on canvas
- **LaTeX**: You're an architect writing blueprints, and LaTeX builds the house

## Why Use LaTeX?

### Advantages
- **Professional Quality**: Documents look publication-ready
- **Consistency**: Formatting is automatic and uniform throughout
- **Mathematical Equations**: Best tool for complex math formulas
- **Large Documents**: Handles books, theses, and reports efficiently
- **Cross-References**: Automatic numbering for sections, figures, tables
- **Bibliography Management**: Easy citation and reference management
- **Free and Open Source**: No licensing costs

### When to Use LaTeX
- Academic papers and theses
- Scientific articles with equations
- Books and technical documentation
- Resumes and CVs
- Presentations (with Beamer)
- Any document requiring professional typography

### When NOT to Use LaTeX
- Quick notes or drafts
- Documents with heavy collaboration from non-technical users
- Documents requiring frequent visual tweaking
- Simple letters or memos (though you can!)

## How LaTeX Works

### The Workflow

```
1. Write Source Code          2. Compile              3. View PDF
   (plain text + commands) ──────> LaTeX Engine ──────> Beautiful Document
   
   example.tex                                          example.pdf
```

### Example

**What you write:**
```latex
\documentclass{article}
\begin{document}
Hello, \textbf{LaTeX} world!
\end{document}
```

**What you get:**
A PDF with "Hello, **LaTeX** world!" where LaTeX is in bold.

## LaTeX vs Word Processors

| Feature | LaTeX | Word Processor |
|---------|-------|----------------|
| Learning Curve | Steeper | Gentle |
| Control | High precision | Visual control |
| Math Equations | Excellent | Limited |
| Large Documents | Excellent | Can be slow |
| Consistency | Automatic | Manual effort |
| Collaboration | Text-based (Git-friendly) | Binary files |
| Cost | Free | Often paid |

## Setting Up LaTeX

### Option 1: Overleaf (Recommended for Beginners)

**Overleaf** is an online LaTeX editor - no installation needed!

1. Go to [overleaf.com](https://www.overleaf.com)
2. Create a free account
3. Click "New Project" → "Blank Project"
4. Start writing!

**Advantages:**
- No installation required
- Works on any device with internet
- Real-time collaboration
- Automatic compilation
- Built-in templates

### Option 2: Local Installation

For offline work, install a LaTeX distribution:

**Windows:**
- Install [MiKTeX](https://miktex.org/) or [TeX Live](https://www.tug.org/texlive/)
- Install an editor: [TeXstudio](https://www.texstudio.org/) or [TeXmaker](https://www.xm1math.net/texmaker/)

**Mac:**
- Install [MacTeX](https://www.tug.org/mactex/)
- Use TeXShop (included) or [TeXstudio](https://www.texstudio.org/)

**Linux:**
```bash
sudo apt-get install texlive-full  # Ubuntu/Debian
sudo dnf install texlive-scheme-full  # Fedora
```
- Install [TeXstudio](https://www.texstudio.org/) or use any text editor

## Your First LaTeX Document

Let's create a simple document to understand the basics.

### Step 1: Create a New File

In Overleaf or your editor, create a file named `first_document.tex`

### Step 2: Write the Code

```latex
\documentclass{article}

\begin{document}

Hello, World! This is my first LaTeX document.

\end{document}
```

### Step 3: Compile

- **Overleaf**: Click "Recompile" button
- **Local Editor**: Press F5 or click "Build" button

### Step 4: View the PDF

You should see a PDF with your text!

## Understanding the Structure

Every LaTeX document has two main parts:

### 1. Preamble (Before `\begin{document}`)

This is where you:
- Declare the document type
- Load packages (extensions)
- Define settings and custom commands

```latex
\documentclass{article}  % Document type
% Preamble goes here
```

### 2. Body (Between `\begin{document}` and `\end{document}`)

This is where your actual content goes:

```latex
\begin{document}
% Your content here
\end{document}
```

## Basic LaTeX Syntax

### Commands

Commands start with a backslash `\`:

```latex
\command
\command{required argument}
\command[optional argument]{required argument}
```

**Examples:**
```latex
\textbf{bold text}           % Makes text bold
\section{Introduction}       % Creates a section
\documentclass[12pt]{article}  % Optional and required arguments
```

### Environments

Environments are blocks with beginning and end:

```latex
\begin{environmentname}
  content
\end{environmentname}
```

**Examples:**
```latex
\begin{document}
  Document content
\end{document}

\begin{itemize}
  \item First item
  \item Second item
\end{itemize}
```

### Comments

Use `%` for comments (ignored by LaTeX):

```latex
% This is a comment
This is visible text  % This comment is ignored
```

### Special Characters

Some characters have special meaning in LaTeX. To print them, use a backslash:

```latex
\&  →  &
\%  →  %
\$  →  $
\_  →  _
\{  →  {
\}  →  }
```

## Common Mistakes for Beginners

1. **Forgetting the backslash**: `textbf{text}` won't work, use `\textbf{text}`
2. **Unmatched braces**: Every `{` needs a matching `}`
3. **Missing `\end{document}`**: Document must be closed
4. **Typos in commands**: LaTeX is case-sensitive: `\Section` ≠ `\section`
5. **Not compiling**: Changes only appear after compilation

## Practice Exercise

Create a document with:
1. A title "My First Document"
2. A paragraph of text
3. Some **bold** text
4. Some *italic* text

**Solution:**
```latex
\documentclass{article}

\begin{document}

\section{My First Document}

This is a paragraph of regular text. Here is some \textbf{bold text} 
and here is some \textit{italic text}. I can even combine them: 
\textbf{\textit{bold and italic}}!

\end{document}
```

## Key Takeaways

- LaTeX separates content from formatting
- You write source code, LaTeX produces PDF
- Every document has a preamble and body
- Commands start with `\`
- Environments use `\begin{}` and `\end{}`
- Comments use `%`
- Compilation is required to see changes

## Next Steps

In Chapter 2, you'll learn about:
- Document classes and their options
- Essential packages
- Document metadata (title, author, date)
- Creating a table of contents

---

**Ready to continue?** Head to [Chapter 2: Document Structure](chapter_02_document_structure.md)
