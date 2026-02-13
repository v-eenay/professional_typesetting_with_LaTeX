# Capstone Part 1: Setup and Planning

## 🎯 Overview

In this first part, you'll set up your project structure and plan your document. This is the foundation for everything that follows.

**Time Required:** 30-45 minutes  
**Difficulty:** Beginner

## 📋 What You'll Learn

- How to organize a multi-file LaTeX project
- Creating a logical folder structure
- Planning document content
- Setting up version control (optional)

## 🗂️ Step 1: Create Project Folder

### On Your Computer

**Windows:**
1. Open File Explorer
2. Navigate to your Documents folder
3. Right-click → New → Folder
4. Name it: `kti_prospectus`

**Mac/Linux:**
```bash
cd ~/Documents
mkdir kti_prospectus
cd kti_prospectus
```

**Overleaf:**
1. Click "New Project"
2. Select "Blank Project"
3. Name it: "KTI Prospectus"

### Why This Matters
A well-organized project folder makes it easier to:
- Find files quickly
- Collaborate with others
- Maintain your project over time
- Reuse components in future projects

## 📁 Step 2: Create Folder Structure

Create these folders inside `kti_prospectus/`:

```
kti_prospectus/
├── settings/
├── frontmatter/
├── chapters/
├── appendices/
├── tables/
└── images/
    ├── logos/
    ├── campus/
    └── activities/
```

### How to Create Folders

**Windows:**
1. Open your `kti_prospectus` folder
2. Right-click → New → Folder
3. Create each folder listed above

**Mac/Linux:**
```bash
mkdir -p settings frontmatter chapters appendices tables
mkdir -p images/logos images/campus images/activities
```

**Overleaf:**
1. Click "New Folder" button
2. Create each folder one by one
3. For nested folders (like images/logos), create parent first

### Understanding the Structure

Let me explain what each folder will contain:

**settings/** - Configuration files
- `preamble.tex` - Package imports
- `commands.tex` - Custom commands
- `colors.tex` - Color definitions

**frontmatter/** - Beginning sections
- `coverpage.tex` - Custom cover page
- `message.tex` - Principal's message
- `abstract.tex` - Executive summary
- `acknowledgments.tex` - Thank you section

**chapters/** - Main content
- `ch1_overview.tex` - College overview
- `ch2_programs.tex` - Academic programs
- `ch3_admissions.tex` - Admission information
- `ch4_facilities.tex` - Campus facilities
- `ch5_student_life.tex` - Student activities

**appendices/** - Additional information
- `appendixA_faculty.tex` - Faculty profiles
- `appendixB_calendar.tex` - Academic calendar

**tables/** - Complex tables (separate files)
- `program_structure.tex` - Program details
- `fee_structure.tex` - Fee information
- `admission_criteria.tex` - Entry requirements

**images/** - All graphics
- `logos/` - College and university logos
- `campus/` - Campus photographs
- `activities/` - Event photos

## 📝 Step 3: Create Placeholder Images

Since we're using fake data, you'll need placeholder images.

### Option 1: Use Placeholder Services (Recommended)

Download placeholder images from:
- https://placeholder.com/
- https://via.placeholder.com/

**For logos (300x300 pixels):**
1. Go to https://via.placeholder.com/300x300/003366/FFFFFF?text=KTI+Logo
2. Save as `kti_logo.png` in `images/logos/`
3. Go to https://via.placeholder.com/300x300/CC9933/FFFFFF?text=PU+Logo
4. Save as `pu_logo.png` in `images/logos/`

**For campus photos (800x600 pixels):**
1. Go to https://via.placeholder.com/800x600/CCCCCC/666666?text=Campus+Building
2. Save as `building.jpg` in `images/campus/`
3. Go to https://via.placeholder.com/800x600/CCCCCC/666666?text=Library
4. Save as `library.jpg` in `images/campus/`

**For activities (800x600 pixels):**
1. Go to https://via.placeholder.com/800x600/CCCCCC/666666?text=College+Events
2. Save as `events.jpg` in `images/activities/`

### Option 2: Create Simple Images

If you have image editing software:
1. Create blank images with text
2. Use college colors (Blue: #003366, Gold: #CC9933)
3. Save in appropriate folders

### Option 3: Skip Images (For Now)

You can comment out image commands and add them later:
```latex
% \includegraphics{kti_logo.png}  % Add image later
```

## 📊 Step 4: Plan Your Content

Before writing code, plan what content you'll include.

### College Information (Fictional)

**Basic Details:**
- Name: Koshi Technical Institute (KTI)
- Location: Biratnagar-5, Morang District, Koshi Province
- Established: 2018 BS (2075 BS)
- Affiliation: Purbanchal University
- Type: Private Technical College

**Contact Information:**
- Phone: +977 021-535678
- Email: info@kti.edu.np
- Website: www.kti.edu.np
- Address: Biratnagar-5, Near Mahendra Highway, Morang

**Programs Offered:**
1. Bachelor of Computer Application (BCA) - 4 years
2. Bachelor of Business Administration (BBA) - 4 years
3. Bachelor of Information Management (BIM) - 4 years

**Key Personnel (Fictional):**
- Principal: Dr. Ramesh Kumar Sharma
- Vice Principal: Prof. Sita Kumari Thapa
- BCA Coordinator: Mr. Prakash Adhikari
- BBA Coordinator: Ms. Anita Rai
- BIM Coordinator: Mr. Suresh Limbu

### Content Outline

Create a simple outline of what each section will contain:

**Chapter 1: Overview**
- Introduction to KTI
- History and establishment
- Mission and vision
- Core values
- Affiliations and recognitions

**Chapter 2: Academic Programs**
- Program overview
- BCA program details
- BBA program details
- BIM program details
- Course structure
- Learning outcomes

**Chapter 3: Admissions**
- Admission requirements
- Application process
- Important dates
- Entrance examination
- Scholarship opportunities
- Fee structure

**Chapter 4: Facilities**
- Campus infrastructure
- Computer labs
- Library
- Sports facilities
- Cafeteria
- Transportation

**Chapter 5: Student Life**
- Student clubs
- Cultural activities
- Sports events
- Annual programs
- Student support services

## 📋 Step 5: Create a Checklist

Make a checklist to track your progress:

```
Project Setup:
[ ] Folder structure created
[ ] Placeholder images added
[ ] Content outline written

Files to Create:
[ ] main.tex
[ ] kticlass.cls
[ ] ktistyle.sty
[ ] settings/preamble.tex
[ ] settings/commands.tex
[ ] settings/colors.tex
[ ] frontmatter/coverpage.tex
[ ] frontmatter/message.tex
[ ] frontmatter/abstract.tex
[ ] chapters/ch1_overview.tex
[ ] chapters/ch2_programs.tex
[ ] chapters/ch3_admissions.tex
[ ] chapters/ch4_facilities.tex
[ ] chapters/ch5_student_life.tex
[ ] tables/program_structure.tex
[ ] tables/fee_structure.tex
[ ] references.bib

Testing:
[ ] Each file compiles individually
[ ] All files compile together
[ ] Cross-references work
[ ] Bibliography generates
[ ] Images display correctly
[ ] No errors or warnings
```

## 🔧 Step 6: Optional - Version Control

If you're comfortable with Git, set up version control:

```bash
cd kti_prospectus
git init
git add .
git commit -m "Initial project structure"
```

### Why Use Git?
- Track changes over time
- Revert to previous versions if needed
- Collaborate with others
- Backup your work

### .gitignore File

Create a `.gitignore` file to exclude temporary LaTeX files:

```
# LaTeX temporary files
*.aux
*.log
*.out
*.toc
*.lof
*.lot
*.fls
*.fdb_latexmk
*.synctex.gz
*.bbl
*.blg
*.bcf
*.run.xml

# OS files
.DS_Store
Thumbs.db
```

## ✅ Verification Checklist

Before moving to Part 2, verify:

- [ ] Project folder created
- [ ] All subfolders created
- [ ] Placeholder images added (or plan to add later)
- [ ] Content outline written
- [ ] Checklist created
- [ ] (Optional) Git initialized

## 🎯 What's Next?

In **Part 2**, you'll create:
- The custom document class (`.cls` file)
- Understanding class file structure
- Implementing custom commands
- Setting up page layout

## 💡 Tips

1. **Stay Organized** - Keep files in their designated folders
2. **Use Descriptive Names** - Clear file names help later
3. **Document as You Go** - Add comments to remember why you did something
4. **Test Early** - Don't wait until the end to compile
5. **Save Frequently** - Save your work every few minutes

## 🆘 Troubleshooting

**Problem:** Can't create folders on Overleaf  
**Solution:** Use the "New Folder" button in the file tree

**Problem:** Don't know where to save files  
**Solution:** Refer to the folder structure diagram above

**Problem:** Placeholder images not working  
**Solution:** You can proceed without images and add them later

## 📚 Review

You've learned:
- ✅ How to organize a LaTeX project
- ✅ Creating a logical folder structure
- ✅ Planning document content
- ✅ Setting up for success

**Time to move on?** Proceed to [Part 2: Document Class](part2_document_class.md)

---

**Need help?** Contact: Vinay Koirala (binaya.koirala@iic.edu.np)
