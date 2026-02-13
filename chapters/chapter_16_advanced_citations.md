# Chapter 16: Advanced Citations and BibLaTeX

## Beyond Basic BibTeX

While BibTeX works well, BibLaTeX is a modern alternative with more features and flexibility.

### BibTeX vs BibLaTeX

| Feature | BibTeX | BibLaTeX |
|---------|--------|----------|
| Age | 1985 | 2006 |
| Flexibility | Limited | High |
| Citation styles | Fixed | Customizable |
| Unicode support | Limited | Full |
| Sorting options | Basic | Advanced |
| Localization | Limited | Extensive |

## Using BibLaTeX

### Basic Setup

```latex
\documentclass{article}

% Load biblatex
\usepackage[
    backend=biber,
    style=authoryear,
    sorting=nyt
]{biblatex}

% Add bibliography file
\addbibresource{references.bib}

\begin{document}

% Your content with citations

% Print bibliography
\printbibliography

\end{document}
```

### Compilation with BibLaTeX

Different from BibTeX:
1. `pdflatex document.tex`
2. `biber document` (not bibtex!)
3. `pdflatex document.tex`
4. `pdflatex document.tex`

### Common Styles

**Numeric (like BibTeX plain):**
```latex
\usepackage[style=numeric]{biblatex}
```
Output: [1], [2], [3]

**Author-Year:**
```latex
\usepackage[style=authoryear]{biblatex}
```
Output: (Sharma, 2023)

**Author-Year with Compact Format:**
```latex
\usepackage[style=authoryear-comp]{biblatex}
```
Output: (Sharma 2023)

**Alphabetic:**
```latex
\usepackage[style=alphabetic]{biblatex}
```
Output: [Sha23]

**Verbose (footnotes):**
```latex
\usepackage[style=verbose]{biblatex}
```

## Advanced Citation Commands

### BibLaTeX Citation Commands

**Parenthetical citation:**
```latex
\parencite{sharma2023machine}
```
Output: (Sharma, 2023)

**Textual citation:**
```latex
\textcite{sharma2023machine}
```
Output: Sharma (2023)

**Cite author only:**
```latex
\citeauthor{sharma2023machine}
```
Output: Sharma

**Cite year only:**
```latex
\citeyear{sharma2023machine}
```
Output: 2023

**Cite title:**
```latex
\citetitle{sharma2023machine}
```
Output: Machine Learning for Crop Yield Prediction

**Footnote citation:**
```latex
\footcite{sharma2023machine}
```

### Multiple Citations

```latex
\parencite{sharma2023machine, adhikari2022climate, poudel2021agriculture}
```
Output: (Sharma, 2023; Adhikari, 2022; Poudel, 2021)

### Pre and Post Notes

```latex
\parencite[see][p.~25]{sharma2023machine}
```
Output: (see Sharma, 2023, p. 25)

```latex
\parencite[Chapter~3]{poudel2021agriculture}
```
Output: (Poudel, 2021, Chapter 3)

## Customizing Bibliography

### Filtering Bibliography

**Only cited entries:**
```latex
\printbibliography
```

**All entries (even uncited):**
```latex
\nocite{*}
\printbibliography
```

**Specific entries:**
```latex
\nocite{sharma2023machine, adhikari2022climate}
\printbibliography
```

### Multiple Bibliographies

Split by type:

```latex
\printbibliography[type=article, title={Journal Articles}]
\printbibliography[type=book, title={Books}]
\printbibliography[type=thesis, title={Theses}]
```

Split by keyword:

```latex
% In .bib file, add keywords
@article{sharma2023machine,
    ...
    keywords = {machinelearning, nepal}
}

% In document
\printbibliography[keyword=machinelearning, title={Machine Learning References}]
\printbibliography[keyword=nepal, title={Nepal-Specific References}]
```

### Custom Titles

```latex
\printbibliography[title={References}]
\printbibliography[title={Bibliography}]
\printbibliography[title={Works Cited}]
```

## Complete Example with BibLaTeX

```latex
\documentclass[12pt, a4paper]{report}

\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}

% BibLaTeX setup
\usepackage[
    backend=biber,
    style=authoryear,
    sorting=nyt,
    maxbibnames=99,
    giveninits=true
]{biblatex}

\addbibresource{references.bib}

\title{Agricultural Technology in Eastern Nepal}
\author{Ramesh Kumar Yadav}
\date{January 2024}

\begin{document}

\maketitle
\tableofcontents

\chapter{Introduction}

According to \textcite{sharma2023machine}, machine learning shows great
promise for agricultural applications. This is supported by recent research
\parencite{adhikari2022climate, thapa2023deep}.

\chapter{Literature Review}

\section{Machine Learning Applications}

\citeauthor{sharma2023machine} (\citeyear{sharma2023machine}) demonstrated
that machine learning can accurately predict crop yields. As noted by
\textcite[p.~250]{sharma2023machine}, "accuracy rates exceeded 90\% in
controlled conditions."

\section{Climate Change Studies}

Climate change impacts have been extensively documented
\parencite{adhikari2022climate, fao2023nepal}. The work of
\citeauthor{yadav2022prediction} is particularly relevant to our study area.

\chapter{Methodology}

We followed the approach described by \textcite{sharma2023machine} and
incorporated techniques from \textcite{bishop2006pattern}.

\chapter{Conclusion}

This research builds on the foundation established by previous studies
\parencite{sharma2023machine, thapa2023deep, shrestha2020precision}.

% Print bibliography
\printbibliography[heading=bibintoc, title={References}]

\end{document}
```

## Managing Large Bibliographies

### Organizing .bib Files

For large projects, split by topic:

```
references/
├── machinelearning.bib
├── agriculture.bib
├── climate.bib
└── nepal_studies.bib
```

Load all:
```latex
\addbibresource{references/machinelearning.bib}
\addbibresource{references/agriculture.bib}
\addbibresource{references/climate.bib}
\addbibresource{references/nepal_studies.bib}
```

### Bibliography Management Tools

**JabRef** - Free, cross-platform
- GUI for managing .bib files
- Search and organize entries
- Import from databases
- Download: https://www.jabref.org/

**Zotero** - Free reference manager
- Browser extension for saving references
- Automatic metadata extraction
- Export to BibTeX
- Download: https://www.zotero.org/

**Mendeley** - Free reference manager
- PDF management
- Collaboration features
- BibTeX export
- Download: https://www.mendeley.com/

## Citation Styles for Different Fields

### Computer Science (IEEE)

```latex
\usepackage[style=ieee]{biblatex}
```

### Sciences (Numeric)

```latex
\usepackage[style=numeric-comp]{biblatex}
```

### Humanities (Author-Year)

```latex
\usepackage[style=authoryear]{biblatex}
```

### APA Style

```latex
\usepackage[style=apa]{biblatex}
```

### Chicago Style

```latex
\usepackage[style=chicago-authordate]{biblatex}
```

## Best Practices

### 1. Choose Appropriate Style

Check your institution's requirements:
- Thesis guidelines
- Journal submission requirements
- Department standards

### 2. Consistent Entry Quality

Ensure all entries have:
- Complete author information
- Accurate titles
- Publication details
- DOI when available

### 3. Regular Backups

Keep backups of your .bib files:
```bash
cp references.bib references_backup_2024-01-15.bib
```

### 4. Version Control

Use Git for .bib files:
```bash
git add references.bib
git commit -m "Added 5 new references on machine learning"
```

### 5. Validate Entries

Check for:
- Missing required fields
- Duplicate entries
- Formatting errors
- Special character issues

## Practice Exercises

### Exercise 1: BibLaTeX Setup
Convert a BibTeX document to BibLaTeX:
- Change to biblatex package
- Update citation commands
- Compile with biber

### Exercise 2: Multiple Bibliographies
Create a document with:
- Separate bibliographies for articles and books
- Custom titles for each
- Different sorting

### Exercise 3: Citation Styles
Try different citation styles:
- numeric
- authoryear
- alphabetic
Compare the output

## Common Issues

### Issue 1: Biber Not Found
**Problem:** `biber: command not found`
**Solution:**
- Install biber: `tlmgr install biber`
- Or use backend=bibtex in biblatex options

### Issue 2: Encoding Errors
**Problem:** Special characters don't display
**Solution:**
- Use UTF-8 encoding
- Add `\usepackage[utf8]{inputenc}`

### Issue 3: Style Not Found
**Problem:** `Package biblatex Error: Style 'xyz' not found`
**Solution:**
- Check style name spelling
- Install required package: `tlmgr install biblatex-xyz`

## Key Takeaways

- BibLaTeX is modern alternative to BibTeX
- More flexible citation commands
- Better Unicode support
- Compile with biber, not bibtex
- Multiple bibliography support
- Extensive customization options
- Use reference managers for large bibliographies
- Choose style based on field/requirements

## Congratulations!

You've completed all 16 chapters! You now know:
- LaTeX fundamentals
- Document structure and formatting
- Tables, lists, and images
- Colors and custom styling
- Document classes and modularity
- Bibliography management

**Next:** Apply everything in the Capstone Project!

---

**Continue to:** [Capstone Project](capstone_project.md)
