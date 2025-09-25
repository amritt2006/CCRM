# CCRM Usage Guide

## Quick Start

### 1. Compile & Run
```bash
javac -d out -sourcepath src src/edu/ccrm/Main.java
java -ea -cp out edu.ccrm.Main
```

### 2. Menu Options
```
1. List All Students
2. List All Courses  
3. Enroll Student in Course
4. Assign Grade to Student
5. Show Student Transcript
6. Import Data from Files
7. Create Backup
9. Exit
```

## Common Workflow

### First Time Setup
1. Start program → Enter `6` (Import Data)
2. Check data → Enter `1` (List Students) & `2` (List Courses)

### Enroll & Grade Students
1. Enter `3` → Provide Student ID (e.g., `23BCY10044`) & Course Code (e.g., `CSE1001`)
2. Enter `4` → Provide Student ID & Course Code & Grade (`S`/`A`/`B`/`C`/`F`)
3. Enter `5` → Provide Student ID to see transcript with GPA

### Sample Data
- **Students:** `23BCY10044` (Shivam Singh), `23BCY10023` (Kapil Sharma)
- **Courses:** `CSE1001` (Intro to Programming), `MA2001` (Calculus)
- **Grades:** S=10.0, A=9.0, B=8.0, C=7.0, F=0.0

### Backup
- Enter `7` → Creates timestamped backup in `backups/` folder
