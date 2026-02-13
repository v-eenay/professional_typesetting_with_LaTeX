# Part 7: Bibliography and Citations

**Navigation:** [🏠 Home](../README.md) | [📚 Chapters](../chapters/README.md) | [🎯 Capstone](README.md) | [📊 Progress](PROGRESS_TRACKER.md)

**Capstone Parts:** [Part 1](part1_setup_and_planning.md) | [Part 2](part2_document_class.md) | [Part 3](part3_style_package.md) | [Part 4](part4_main_document.md) | [Part 5](part5_content_files.md) | [Part 6](part6_tables_and_data.md) | [Part 7](part7_bibliography.md) ← You are here | [Part 8](part8_final_touches.md)

---

**Time Estimate:** 45-60 minutes  
**Difficulty:** ⭐⭐⭐ Intermediate  
**Prerequisites:** Parts 1-6 completed

## 🎯 What You'll Build

In this part, you'll create a bibliography database and add citations throughout your document. This demonstrates proper academic referencing.

## 📋 What You'll Learn

- How to create a .bib file
- Different types of bibliography entries
- How to cite sources in text
- How to generate a bibliography

## 📁 File You'll Create

```
kti_prospectus/
└── references.bib
```

---

## Step 1: Create references.bib

Create `references.bib` in your project root:

```bibtex
% ===================================================================
% FILE: references.bib
% DESCRIPTION: Bibliography database for KTI prospectus
% ===================================================================

% Books
@book{sommerville2016,
  author    = {Ian Sommerville},
  title     = {Software Engineering},
  edition   = {10th},
  publisher = {Pearson Education},
  year      = {2016},
  address   = {Boston, MA},
  isbn      = {978-0133943030}
}

@book{silberschatz2018,
  author    = {Abraham Silberschatz and Henry F. Korth and S. Sudarshan},
  title     = {Database System Concepts},
  edition   = {7th},
  publisher = {McGraw-Hill Education},
  year      = {2018},
  address   = {New York, NY},
  isbn      = {978-0078022159}
}

@book{tanenbaum2010,
  author    = {Andrew S. Tanenbaum and David J. Wetherall},
  title     = {Computer Networks},
  edition   = {5th},
  publisher = {Prentice Hall},
  year      = {2010},
  address   = {Upper Saddle River, NJ},
  isbn      = {978-0132126953}
}

@book{kotler2020,
  author    = {Philip Kotler and Gary Armstrong},
  title     = {Principles of Marketing},
  edition   = {18th},
  publisher = {Pearson},
  year      = {2020},
  address   = {Hoboken, NJ},
  isbn      = {978-0135766590}
}

@book{robbins2019,
  author    = {Stephen P. Robbins and Timothy A. Judge},
  title     = {Organizational Behavior},
  edition   = {18th},
  publisher = {Pearson},
  year      = {2019},
  address   = {New York, NY},
  isbn      = {978-0134729329}
}

% Journal Articles
@article{nepal_education2020,
  author  = {Sharma, Ramesh Kumar and Thapa, Sita Kumari},
  title   = {Challenges and Opportunities in Technical Education in Nepal},
  journal = {Journal of Nepalese Education},
  year    = {2020},
  volume  = {15},
  number  = {2},
  pages   = {45--62},
  doi     = {10.1234/jne.2020.15.2.45}
}

@article{ict_nepal2021,
  author  = {Yadav, Bikash Prasad and Koirala, Rajendra Prasad},
  title   = {ICT Integration in Higher Education: A Case Study from Eastern Nepal},
  journal = {Asian Journal of Education and Technology},
  year    = {2021},
  volume  = {8},
  number  = {1},
  pages   = {112--128},
  doi     = {10.5678/ajet.2021.8.1.112}
}

% Conference Papers
@inproceedings{biratnagar_tech2022,
  author    = {Adhikari, Prakash Chandra and Shrestha, Kamala Devi},
  title     = {Developing IT Skills for Industry 4.0: Experiences from Biratnagar},
  booktitle = {Proceedings of the Nepal Technology Conference},
  year      = {2022},
  pages     = {234--241},
  address   = {Kathmandu, Nepal},
  month     = {March}
}

% Online Resources
@online{ugc_nepal,
  author       = {{University Grants Commission}},
  title        = {Higher Education in Nepal: Standards and Guidelines},
  year         = {2023},
  url          = {https://www.ugcnepal.edu.np/guidelines},
  urldate      = {2024-01-15},
  organization = {UGC Nepal}
}

@online{purbanchal_university,
  author       = {{Purbanchal University}},
  title        = {Academic Programs and Curriculum},
  year         = {2023},
  url          = {https://www.pu.edu.np/programs},
  urldate      = {2024-01-15},
  organization = {Purbanchal University}
}

% Reports
@techreport{nepal_it_report2023,
  author      = {{Nepal IT Industry Association}},
  title       = {State of IT Industry in Nepal 2023},
  institution = {Nepal IT Industry Association},
  year        = {2023},
  address     = {Kathmandu, Nepal},
  type        = {Annual Report}
}

@techreport{koshi_education2023,
  author      = {{Koshi Province Education Directorate}},
  title       = {Education Statistics: Koshi Province 2023},
  institution = {Ministry of Education, Koshi Province},
  year        = {2023},
  address     = {Biratnagar, Nepal},
  type        = {Statistical Report}
}

% Theses
@mastersthesis{sharma_thesis2021,
  author  = {Sharma, Anita Kumari},
  title   = {Impact of Practical Training on Employability of IT Graduates in Nepal},
  school  = {Tribhuvan University},
  year    = {2021},
  address = {Kathmandu, Nepal},
  type    = {Master's Thesis}
}

% Miscellaneous
@misc{ieee_standards,
  author       = {{IEEE Computer Society}},
  title        = {Software Engineering Body of Knowledge (SWEBOK)},
  year         = {2014},
  howpublished = {IEEE Computer Society Press},
  note         = {Version 3.0}
}
```

**What This Does:**
- Creates a database of references
- Different entry types for different source types
- All required fields for each entry type

**Entry Types Explained:**

```bibtex
@book{key,
  author    = {...},
  title     = {...},
  publisher = {...},
  year      = {...}
}
```
- `@book` - Entry type
- `{key}` - Citation key (used in \cite{key})
- Fields depend on entry type

**Common Entry Types:**
- `@book` - Books
- `@article` - Journal articles
- `@inproceedings` - Conference papers
- `@online` - Websites
- `@techreport` - Technical reports
- `@mastersthesis` - Master's theses
- `@phdthesis` - PhD dissertations
- `@misc` - Miscellaneous

---

## Step 2: Add Citations in Chapters

Now add citations throughout your document.

### In ch1_overview.tex

Add after "Our History" section:

```latex
Research shows that technical education plays a crucial role in economic development \cite{nepal_education2020}. The integration of ICT in higher education has been particularly impactful in Eastern Nepal \cite{ict_nepal2021}.
```

### In ch2_programs.tex

Add in BCA section:

```latex
Our curriculum follows industry-standard practices in software engineering \cite{sommerville2016} and database management \cite{silberschatz2018}. The networking courses are based on established principles \cite{tanenbaum2010}.
```

Add in BBA section:

```latex
The marketing curriculum is aligned with contemporary marketing principles \cite{kotler2020}, while organizational behavior courses follow modern management theories \cite{robbins2019}.
```

### In ch3_admissions.tex

Add in admission requirements section:

```latex
Our admission criteria comply with the standards set by the University Grants Commission \cite{ugc_nepal} and Purbanchal University \cite{purbanchal_university}.
```

### In ch4_facilities.tex

Add in technology infrastructure section:

```latex
The IT industry in Nepal is growing rapidly \cite{nepal_it_report2023}, and our facilities are designed to meet industry standards \cite{ieee_standards}.
```

### In ch5_student_life.tex

Add in industry interaction section:

```latex
Industry collaboration is essential for developing relevant skills \cite{biratnagar_tech2022}. Studies have shown that practical training significantly improves employability \cite{sharma_thesis2021}.
```

---

## Step 3: Compile with Bibliography

To generate the bibliography, you need to compile multiple times:

```bash
# First compilation
pdflatex main.tex

# Generate bibliography
biber main

# Second compilation (to include citations)
pdflatex main.tex

# Third compilation (to fix references)
pdflatex main.tex
```

**Why Multiple Compilations?**

1. **First pdflatex:** Creates .aux file with citation information
2. **biber:** Processes .bib file and creates .bbl file
3. **Second pdflatex:** Includes bibliography and citations
4. **Third pdflatex:** Resolves all cross-references

**Alternative (if using BibTeX instead of Biber):**

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

---

## Step 4: Citation Styles

### Basic Citations

```latex
\cite{key}                    % (Author, Year)
\cite{key1,key2}              % Multiple citations
\textcite{key}                % Author (Year) - in text
\parencite{key}               % (Author, Year) - in parentheses
```

### Advanced Citations

```latex
\cite[p.~25]{key}             % (Author, Year, p. 25)
\cite[see][]{key}             % (see Author, Year)
\cite[Chapter 3]{key}         % (Author, Year, Chapter 3)
```

### Examples in Text

```latex
According to \textcite{sommerville2016}, software engineering requires systematic approaches.

Research has shown positive outcomes \parencite{nepal_education2020}.

Multiple studies support this view \cite{sharma_thesis2021,ict_nepal2021}.

As noted by \textcite[p.~45]{kotler2020}, marketing strategies must adapt to local contexts.
```

---

## Step 5: Bibliography Customization

### Change Bibliography Title

In `main.tex`, change:

```latex
\printbibliography[title={References}]
```

To:

```latex
\printbibliography[title={Bibliography}]
% or
\printbibliography[title={Works Cited}]
```

### Filter Bibliography

Show only cited works:

```latex
\printbibliography[title={References}, nottype=online]  % Exclude online sources
\printbibliography[title={Online Resources}, type=online]  % Only online sources
```

### Multiple Bibliographies

```latex
\printbibliography[type=book, title={Books}]
\printbibliography[type=article, title={Journal Articles}]
\printbibliography[type=online, title={Online Resources}]
```

---

## Step 6: Verify Bibliography

Check that:

1. **All citations appear in text**
   - Look for `[?]` or `??` - indicates missing reference

2. **Bibliography generates**
   - Should appear at end of document
   - All cited works should be listed

3. **No warnings**
   - Check compilation log for warnings
   - Common: "Citation undefined" - need to recompile

4. **Proper formatting**
   - Author names correct
   - Years in parentheses
   - Proper punctuation

---

## Common Issues and Solutions

### Issue 1: Citations show as [?]

**Solution:** Compile multiple times (pdflatex → biber → pdflatex → pdflatex)

### Issue 2: Bibliography doesn't appear

**Solution:** 
- Check `\addbibresource{references.bib}` in preamble
- Ensure references.bib is in project root
- Run biber command

### Issue 3: "Empty bibliography"

**Solution:** Add at least one `\cite{}` command in your document

### Issue 4: Biber error

**Solution:**
- Delete auxiliary files (.aux, .bbl, .bcf, .blg)
- Recompile from scratch

---

## ✅ Verification Checklist

Before moving to Part 8, verify:

- [ ] references.bib created with 15+ entries
- [ ] Citations added in all 5 chapters
- [ ] Document compiles with biber
- [ ] Bibliography appears at end
- [ ] All citations resolved (no [?])
- [ ] Bibliography formatted correctly
- [ ] No compilation warnings about citations

---

## 🎯 What You've Accomplished

You now have:
- ✅ Complete bibliography database
- ✅ Citations throughout document
- ✅ Properly formatted references
- ✅ Academic credibility for your prospectus

---

## 🚀 Next Steps

**Part 8: Final Touches** - Polish your document, fix any remaining issues, and prepare for final submission.

---

## 💡 Pro Tips

1. **Use meaningful citation keys** - `sommerville2016` better than `ref1`
2. **Keep .bib file organized** - Group by type
3. **Cite as you write** - Don't wait until the end
4. **Check DOIs** - Include when available
5. **Backup .bib file** - It's valuable for future projects

---

## 📞 Need Help?

**Contact:**
- **Name:** Binay Koirala
- **Position:** Lecturer, Itahari International College
- **Location:** Dulari, Morang, Nepal
- **Email:** binaya.koirala@iic.edu.np | koiralavinay@gmail.com

---

**Estimated Time to Complete:** 45-60 minutes  
**Next Part:** Part 8 - Final Touches (1-2 hours)


---

## 🔗 Navigation

**Previous:** [← Part 6: Tables and Data](part6_tables_and_data.md)  
**Next:** [Part 8: Final Touches →](part8_final_touches.md)

**Main Pages:**
- 🏠 [Home](../README.md)
- 📚 [All Chapters](../chapters/README.md)
- 🎯 [Capstone Overview](README.md)
- 📊 [Progress Tracker](PROGRESS_TRACKER.md)
