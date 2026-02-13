# Chapter 15: Bibliography Management with BibTeX

## What is a Bibliography?

A bibliography is a list of sources (books, articles, websites) you referenced in your document. In academic writing, proper citation is essential.

### Why Use BibTeX?

**Manual approach problems:**
- Time-consuming to format each reference
- Easy to make mistakes
- Hard to change citation style
- Difficult to maintain consistency

**BibTeX benefits:**
- Automatic formatting
- Consistent style
- Easy to change styles
- Reusable database
- Automatic sorting

## How BibTeX Works

### The Process

```
1. Create .bib file     2. Cite in document    3. Compile
   (database)              (\cite{key})           (multiple times)
   
   references.bib    →    document.tex      →    document.pdf
```

### Compilation Steps

To generate bibliography, compile in this order:
1. `pdflatex document.tex` - First pass
2. `bibtex document` - Process bibliography
3. `pdflatex document.tex` - Second pass (insert citations)
4. `pdflatex document.tex` - Third pass (resolve references)

**Why multiple times?**
- First: LaTeX notes what you cited
- BibTeX: Formats those citations
- Second: LaTeX inserts formatted citations
- Third: LaTeX resolves page numbers

## Creating a .bib File

### Basic Structure

A `.bib` file is a database of references. Each entry has:
- **Entry type** (article, book, etc.)
- **Citation key** (unique identifier)
- **Fields** (author, title, year, etc.)

### Entry Format

```bibtex
@entrytype{citationkey,
    field1 = {value1},
    field2 = {value2},
    field3 = {value3}
}
```

**Important:**
- Entry type starts with `@`
- Citation key is unique identifier
- Fields separated by commas
- Values in curly braces `{}`
- Last field can omit comma

## Common Entry Types

### @article - Journal Article

```bibtex
@article{sharma2023machine,
    author = {Sharma, Rajesh Kumar and Thapa, Sita},
    title = {Machine Learning for Crop Yield Prediction in Nepal},
    journal = {Journal of Agricultural Technology},
    year = {2023},
    volume = {15},
    number = {3},
    pages = {245--260},
    month = {July}
}
```

**Required fields:** author, title, journal, year
**Optional fields:** volume, number, pages, month, note

### @book - Book

```bibtex
@book{adhikari2022agriculture,
    author = {Adhikari, Ram Prasad},
    title = {Modern Agriculture in Nepal: Practices and Challenges},
    publisher = {Kathmandu University Press},
    year = {2022},
    address = {Dhulikhel, Nepal},
    edition = {2nd}
}
```

**Required fields:** author/editor, title, publisher, year
**Optional fields:** volume, series, address, edition, month, note

### @inproceedings - Conference Paper

```bibtex
@inproceedings{yadav2023climate,
    author = {Yadav, Ramesh Kumar and Shrestha, Binod},
    title = {Climate Change Impact on Rice Production in Eastern Nepal},
    booktitle = {Proceedings of the International Conference on Agriculture},
    year = {2023},
    pages = {112--125},
    address = {Biratnagar, Nepal},
    month = {March}
}
```

**Required fields:** author, title, booktitle, year
**Optional fields:** editor, pages, organization, publisher, address, month

### @mastersthesis - Master's Thesis

```bibtex
@mastersthesis{thapa2022prediction,
    author = {Thapa, Sita Kumari},
    title = {Predictive Modeling for Agricultural Yield in Morang District},
    school = {Tribhuvan University},
    year = {2022},
    address = {Kathmandu, Nepal},
    month = {June}
}
```

**Required fields:** author, title, school, year
**Optional fields:** type, address, month, note

### @phdthesis - PhD Thesis

```bibtex
@phdthesis{sharma2021deep,
    author = {Sharma, Prakash},
    title = {Deep Learning Applications in Precision Agriculture},
    school = {Tribhuvan University},
    year = {2021},
    address = {Kathmandu, Nepal}
}
```

### @misc - Website or Other

```bibtex
@misc{nepal2023agriculture,
    author = {{Ministry of Agriculture and Livestock Development}},
    title = {Agricultural Statistics of Nepal 2023},
    year = {2023},
    howpublished = {\url{https://www.moald.gov.np/statistics}},
    note = {Accessed: 2024-01-15}
}
```

**Note:** Use double braces `{{}}` for organizational authors

### @techreport - Technical Report

```bibtex
@techreport{fao2023nepal,
    author = {{Food and Agriculture Organization}},
    title = {Nepal Agriculture Sector Report 2023},
    institution = {FAO Regional Office for Asia},
    year = {2023},
    number = {TR-2023-45},
    address = {Bangkok, Thailand}
}
```

## Complete .bib File Example

**File: references.bib**

```bibtex
% ===================================================================
% BIBLIOGRAPHY DATABASE
% Topic: Agriculture and Machine Learning in Nepal
% ===================================================================

% --- JOURNAL ARTICLES ---

@article{sharma2023machine,
    author = {Sharma, Rajesh Kumar and Thapa, Sita and Yadav, Ramesh},
    title = {Machine Learning Approaches for Crop Yield Prediction in Eastern Nepal},
    journal = {Journal of Agricultural Technology and Innovation},
    year = {2023},
    volume = {15},
    number = {3},
    pages = {245--260},
    month = {July},
    doi = {10.1234/jati.2023.15.3.245}
}

@article{adhikari2022climate,
    author = {Adhikari, Ram Prasad and Shrestha, Binod Kumar},
    title = {Climate Change Impacts on Rice Production in Morang District},
    journal = {Nepal Journal of Environmental Science},
    year = {2022},
    volume = {10},
    number = {2},
    pages = {89--105},
    month = {December}
}

% --- BOOKS ---

@book{poudel2021agriculture,
    author = {Poudel, Krishna Prasad},
    title = {Agricultural Practices in Nepal: Traditional and Modern Approaches},
    publisher = {Kathmandu University Press},
    year = {2021},
    address = {Dhulikhel, Nepal},
    edition = {3rd},
    isbn = {978-9937-0-1234-5}
}

@book{bishop2006pattern,
    author = {Bishop, Christopher M.},
    title = {Pattern Recognition and Machine Learning},
    publisher = {Springer},
    year = {2006},
    address = {New York, USA},
    isbn = {978-0-387-31073-2}
}

% --- CONFERENCE PAPERS ---

@inproceedings{thapa2023deep,
    author = {Thapa, Sita Kumari and Sharma, Prakash},
    title = {Deep Learning for Agricultural Yield Forecasting: A Case Study of Morang District},
    booktitle = {Proceedings of the 5th International Conference on AI in Agriculture},
    year = {2023},
    pages = {112--125},
    address = {Biratnagar, Nepal},
    month = {March},
    organization = {Nepal Computer Society}
}

% --- THESES ---

@mastersthesis{yadav2022prediction,
    author = {Yadav, Ramesh Kumar},
    title = {Predictive Modeling for Rice Yield Using Weather Data in Eastern Nepal},
    school = {Tribhuvan University, Institute of Engineering},
    year = {2022},
    address = {Dharan, Nepal},
    month = {June},
    type = {Master's thesis}
}

@phdthesis{shrestha2020precision,
    author = {Shrestha, Binod Kumar},
    title = {Precision Agriculture Technologies for Smallholder Farmers in Nepal},
    school = {Tribhuvan University},
    year = {2020},
    address = {Kathmandu, Nepal}
}

% --- TECHNICAL REPORTS ---

@techreport{moald2023statistics,
    author = {{Ministry of Agriculture and Livestock Development}},
    title = {Statistical Information on Nepalese Agriculture 2022/2023},
    institution = {Government of Nepal},
    year = {2023},
    address = {Kathmandu, Nepal},
    number = {MOALD-2023-01}
}

@techreport{fao2023nepal,
    author = {{Food and Agriculture Organization}},
    title = {Nepal: Country Programming Framework 2023-2027},
    institution = {FAO Regional Office for Asia and the Pacific},
    year = {2023},
    address = {Bangkok, Thailand},
    number = {FAO-RAP-2023-15}
}

% --- WEBSITES AND ONLINE RESOURCES ---

@misc{worldbank2023nepal,
    author = {{World Bank}},
    title = {Nepal Agriculture Sector Overview},
    year = {2023},
    howpublished = {\url{https://www.worldbank.org/en/country/nepal/agriculture}},
    note = {Accessed: 2024-01-15}
}

@misc{cbs2023data,
    author = {{Central Bureau of Statistics}},
    title = {Nepal in Figures 2023},
    year = {2023},
    howpublished = {\url{https://cbs.gov.np/nepal-in-figures-2023}},
    note = {Accessed: 2024-01-10}
}
```

## Using Citations in Your Document

### Basic Setup

In your document preamble:
```latex
\documentclass{article}

% For URLs in bibliography
\usepackage{url}

\begin{document}

% Your content with citations

% Bibliography at end
\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

### Citation Commands

**Basic citation:**
```latex
\cite{sharma2023machine}
```
Output: [1]

**Multiple citations:**
```latex
\cite{sharma2023machine, adhikari2022climate, poudel2021agriculture}
```
Output: [1, 2, 3]

**Citation with page number:**
```latex
\cite[p.~25]{sharma2023machine}
```
Output: [1, p. 25]

**Citation with page range:**
```latex
\cite[pp.~25--30]{sharma2023machine}
```
Output: [1, pp. 25-30]

### Example Usage

```latex
\section{Literature Review}

Machine learning has been successfully applied to agricultural prediction
\cite{sharma2023machine}. Recent studies in Nepal have focused on climate
change impacts \cite{adhikari2022climate, yadav2022prediction}.

Traditional agricultural practices are well documented \cite[Chapter~3]{poudel2021agriculture}.
The application of deep learning techniques shows promise \cite{thapa2023deep}.

According to government statistics \cite{moald2023statistics}, rice production
in Morang district has increased by 15\% over the past five years.
```

## Bibliography Styles

### Common Styles

**plain** - Entries sorted alphabetically, numbered
```latex
\bibliographystyle{plain}
```
Output: [1] Author. Title. Journal, year.

**alpha** - Entries with author-year labels
```latex
\bibliographystyle{alpha}
```
Output: [Sha23] Author. Title. Journal, year.

**abbrv** - Abbreviated names
```latex
\bibliographystyle{abbrv}
```
Output: [1] A. Author. Title. J. Name, year.

**unsrt** - Unsorted (order of citation)
```latex
\bibliographystyle{unsrt}
```

**ieeetr** - IEEE style
```latex
\bibliographystyle{ieeetr}
```

### Choosing a Style

Different fields prefer different styles:
- **Computer Science:** IEEE, ACM
- **Sciences:** plain, unsrt
- **Humanities:** Often use author-year (see BibLaTeX)

Check your institution's requirements!

## Complete Document Example

**File: thesis.tex**

```latex
\documentclass[12pt, a4paper]{report}

\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{url}

\title{Machine Learning for Crop Yield Prediction in Morang District}
\author{Sita Kumari Thapa}
\date{January 2024}

\begin{document}

\maketitle
\tableofcontents

\chapter{Introduction}

Agriculture is the backbone of Nepal's economy \cite{moald2023statistics}.
In Morang district, rice and wheat are the primary crops \cite{adhikari2022climate}.

\chapter{Literature Review}

\section{Machine Learning in Agriculture}

Recent advances in machine learning have enabled accurate crop yield
predictions \cite{sharma2023machine}. Deep learning approaches show
particular promise \cite{thapa2023deep}.

\section{Climate Change Impacts}

Climate change significantly affects agricultural productivity in Nepal
\cite{adhikari2022climate, fao2023nepal}. Studies in eastern Nepal
have documented these impacts \cite{yadav2022prediction}.

\section{Traditional Practices}

Traditional agricultural knowledge remains valuable \cite[Chapter~5]{poudel2021agriculture}.
Combining traditional and modern approaches yields best results \cite{shrestha2020precision}.

\chapter{Methodology}

We employed machine learning techniques similar to those described by
\cite{sharma2023machine} and \cite{bishop2006pattern}.

\chapter{Results}

Our results align with previous findings \cite{yadav2022prediction} and
government statistics \cite{moald2023statistics, cbs2023data}.

\chapter{Conclusion}

This research contributes to the growing body of work on agricultural
technology in Nepal \cite{sharma2023machine, thapa2023deep, shrestha2020precision}.

% Bibliography
\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

## Best Practices

### 1. Consistent Citation Keys

Use a consistent naming scheme:
```bibtex
author_year_keyword
sharma2023machine
adhikari2022climate
thapa2023deep
```

### 2. Complete Information

Include all available fields:
```bibtex
@article{sharma2023machine,
    author = {Sharma, Rajesh Kumar and Thapa, Sita},
    title = {Machine Learning for Crop Yield Prediction},
    journal = {Journal of Agricultural Technology},
    year = {2023},
    volume = {15},
    number = {3},
    pages = {245--260},
    month = {July},
    doi = {10.1234/jati.2023.15.3.245},  % Include DOI if available
    issn = {1234-5678}                    % Include ISSN if available
}
```

### 3. Author Names

**Single author:**
```bibtex
author = {Sharma, Rajesh Kumar}
```

**Multiple authors:**
```bibtex
author = {Sharma, Rajesh Kumar and Thapa, Sita and Yadav, Ramesh}
```

**Organizational author:**
```bibtex
author = {{Ministry of Agriculture}}
```
Note: Double braces prevent BibTeX from parsing as person name

### 4. Special Characters

Use LaTeX commands in .bib files:
```bibtex
title = {Agriculture in Pok{\'a}ra Valley}  % Accented characters
title = {The \$1000 Solution}                % Dollar sign
title = {50\% Increase in Yield}             % Percent sign
```

### 5. Page Ranges

Use double dash for page ranges:
```bibtex
pages = {245--260}  % Correct
pages = {245-260}   % Wrong (single dash)
```

## Practice Exercises

### Exercise 1: Create .bib File
Create a .bib file with:
- 2 journal articles
- 1 book
- 1 thesis
- 1 website

### Exercise 2: Citations
Create a document that:
- Cites all entries from Exercise 1
- Uses different citation styles
- Includes page numbers in citations

### Exercise 3: Real Bibliography
For your capstone project:
- Research 10 sources about your topic
- Create proper .bib entries
- Cite them in your document

## Common Issues and Solutions

### Issue 1: Bibliography Not Appearing
**Problem:** No bibliography in output
**Solutions:**
- Compile in correct order (latex, bibtex, latex, latex)
- Check .bib filename matches `\bibliography{}`
- Ensure you cited at least one entry
- Check for errors in .bib file

### Issue 2: Citation Shows [?]
**Problem:** Citations show as [?]
**Solutions:**
- Compile multiple times
- Check citation key spelling
- Ensure entry exists in .bib file

### Issue 3: Author Names Wrong
**Problem:** "Development Ministry of Agriculture"
**Solution:** Use double braces:
```bibtex
author = {{Ministry of Agriculture and Development}}
```

### Issue 4: Special Characters
**Problem:** Characters don't display correctly
**Solution:** Use LaTeX commands:
```bibtex
title = {Pok{\'a}ra}  % Not: Pokára
```

## Key Takeaways

- `.bib` file stores all references
- Each entry has type, key, and fields
- Cite with `\cite{key}`
- Compile: latex → bibtex → latex → latex
- Use `\bibliographystyle{}` to set style
- Use `\bibliography{filename}` to include bibliography
- Consistent citation keys important
- Include complete information
- Use double braces for organizations

## Next Steps

In Chapter 16, you'll learn about:
- Advanced citation commands
- BibLaTeX (modern alternative)
- Citation styles and customization
- Managing large bibliographies

---

**Continue to:** [Chapter 16: Advanced Citations](chapter_16_advanced_citations.md)
