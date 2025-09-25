# 🎓 CCRM User Manual

> **Comprehensive operational guide for the CCRM Student Management System**

---

## 🚀 Getting Started

### ⚡ 1. Build & Launch

Run these commands from your terminal in the project's root folder:

```bash
# Build the application
javac -d out -sourcepath src src/edu/ccrm/Main.java

# Execute with validation enabled
java -ea -cp out edu.ccrm.Main
```

> **💡 Important:** The `-ea` parameter activates assertion-based input validation!

### 📋 2. Application Menu

When the system launches, this interface will appear:

```
┌─────────────────────────────────────┐
│         CCRM Control Panel          │
├─────────────────────────────────────┤
│  1. Display All Students            │
│  2. Display All Courses             │
│  3. Register Student for Course     │
│  4. Record Student Grade            │
│  5. Generate Student Transcript     │
│  6. Load Data from CSV Files        │
│  7. Generate System Backup          │
│  9. Exit Application                │
└─────────────────────────────────────┘
```

---

## 📖 Operational Workflows

### 🏁 Initial System Setup

> **Essential steps for first-time users**

| Phase | Operation | Input | Objective |
|-------|-----------|-------|-----------|
| 1️⃣ | **Data Import** | Select `6` | Import student and course information from CSV sources |
| 2️⃣ | **Student Verification** | Select `1` | Confirm student records loaded properly |
| 3️⃣ | **Course Verification** | Select `2` | Validate course catalog availability |

### 👨‍🎓 Student Management Operations

> **Primary workflow for handling student registrations and academic records**

#### 📝 Course Registration
1. **Begin Registration** → Select `3`
2. **Enter Student ID** → `23BCY10044`
3. **Enter Course Code** → `CSE1001`
4. **Completion** → Registration confirmed!

#### 📊 Grade Recording
1. **Begin Grading** → Select `4`
2. **Student ID** → `23BCY10044`
3. **Course Code** → `CSE1001`
4. **Grade Entry** → `A` (options: `S`/`A`/`B`/`C`/`F`)

#### 🎯 Transcript Generation
1. **Generate Report** → Select `5`
2. **Student ID** → `23BCY10044`
3. **Analysis** → Review academic performance and computed GPA

---

## 📊 Reference Data Tables

### 👥 Student Database Sample
| Student ID | Full Name | Academic Program |
|------------|-----------|-----------------|
| `23BCY10044` | Amrit Raj Singh | B.Tech Computer Science |
| `23BCY10023` | Rahul Gupta | B.Tech Computer Science |
| `23BCY10056` | Anjali Sharma | B.Tech Information Technology |

### 📚 Course Catalog Sample
| Course Code | Subject Title | Credit Hours |
|-------------|---------------|--------------|
| `CSE1001` | Programming Fundamentals | 4 |
| `MA2001` | Advanced Calculus | 3 |
| `PH1001` | Applied Physics | 4 |
| `ENG1001` | Technical Communication | 2 |

### 🎖️ Academic Grading Scale
| Grade | Point Value | Academic Standing |
|-------|-------------|------------------|
| **S** | 10.0 | Exceptional Performance |
| **A** | 9.0 | Superior Achievement |
| **B** | 8.0 | Above Average |
| **C** | 7.0 | Satisfactory |
| **F** | 0.0 | Unsatisfactory |

---

## 💾 Data Backup Operations

### 📁 Backup Creation

1. **Manual Backup** → Select `7`
2. **Automated Naming** → System generates time-stamped directory
3. **Storage Location** → `backups/backup_YYYY-MM-DD_HH-MM-SS/`

### 📂 Directory Structure
```
application-root/
├── backups/
│   ├── backup_2024-03-15_14-30-45/
│   │   ├── students.csv
│   │   └── courses.csv
│   └── backup_2024-03-15_16-22-10/
│       ├── students.csv
│       └── courses.csv
```

---

## 🔄 End-to-End Example Session

### Use Case: Student Enrollment & Academic Assessment

```bash
# 1. Launch the system
java -ea -cp out edu.ccrm.Main

# 2. System Operations
[6] Load Data from CSV Files
    → "Data import completed successfully!"

[1] Display All Students  
    → Confirm "23BCY10044 - Amrit Raj Singh" is listed

[2] Display All Courses
    → Confirm "CSE1001 - Programming Fundamentals" is available

[3] Register Student for Course
    → Student ID: 23BCY10044
    → Course Code: CSE1001
    → "Registration completed successfully!"

[4] Record Student Grade
    → Student ID: 23BCY10044
    → Course Code: CSE1001
    → Grade: A
    → "Grade recorded successfully!"

[5] Generate Student Transcript
    → Student ID: 23BCY10044
    → Display academic record with computed GPA

[7] Generate System Backup
    → "Backup saved to: backups/backup_2024-03-15_14-30-45/"

[9] Exit Application
    → "Thank you for using CCRM system!"
```

---

## 🔧 Problem Resolution

### Frequent Issues & Remedies

| Problem | Resolution |
|---------|------------|
| **"Student record not found"** | Confirm student ID exists via option `1` |
| **"Course record not found"** | Verify course code via option `2` |
| **"Invalid grade entry"** | Use only valid grades: `S`, `A`, `B`, `C`, or `F` |
| **"Duplicate enrollment"** | Students cannot register for identical courses |
| **Build failures** | Verify JDK 17+ installation |

### 💡 Expert Tips

- ✅ **Initialize with data import** using option `6` first
- ✅ **Maintain exact formatting** for student IDs and course codes
- ✅ **Schedule regular backups** before significant modifications
- ✅ **Validate transcripts** to ensure accurate GPA computations
- ✅ **Activate assertions** using `-ea` for enhanced validation

---

## 📱 Interface Navigation Guide

### Input Methods
- **Numeric + Enter** → Execute menu selection
- **9 + Enter** → Immediate exit
- **Ctrl + C** → Emergency termination

### Recommended Practices
1. 🔄 **Validate imports** after data loading
2. 📋 **Maintain reference lists** for easy lookup
3. 💾 **Create backups** before major operations
4. 📊 **Verify transcripts** following grade updates
5. 🚪 **Close properly** using option `9`

---

<div align="center">

**🎓 Efficient Academic Management with CCRM!**  
*Designed for streamlined student administration*

</div>
