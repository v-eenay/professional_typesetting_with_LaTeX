# Part 4: Main Document Structure

**Navigation:** [🏠 Home](../README.md) | [📚 Chapters](../chapters/README.md) | [🎯 Capstone](README.md) | [📊 Progress](PROGRESS_TRACKER.md)

**Capstone Parts:** [Part 1](part1_setup_and_planning.md) | [Part 2](part2_document_class.md) | [Part 3](part3_style_package.md) | [Part 4](part4_main_document.md) ← You are here | [Part 5](part5_content_files.md) | [Part 6](part6_tables_and_data.md) | [Part 7](part7_bibliography.md) | [Part 8](part8_final_touches.md)

---

**Time Estimate:** 30-45 minutes  
**Difficulty:** ⭐⭐⭐ Intermediate  
**Prerequisites:** Parts 1-3 completed

## 🎯 What You'll Build

In this part, you'll create the main document file (`main.tex`) that ties everything together. This is the file you'll compile to generate your final PDF.

## 📋 What You'll Learn

- How to structure a main LaTeX document
- How to include external files
- How to organize settings and content
- How to set up document metadata
- How to create a complete document flow

## 📁 Files You'll Create

```
kti_prospectus/
├── main.tex                    ← You'll create this
├── settings/
│   ├── preamble.tex           ← You'll create this
│   ├── commands.tex           ← You'll create this
│   └── colors.tex             ← You'll create this
```

---

## Step 1: Create the Settings Folder

First, create the settings folder structure:

```
kti_prospectus/
└── settings/
```

**What This Does:** Creates a dedicated folder for all configuration files.

**Why This Matters:** Keeps your main document clean and organized. All settings in one place make maintenance easier.

---

## Step 2: Create colors.tex

Create `settings/colors.tex`:

```latex
% ===================================================================
% FILE: colors.tex
% DESCRIPTION: Color definitions for KTI prospectus
% ===================================================================

% Primary Colors
\definecolor{KTIBlue}{RGB}{0, 51, 102}
\definecolor{KTIGold}{RGB}{204, 153, 51}

% Secondary Colors
\definecolor{LightGray}{RGB}{240, 240, 240}
\definecolor{DarkGray}{RGB}{100, 100, 100}
\definecolor{AccentRed}{RGB}{178, 34, 34}
```

**Line-by-Line Breakdown:**

```latex
\definecolor{KTIBlue}{RGB}{0, 51, 102}
```
- `\definecolor` - Command to create a new color
- `{KTIBlue}` - Name of the color (you'll use this name later)
- `{RGB}` - Color model (Red, Green, Blue)
- `{0, 51, 102}` - Color values (deep navy blue)

**What This Does:** Defines all colors used in the document in one place.

**Why This Matters:** If you want to change colors later, you only need to edit this one file.

---

## Step 3: Create commands.tex

Create `settings/commands.tex`:

```latex
% ===================================================================
% FILE: commands.tex
% DESCRIPTION: Custom commands for KTI prospectus
% ===================================================================

% Quick text formatting
\newcommand{\kti}{\textcolor{KTIBlue}{\textbf{Koshi Technical Institute}}}
\newcommand{\pu}{\textit{Purbanchal University}}

% Highlight box
\newcommand{\highlightbox}[1]{%
  \begin{tcolorbox}[
    colback=KTIGold!10,
    colframe=KTIGold,
    boxrule=1pt,
    arc=3mm
  ]
  #1
  \end{tcolorbox}
}

% Program name formatting
\newcommand{\program}[1]{\textcolor{KTIBlue}{\textbf{#1}}}

% Quick contact info
\newcommand{\ktiemail}{info@kti.edu.np}
\newcommand{\ktiphone}{+977-21-123456}
\newcommand{\ktiaddress}{Biratnagar-5, Morang District, Koshi Province}
```

**Line-by-Line Breakdown:**

```latex
\newcommand{\kti}{\textcolor{KTIBlue}{\textbf{Koshi Technical Institute}}}
```
- `\newcommand` - Creates a new command
- `{\kti}` - Command name (use as `\kti` in document)
- `{\textcolor{KTIBlue}{\textbf{...}}}` - What the command does (blue, bold text)

**What This Does:** Creates shortcuts for commonly used text and formatting.

**Why This Matters:** Type `\kti` instead of `\textcolor{KTIBlue}{\textbf{Koshi Technical Institute}}` every time. Saves time and ensures consistency.

```latex
\newcommand{\highlightbox}[1]{%
```
- `[1]` - This command takes 1 argument
- `#1` - Where the argument goes in the definition
- `%` - Prevents unwanted spaces

**Usage Example:**
```latex
\highlightbox{Important information here}
```

---

## Step 4: Create preamble.tex

Create `settings/preamble.tex`:

```latex
% ===================================================================
% FILE: preamble.tex
% DESCRIPTION: Package loading and basic setup
% ===================================================================

% --- ENCODING AND FONTS ---
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage{lmodern}

% --- PAGE LAYOUT ---
\usepackage[
  a4paper,
  margin=2.5cm,
  top=3cm,
  bottom=3cm
]{geometry}

% --- GRAPHICS ---
\usepackage{graphicx}
\graphicspath{{images/}}
\usepackage{tikz}
\usetikzlibrary{positioning, shapes, arrows}

% --- TABLES ---
\usepackage{booktabs}
\usepackage{array}
\usepackage{longtable}
\usepackage{tabularx}
\usepackage{colortbl}

% --- COLORS ---
\usepackage{xcolor}
\usepackage{tcolorbox}
\tcbuselibrary{skins, breakable}

% --- LISTS ---
\usepackage{enumitem}

% --- HEADERS AND FOOTERS ---
\usepackage{fancyhdr}
\pagestyle{fancy}

% --- HYPERLINKS ---
\usepackage{hyperref}
\hypersetup{
  colorlinks=true,
  linkcolor=KTIBlue,
  urlcolor=KTIBlue,
  citecolor=KTIBlue,
  pdfborder={0 0 0}
}

% --- BIBLIOGRAPHY ---
\usepackage[
  backend=biber,
  style=apa,
  sorting=nyt
]{biblatex}
\addbibresource{references.bib}

% --- SPACING ---
\usepackage{setspace}
\setstretch{1.15}

% --- SECTION FORMATTING ---
\usepackage{titlesec}
```

**Key Package Explanations:**

**geometry:**
```latex
\usepackage[a4paper, margin=2.5cm, top=3cm, bottom=3cm]{geometry}
```
- Sets page size and margins
- `a4paper` - Standard A4 size
- `margin=2.5cm` - All margins 2.5cm
- `top=3cm, bottom=3cm` - Override top/bottom

**graphicx:**
```latex
\graphicspath{{images/}}
```
- Tells LaTeX where to find images
- Now you can use `\includegraphics{logo.png}` instead of `\includegraphics{images/logo.png}`

**hyperref:**
```latex
\hypersetup{colorlinks=true, linkcolor=KTIBlue, ...}
```
- Makes clickable links in PDF
- `colorlinks=true` - Color the text instead of boxes
- `linkcolor=KTIBlue` - Internal links are blue
- `pdfborder={0 0 0}` - No border around links

**biblatex:**
```latex
\usepackage[backend=biber, style=apa, sorting=nyt]{biblatex}
\addbibresource{references.bib}
```
- `backend=biber` - Modern bibliography processor
- `style=apa` - APA citation style
- `sorting=nyt` - Sort by name, year, title
- `\addbibresource` - Points to your .bib file

---

## Step 5: Create main.tex

Now create the main document `main.tex`:

```latex
% ===================================================================
% KOSHI TECHNICAL INSTITUTE - PROSPECTUS
% Main Document File
% ===================================================================

\documentclass{kticlass}

% --- LOAD CUSTOM STYLE ---
\usepackage{ktistyle}

% --- LOAD SETTINGS ---
\input{settings/preamble}
\input{settings/colors}
\input{settings/commands}

% --- DOCUMENT METADATA ---
\title{Academic Prospectus 2024-2025}
\author{Koshi Technical Institute}
\date{Biratnagar, Nepal}

% --- BEGIN DOCUMENT ---
\begin{document}

% --- FRONT MATTER ---
\frontmatter
\input{frontmatter/coverpage}
\tableofcontents
\listoffigures
\listoftables
\input{frontmatter/message}
\input{frontmatter/abstract}
\input{frontmatter/acknowledgments}

% --- MAIN CONTENT ---
\mainmatter
\input{chapters/ch1_overview}
\input{chapters/ch2_programs}
\input{chapters/ch3_admissions}
\input{chapters/ch4_facilities}
\input{chapters/ch5_student_life}

% --- APPENDICES ---
\appendix
\input{appendices/appendixA_faculty}
\input{appendices/appendixB_calendar}

% --- BIBLIOGRAPHY ---
\backmatter
\printbibliography[title={References}]

\end{document}
```

**Line-by-Line Breakdown:**

```latex
\documentclass{kticlass}
```
- Loads your custom document class from Part 2
- This sets up the basic document structure

```latex
\usepackage{ktistyle}
```
- Loads your custom style package from Part 3
- This applies all your custom formatting

```latex
\input{settings/preamble}
```
- `\input{file}` - Includes content from another file
- Loads all package declarations
- Like copy-pasting the file contents here

**What This Does:** Includes the file as if you typed it here.

**Why This Matters:** Keeps main.tex clean and readable. Settings are in separate files.

```latex
\frontmatter
```
- Special command for book-style documents
- Roman numerals for page numbers (i, ii, iii)
- Chapters not numbered

```latex
\mainmatter
```
- Switches to main content mode
- Arabic numerals for pages (1, 2, 3)
- Chapters are numbered

```latex
\appendix
```
- Switches to appendix mode
- Chapters labeled A, B, C instead of 1, 2, 3

```latex
\backmatter
```
- For bibliography and index
- Chapters not numbered

```latex
\printbibliography[title={References}]
```
- Generates the bibliography
- `title={References}` - Custom heading

---

## Step 6: Test Compilation

Create a minimal test to ensure everything works:

1. Make sure you have these files:
   - `kticlass.cls` (from Part 2)
   - `ktistyle.sty` (from Part 3)
   - `main.tex` (just created)
   - `settings/preamble.tex`
   - `settings/colors.tex`
   - `settings/commands.tex`

2. Create a temporary test file `frontmatter/coverpage.tex`:

```latex
\begin{titlepage}
\centering
\vspace*{2cm}
{\Huge\bfseries Koshi Technical Institute}\\[1cm]
{\Large Academic Prospectus}\\[0.5cm]
{\large 2024-2025}
\vfill
\end{titlepage}
```

3. Create temporary empty files for now:
   - `frontmatter/message.tex` - Add: `% Message coming in Part 5`
   - `frontmatter/abstract.tex` - Add: `% Abstract coming in Part 5`
   - `frontmatter/acknowledgments.tex` - Add: `% Acknowledgments coming in Part 5`
   - `chapters/ch1_overview.tex` - Add: `\chapter{Overview} Content coming in Part 5`
   - `chapters/ch2_programs.tex` - Add: `\chapter{Programs} Content coming in Part 5`
   - `chapters/ch3_admissions.tex` - Add: `\chapter{Admissions} Content coming in Part 5`
   - `chapters/ch4_facilities.tex` - Add: `\chapter{Facilities} Content coming in Part 5`
   - `chapters/ch5_student_life.tex` - Add: `\chapter{Student Life} Content coming in Part 5`
   - `appendices/appendixA_faculty.tex` - Add: `\chapter{Faculty} Content coming in Part 5`
   - `appendices/appendixB_calendar.tex` - Add: `\chapter{Calendar} Content coming in Part 5`
   - `references.bib` - Add: `% Bibliography coming in Part 7`

4. Compile:
```bash
pdflatex main.tex
```

**Expected Output:**
- PDF with title page
- Table of contents
- Empty chapters
- No errors

**Common Issues:**

**Error: "File kticlass.cls not found"**
- Solution: Make sure `kticlass.cls` is in the same folder as `main.tex`

**Error: "File ktistyle.sty not found"**
- Solution: Make sure `ktistyle.sty` is in the same folder as `main.tex`

**Error: "File settings/preamble.tex not found"**
- Solution: Create the `settings/` folder and the file

---

## 📊 Document Flow Diagram

```
main.tex
├── Load kticlass.cls (document structure)
├── Load ktistyle.sty (formatting)
├── Load settings/
│   ├── preamble.tex (packages)
│   ├── colors.tex (color definitions)
│   └── commands.tex (custom commands)
├── Front Matter
│   ├── Cover page
│   ├── Table of contents
│   ├── Lists (figures, tables)
│   ├── Message
│   ├── Abstract
│   └── Acknowledgments
├── Main Content
│   ├── Chapter 1: Overview
│   ├── Chapter 2: Programs
│   ├── Chapter 3: Admissions
│   ├── Chapter 4: Facilities
│   └── Chapter 5: Student Life
├── Appendices
│   ├── Appendix A: Faculty
│   └── Appendix B: Calendar
└── Bibliography
```

---

## ✅ Verification Checklist

Before moving to Part 5, verify:

- [ ] `settings/` folder created
- [ ] `settings/preamble.tex` created with all packages
- [ ] `settings/colors.tex` created with color definitions
- [ ] `settings/commands.tex` created with custom commands
- [ ] `main.tex` created with complete structure
- [ ] All placeholder files created (frontmatter, chapters, appendices)
- [ ] Document compiles without errors
- [ ] PDF shows title page and table of contents
- [ ] Page numbers appear correctly

---

## 🎯 What You've Accomplished

You now have:
- ✅ Complete main document structure
- ✅ Organized settings files
- ✅ Proper document flow (frontmatter → mainmatter → appendix → backmatter)
- ✅ All file includes set up
- ✅ Ready for content creation

---

## 🚀 Next Steps

**Part 5: Content Files** - Create all the actual content for your prospectus with complete fake data.

---

## 💡 Pro Tips

1. **Always compile after major changes** - Catch errors early
2. **Use \input for content** - Keeps files manageable
3. **Organize by type** - Settings, frontmatter, chapters, appendices
4. **Comment your code** - Future you will thank you
5. **Test incrementally** - Don't create all files at once

---

## 📞 Need Help?

**Contact:**
- **Name:** Binay Koirala
- **Position:** Lecturer, Itahari International College
- **Location:** Dulari, Morang, Nepal
- **Email:** binaya.koirala@iic.edu.np | koiralavinay@gmail.com

---

**Estimated Time to Complete:** 30-45 minutes  
**Next Part:** Part 5 - Content Files (2-3 hours)


---

## 🔗 Navigation

**Previous:** [← Part 3: Style Package](part3_style_package.md)  
**Next:** [Part 5: Content Files →](part5_content_files.md)

**Main Pages:**
- 🏠 [Home](../README.md)
- 📚 [All Chapters](../chapters/README.md)
- 🎯 [Capstone Overview](README.md)
- 📊 [Progress Tracker](PROGRESS_TRACKER.md)
