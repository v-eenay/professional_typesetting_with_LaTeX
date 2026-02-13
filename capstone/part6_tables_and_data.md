# Part 6: Tables and Data

**Navigation:** [🏠 Home](../README.md) | [📚 Chapters](../chapters/README.md) | [🎯 Capstone](README.md) | [📊 Progress](PROGRESS_TRACKER.md)

**Capstone Parts:** [Part 1](part1_setup_and_planning.md) | [Part 2](part2_document_class.md) | [Part 3](part3_style_package.md) | [Part 4](part4_main_document.md) | [Part 5](part5_content_files.md) | [Part 6](part6_tables_and_data.md) ← You are here | [Part 7](part7_bibliography.md) | [Part 8](part8_final_touches.md)

---

**Time Estimate:** 1-2 hours  
**Difficulty:** ⭐⭐⭐⭐ Advanced  
**Prerequisites:** Parts 1-5 completed

## 🎯 What You'll Build

In this part, you'll create complex tables with detailed program structures, fee information, and admission criteria. These tables will be included in your chapters.

## 📋 Files You'll Create

```
kti_prospectus/
└── tables/
    ├── program_structure.tex
    ├── fee_structure.tex
    └── admission_criteria.tex
```

---

## Step 1: Create Tables Folder

Create the `tables/` folder in your project directory.

---

## Step 2: Program Structure Table

Create `tables/program_structure.tex`:

```latex
% ===================================================================
% FILE: program_structure.tex
% DESCRIPTION: Detailed program structure for all three programs
% ===================================================================

\section{Detailed Program Structure}

\subsection{BCA Program Structure}

\begin{longtable}{clcp{5cm}c}
\toprule
\textbf{Sem} & \textbf{Course Code} & \textbf{Course Title} & \textbf{Description} & \textbf{Credits} \\
\midrule
\endfirsthead

\multicolumn{5}{c}{\textit{(Continued from previous page)}} \\
\toprule
\textbf{Sem} & \textbf{Course Code} & \textbf{Course Title} & \textbf{Description} & \textbf{Credits} \\
\midrule
\endhead

\midrule
\multicolumn{5}{r}{\textit{(Continued on next page)}} \\
\endfoot

\bottomrule
\caption{BCA Program Structure}
\endlastfoot

% First Semester
\multicolumn{5}{l}{\textbf{First Semester}} \\
\midrule
1 & BCA101 & Computer Fundamentals & Introduction to computers and IT & 3 \\
1 & BCA102 & C Programming & Programming basics with C & 3 \\
1 & BCA103 & Digital Logic & Logic gates and circuits & 3 \\
1 & BCA104 & Mathematics I & Calculus and algebra & 3 \\
1 & BCA105 & English I & Communication skills & 3 \\
\midrule
\multicolumn{4}{r}{\textbf{First Semester Total:}} & \textbf{15} \\
\midrule

% Second Semester
\multicolumn{5}{l}{\textbf{Second Semester}} \\
\midrule
2 & BCA201 & Data Structures & Arrays, linked lists, trees & 3 \\
2 & BCA202 & Object Oriented Programming & OOP with C++ & 3 \\
2 & BCA203 & Microprocessor & 8086 architecture & 3 \\
2 & BCA204 & Mathematics II & Statistics and probability & 3 \\
2 & BCA205 & English II & Business communication & 3 \\
\midrule
\multicolumn{4}{r}{\textbf{Second Semester Total:}} & \textbf{15} \\
\midrule

% Third Semester
\multicolumn{5}{l}{\textbf{Third Semester}} \\
\midrule
3 & BCA301 & Database Management System & SQL and database design & 3 \\
3 & BCA302 & Java Programming & Java fundamentals and OOP & 3 \\
3 & BCA303 & Computer Networks & Network protocols and architecture & 3 \\
3 & BCA304 & Numerical Methods & Computational mathematics & 3 \\
3 & BCA305 & System Analysis & Requirements and design & 3 \\
\midrule
\multicolumn{4}{r}{\textbf{Third Semester Total:}} & \textbf{15} \\
\midrule

% Fourth Semester
\multicolumn{5}{l}{\textbf{Fourth Semester}} \\
\midrule
4 & BCA401 & Operating Systems & OS concepts and Linux & 3 \\
4 & BCA402 & Web Technology I & HTML, CSS, JavaScript & 3 \\
4 & BCA403 & Software Engineering & SDLC and methodologies & 3 \\
4 & BCA404 & Data Communication & Communication fundamentals & 3 \\
4 & BCA405 & Organizational Behavior & Management principles & 3 \\
\midrule
\multicolumn{4}{r}{\textbf{Fourth Semester Total:}} & \textbf{15} \\
\midrule

% Fifth Semester
\multicolumn{5}{l}{\textbf{Fifth Semester}} \\
\midrule
5 & BCA501 & Design and Analysis of Algorithms & Algorithm complexity & 3 \\
5 & BCA502 & Web Technology II & PHP, MySQL, frameworks & 3 \\
5 & BCA503 & Mobile Programming & Android development & 3 \\
5 & BCA504 & Artificial Intelligence & AI fundamentals & 3 \\
5 & BCA505 & Elective I & Choose from elective list & 3 \\
\midrule
\multicolumn{4}{r}{\textbf{Fifth Semester Total:}} & \textbf{15} \\
\midrule

% Sixth Semester
\multicolumn{5}{l}{\textbf{Sixth Semester}} \\
\midrule
6 & BCA601 & Network Programming & Socket programming & 3 \\
6 & BCA602 & Cyber Security & Security principles & 3 \\
6 & BCA603 & Cloud Computing & Cloud platforms and services & 3 \\
6 & BCA604 & E-Commerce & Online business systems & 3 \\
6 & BCA605 & Elective II & Choose from elective list & 3 \\
\midrule
\multicolumn{4}{r}{\textbf{Sixth Semester Total:}} & \textbf{15} \\
\midrule

% Seventh Semester
\multicolumn{5}{l}{\textbf{Seventh Semester}} \\
\midrule
7 & BCA701 & Advanced Java Programming & Enterprise Java & 3 \\
7 & BCA702 & Data Science & Data analysis and visualization & 3 \\
7 & BCA703 & Project Management & Project planning and execution & 3 \\
7 & BCA704 & Elective III & Choose from elective list & 3 \\
7 & BCA705 & Minor Project & Small-scale project & 3 \\
\midrule
\multicolumn{4}{r}{\textbf{Seventh Semester Total:}} & \textbf{15} \\
\midrule

% Eighth Semester
\multicolumn{5}{l}{\textbf{Eighth Semester}} \\
\midrule
8 & BCA801 & Internship & 3-month industry internship & 6 \\
8 & BCA802 & Major Project & Final year project & 9 \\
\midrule
\multicolumn{4}{r}{\textbf{Eighth Semester Total:}} & \textbf{15} \\
\midrule
\midrule
\multicolumn{4}{r}{\textbf{GRAND TOTAL:}} & \textbf{126} \\

\end{longtable}

\subsection{Elective Courses}

Students can choose from the following elective courses:

\begin{table}[h]
\centering
\begin{tabular}{lp{8cm}}
\toprule
\textbf{Course Code} & \textbf{Course Title} \\
\midrule
BCAE01 & Machine Learning \\
BCAE02 & Internet of Things (IoT) \\
BCAE03 & Blockchain Technology \\
BCAE04 & Game Development \\
BCAE05 & Digital Marketing \\
BCAE06 & Graphics and Animation \\
BCAE07 & DevOps and CI/CD \\
BCAE08 & Natural Language Processing \\
\bottomrule
\end{tabular}
\caption{BCA Elective Courses}
\end{table}
```

**What This Does:**
- Creates a multi-page table using `longtable`
- Shows complete 8-semester structure
- Includes course codes, titles, descriptions, and credits
- Automatically breaks across pages

**Key longtable Commands:**

```latex
\endfirsthead
```
- Defines header for first page only

```latex
\endhead
```
- Defines header for continuation pages

```latex
\endfoot
```
- Defines footer for continuation pages

```latex
\endlastfoot
```
- Defines footer for last page only

---

## Step 3: Fee Structure Table

Create `tables/fee_structure.tex`:

```latex
% ===================================================================
% FILE: fee_structure.tex
% DESCRIPTION: Detailed fee structure for all programs
% ===================================================================

\section{Fee Structure}

\subsection{Annual Fee Breakdown}

\begin{table}[h]
\centering
\begin{tabular}{lrrr}
\toprule
\textbf{Fee Component} & \textbf{BCA} & \textbf{BBA} & \textbf{BIM} \\
\midrule
Tuition Fee & NPR 120,000 & NPR 100,000 & NPR 110,000 \\
Admission Fee (One-time) & NPR 15,000 & NPR 15,000 & NPR 15,000 \\
Examination Fee & NPR 8,000 & NPR 8,000 & NPR 8,000 \\
Library Fee & NPR 3,000 & NPR 3,000 & NPR 3,000 \\
Computer Lab Fee & NPR 10,000 & NPR 5,000 & NPR 8,000 \\
Internet Fee & NPR 2,000 & NPR 2,000 & NPR 2,000 \\
Sports Fee & NPR 1,500 & NPR 1,500 & NPR 1,500 \\
Student Welfare Fund & NPR 1,000 & NPR 1,000 & NPR 1,000 \\
ID Card & NPR 500 & NPR 500 & NPR 500 \\
\midrule
\textbf{Total (First Year)} & \textbf{NPR 161,000} & \textbf{NPR 136,000} & \textbf{NPR 149,000} \\
\textbf{Total (Subsequent Years)} & \textbf{NPR 146,000} & \textbf{NPR 121,000} & \textbf{NPR 134,000} \\
\bottomrule
\end{tabular}
\caption{Annual Fee Structure (2024-2025)}
\end{table}

\subsection{Payment Schedule}

\begin{table}[h]
\centering
\begin{tabular}{lp{8cm}}
\toprule
\textbf{Installment} & \textbf{Details} \\
\midrule
First Installment & 60\% of annual fee - Due at admission \\
Second Installment & 40\% of annual fee - Due before second semester \\
\midrule
Late Payment Fee & NPR 100 per day after due date \\
\bottomrule
\end{tabular}
\caption{Fee Payment Schedule}
\end{table}

\subsection{Additional Costs}

\begin{table}[h]
\centering
\begin{tabular}{lp{5cm}r}
\toprule
\textbf{Item} & \textbf{Description} & \textbf{Estimated Cost} \\
\midrule
Books and Materials & Per semester & NPR 5,000 - 8,000 \\
Project Expenses & Final year project & NPR 10,000 - 15,000 \\
Internship Costs & Transportation, etc. & NPR 5,000 - 10,000 \\
Certification Exams & Optional (Oracle, Cisco, etc.) & NPR 15,000 - 30,000 \\
\bottomrule
\end{tabular}
\caption{Additional Estimated Costs}
\end{table}

\subsection{Scholarship Deductions}

\begin{table}[h]
\centering
\begin{tabular}{lcc}
\toprule
\textbf{Scholarship Type} & \textbf{Discount} & \textbf{Annual Savings (BCA)} \\
\midrule
Full Scholarship & 100\% tuition & NPR 120,000 \\
Half Scholarship & 50\% tuition & NPR 60,000 \\
Quarter Scholarship & 25\% tuition & NPR 30,000 \\
Women in Tech & 10\% tuition & NPR 12,000 \\
Rural Student & 15\% tuition & NPR 18,000 \\
Sibling Discount & 10\% tuition & NPR 12,000 \\
\bottomrule
\end{tabular}
\caption{Scholarship Benefits}
\end{table}

\subsection{Refund Policy}

\begin{table}[h]
\centering
\begin{tabular}{lp{8cm}}
\toprule
\textbf{Withdrawal Time} & \textbf{Refund Amount} \\
\midrule
Before classes start & 90\% of paid fees (admission fee non-refundable) \\
Within first 2 weeks & 70\% of paid fees \\
Within first month & 50\% of paid fees \\
After one month & No refund \\
\bottomrule
\end{tabular}
\caption{Fee Refund Policy}
\end{table}

\subsection{Four-Year Total Cost}

\begin{table}[h]
\centering
\begin{tabular}{lrrr}
\toprule
\textbf{Program} & \textbf{Tuition \& Fees} & \textbf{Additional Costs} & \textbf{Total (4 Years)} \\
\midrule
BCA & NPR 599,000 & NPR 50,000 & \textbf{NPR 649,000} \\
BBA & NPR 499,000 & NPR 40,000 & \textbf{NPR 539,000} \\
BIM & NPR 549,000 & NPR 45,000 & \textbf{NPR 594,000} \\
\bottomrule
\end{tabular}
\caption{Estimated Four-Year Total Cost}
\end{table}

\begin{tcolorbox}[colback=KTIGold!10, colframe=KTIGold, title=Note on Fees]
\begin{itemize}
\item All fees are subject to change as per university directives
\item Fees must be paid in Nepali Rupees (NPR)
\item Payment can be made via cash, cheque, or bank transfer
\item Fee receipts must be preserved for future reference
\item Scholarships cannot be combined (only one applicable)
\end{itemize}
\end{tcolorbox}
```

**What This Does:**
- Multiple tables showing different fee aspects
- Right-aligned numbers for easy reading
- Clear breakdown of costs
- Scholarship calculations

**Table Alignment:**

```latex
\begin{tabular}{lrrr}
```
- `l` - Left-aligned column
- `r` - Right-aligned column (good for numbers)
- `p{width}` - Paragraph column with specified width

---

## Step 4: Admission Criteria Table

Create `tables/admission_criteria.tex`:

```latex
% ===================================================================
% FILE: admission_criteria.tex
% DESCRIPTION: Detailed admission requirements and criteria
% ===================================================================

\section{Detailed Admission Criteria}

\subsection{Minimum Qualification Requirements}

\begin{table}[h]
\centering
\begin{tabular}{lp{8cm}c}
\toprule
\textbf{Program} & \textbf{Qualification Required} & \textbf{Min. GPA} \\
\midrule
BCA & 10+2 or equivalent in Science or Management with Math & 2.0 \\
BBA & 10+2 or equivalent in any stream & 2.0 \\
BIM & 10+2 or equivalent in any stream & 2.0 \\
\bottomrule
\end{tabular}
\caption{Minimum Qualification Requirements}
\end{table}

\subsection{Entrance Examination Details}

\begin{table}[h]
\centering
\begin{tabular}{lcc}
\toprule
\textbf{Subject} & \textbf{Questions} & \textbf{Marks} \\
\midrule
\multicolumn{3}{c}{\textbf{BCA Entrance Exam}} \\
\midrule
English & 25 & 25 \\
Mathematics & 50 & 50 \\
Logical Reasoning & 25 & 25 \\
\midrule
\textbf{Total} & \textbf{100} & \textbf{100} \\
\midrule
\multicolumn{3}{c}{\textbf{BIM Entrance Exam}} \\
\midrule
English & 30 & 30 \\
Mathematics & 40 & 40 \\
Logical Reasoning & 30 & 30 \\
\midrule
\textbf{Total} & \textbf{100} & \textbf{100} \\
\bottomrule
\end{tabular}
\caption{Entrance Examination Structure}
\end{table}

\subsection{Selection Criteria}

\begin{table}[h]
\centering
\begin{tabular}{lp{8cm}c}
\toprule
\textbf{Component} & \textbf{Description} & \textbf{Weightage} \\
\midrule
\multicolumn{3}{c}{\textbf{BCA and BIM (With Entrance Exam)}} \\
\midrule
10+2 GPA & Academic performance & 40\% \\
Entrance Exam & Written test score & 50\% \\
Interview & Personal interview & 10\% \\
\midrule
\textbf{Total} & & \textbf{100\%} \\
\midrule
\multicolumn{3}{c}{\textbf{BBA (No Entrance Exam)}} \\
\midrule
10+2 GPA & Academic performance & 70\% \\
Interview & Personal interview & 30\% \\
\midrule
\textbf{Total} & & \textbf{100\%} \\
\bottomrule
\end{tabular}
\caption{Selection Criteria Weightage}
\end{table}

\subsection{Merit Calculation Example}

\begin{table}[h]
\centering
\begin{tabular}{lcccc}
\toprule
\textbf{Student} & \textbf{10+2 GPA} & \textbf{Entrance} & \textbf{Interview} & \textbf{Total} \\
 & \textbf{(40\%)} & \textbf{(50\%)} & \textbf{(10\%)} & \textbf{(100\%)} \\
\midrule
Rajesh Kumar & 3.8 (30.4) & 85 (42.5) & 8 (8.0) & \textbf{80.9} \\
Sita Kumari & 3.5 (28.0) & 90 (45.0) & 7 (7.0) & \textbf{80.0} \\
Ramesh Prasad & 3.2 (25.6) & 78 (39.0) & 9 (9.0) & \textbf{73.6} \\
Anita Devi & 3.9 (31.2) & 72 (36.0) & 8 (8.0) & \textbf{75.2} \\
\bottomrule
\end{tabular}
\caption{Merit Calculation Example (BCA)}
\end{table}

\subsection{Seat Allocation}

\begin{table}[h]
\centering
\begin{tabular}{lccc}
\toprule
\textbf{Category} & \textbf{BCA} & \textbf{BBA} & \textbf{BIM} \\
\midrule
Open Merit & 38 seats & 38 seats & 38 seats \\
Women & 5 seats & 5 seats & 5 seats \\
Disadvantaged Groups & 3 seats & 3 seats & 3 seats \\
Foreign Students & 2 seats & 2 seats & 2 seats \\
\midrule
\textbf{Total} & \textbf{48 seats} & \textbf{48 seats} & \textbf{48 seats} \\
\bottomrule
\end{tabular}
\caption{Seat Allocation by Category}
\end{table}

\subsection{Document Verification Checklist}

\begin{table}[h]
\centering
\begin{tabular}{lp{8cm}c}
\toprule
\textbf{Document} & \textbf{Requirement} & \textbf{Copies} \\
\midrule
10+2 Transcript & Original + certified copy & 2 \\
Character Certificate & From previous institution & 1 \\
Citizenship Certificate & Original + copy & 2 \\
Photographs & Passport size, recent & 4 \\
Migration Certificate & If from different board & 1 \\
Entrance Admit Card & For BCA/BIM students & 1 \\
Scholarship Documents & If applying for scholarship & 2 \\
\bottomrule
\end{tabular}
\caption{Document Verification Requirements}
\end{table}

\subsection{Important Admission Notes}

\begin{tcolorbox}[colback=KTIBlue!10, colframe=KTIBlue, title=Admission Guidelines]
\begin{enumerate}
\item \textbf{Age Limit:} No age limit for admission
\item \textbf{Gap Years:} Students with study gaps are eligible
\item \textbf{Transfer Students:} Can apply with proper documentation
\item \textbf{Foreign Students:} Must have equivalence certificate from TU
\item \textbf{Waiting List:} Maintained for 2 weeks after admission deadline
\item \textbf{Document Verification:} All documents verified before final admission
\item \textbf{False Information:} Admission cancelled if false information provided
\end{enumerate}
\end{tcolorbox}
```

---

## Step 5: Include Tables in Chapters

Now update your chapter files to include these tables.

In `chapters/ch2_programs.tex`, add at the end:

```latex
\input{tables/program_structure}
```

In `chapters/ch3_admissions.tex`, add after the "Application Process" section:

```latex
\input{tables/admission_criteria}
\input{tables/fee_structure}
```

---

## ✅ Verification Checklist

After creating all table files, verify:

- [ ] All three table files created
- [ ] Tables compile without errors
- [ ] Numbers are right-aligned
- [ ] Column widths appropriate
- [ ] Long tables break across pages correctly
- [ ] Captions are descriptive
- [ ] Tables referenced in chapters
- [ ] All data is fictional and consistent

---

## 🎯 What You've Accomplished

You now have:
- ✅ Complete program structure table (8 semesters)
- ✅ Detailed fee structure with multiple breakdowns
- ✅ Comprehensive admission criteria tables
- ✅ Professional table formatting
- ✅ All tables integrated into chapters

---

## 🚀 Next Steps

**Part 7: Bibliography** - Create references.bib file and add citations throughout the document.

---

## 💡 Pro Tips

1. **Test tables separately** - Compile each table file individually first
2. **Check alignment** - Numbers should be right-aligned
3. **Use longtable for long tables** - Automatically handles page breaks
4. **Keep data consistent** - Cross-check numbers across tables
5. **Add notes** - Use tcolorbox for important information

---

## 📞 Need Help?

**Contact:**
- **Name:** Binay Koirala
- **Position:** Lecturer, Itahari International College
- **Location:** Dulari, Morang, Nepal
- **Email:** binaya.koirala@iic.edu.np | koiralavinay@gmail.com

---

**Estimated Time to Complete:** 1-2 hours  
**Next Part:** Part 7 - Bibliography (45-60 minutes)


---

## 🔗 Navigation

**Previous:** [← Part 5: Content Files](part5_content_files.md)  
**Next:** [Part 7: Bibliography →](part7_bibliography.md)

**Main Pages:**
- 🏠 [Home](../README.md)
- 📚 [All Chapters](../chapters/README.md)
- 🎯 [Capstone Overview](README.md)
- 📊 [Progress Tracker](PROGRESS_TRACKER.md)
