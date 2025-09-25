# 🎓 CCRM - College Course & Records Management

> **An advanced console-based application developed to handle student and course data management, showcasing comprehensive Java SE functionalities and contemporary programming methodologies.**

This system demonstrates extensive Java capabilities, ranging from fundamental Object-Oriented Programming concepts to advanced file handling operations, all integrated within a user-friendly console interface.

---

## 🚀 System Overview & Execution Guide

This management system enables users to:
- 📊 Load data from CSV sources
- 👨‍🎓 Register students for academic courses
- 📝 Record and track academic grades
- 🎯 Generate detailed academic transcripts with GPA calculations
- 💾 Generate automatic timestamped system backups

### 📋 System Requirements
- **Java Development Kit (JDK) 17 or higher** ☕

### 🔧 Running the Application

#### Compilation Process:
Navigate to the project root directory and run:
```bash
javac -d out -sourcepath src src/edu/ccrm/Main.java
```
*This generates an `out` directory containing compiled bytecode.*

#### Application Launch:
Once compilation completes successfully:
```bash
java -ea -cp out edu.ccrm.Main
```

<div align="center">

![Program Running](screenshots/Program_running.png)

![Program Running Example](screenshots/program_running_1.png)

</div>

---

## 📈 Java Technology Evolution

### Significant Milestones in Java Development

| Timeline | Release | Key Innovations |
|----------|---------|-----------------|
| **1995** | Java 1.0 | 🎉 First release - Platform Independence |
| **2004** | Java 5 | 🔧 Generic Types, Enumerations, Metadata |
| **2014** | Java 8 | ⚡ Functional Programming, Stream Processing |
| **2018-Now** | Current Java | 🚀 Rapid release schedule, Long-term support |

*This project heavily utilizes Stream API and Lambda functions introduced in Java 8!*

---

## 🏗️ Java Platform Architecture

### The Complete Java Development Ecosystem

<table>
<tr>
<th>Edition</th>
<th>Purpose</th>
<th>Applications</th>
<th>Implementation Status</th>
</tr>
<tr>
<td><strong>Java SE</strong><br/>(Standard Edition)</td>
<td>🖥️ Desktop & Backend</td>
<td>Core applications, command-line tools</td>
<td><strong>✅ Primary platform used</strong></td>
</tr>
<tr>
<td><strong>Java EE</strong><br/>(Enterprise Edition)</td>
<td>🌐 Web Enterprise</td>
<td>Large-scale business solutions</td>
<td>❌ Not required</td>
</tr>
<tr>
<td><strong>Java ME</strong><br/>(Micro Edition)</td>
<td>📱 IoT/Embedded</td>
<td>Constrained-resource environments</td>
<td>❌ Not required</td>
</tr>
</table>

---

## 🔧 Java Technology Stack: JDK, JRE, JVM

### Core Components Hierarchy

```
┌─────────────────────────────────────┐
│        JDK (Development Kit)        │
│  ┌─────────────────────────────────┐│
│  │      JRE (Runtime Platform)     ││
│  │  ┌─────────────────────────────┐││
│  │  │  JVM (Execution Engine)     │││
│  │  │                             │││
│  │  └─────────────────────────────┘││
│  │  + Standard Libraries          ││
│  └─────────────────────────────────┘│
│  + Development Tools & Compiler    │
└─────────────────────────────────────┘
```

- **🔧 JVM (Java Virtual Machine):** Core execution environment that interprets bytecode, ensuring cross-platform compatibility
- **🏃‍♂️ JRE (Java Runtime Environment):** Complete runtime solution including JVM + standard libraries for *executing* Java programs
- **👨‍💻 JDK (Java Development Kit):** Full development suite including JRE + compiler (`javac`) + debugging tools

---

## 💻 Windows Installation & Eclipse Configuration

### 🪟 JDK Installation on Windows

#### Complete Setup Process

1. **Obtain** JDK installer from Oracle or OpenJDK distribution
2. **Run** the `.exe` file and complete installation wizard

   ![Installation Process](screenshots/Installation_process_1.png)

3. **Setup System Variables:**
   - Create `JAVA_HOME` → `C:\Program Files\Java\jdk-21`
   - Modify `Path` → Include `%JAVA_HOME%\bin`

4. **Validate Setup** using Command Line:
   ```cmd
   java -version
   javac -version
   ```

   ![Java Verification](screenshots/Java_verification.png)

### 🌙 Eclipse IDE Configuration

#### Setting Up Development Workspace

1. **Initialize Project:** Navigate to `File > New > Java Project`

   ![Eclipse IDE Dashboard](screenshots/Eclipse_ide_dashboard.png)

2. **Project Configuration:**
   - Name: `CCRM-Project`
   - Verify JRE version compatibility

   ![Project Setup Step 1](screenshots/Project_setup_1.png)

3. **Complete Setup:** Select "Finish"

   ![Project Setup Step 2](screenshots/Project_setup_2.png)

4. **Structure Creation:** Right-click on `src` directory
   - Create `edu.ccrm.domain`
   - Create `edu.ccrm.cli`
   - Create `edu.ccrm.service`

   ![Project Setup Step 3](screenshots/Project_setup_3.png)

5. **Class Creation:** Right-click packages for new Java classes

   ![Project Development](screenshots/Project_development.png)

---

## 🗺️ Academic Syllabus Coverage Matrix

### 📚 Complete Topic Implementation

<details>
<summary><strong>🏗️ Object-Oriented Programming Foundations</strong></summary>

| Principle | Implementation Details | Code Location |
|-----------|----------------------|---------------|
| **Inheritance & Abstraction** | `Student` class inherits from abstract `Person` | `domain/Student.java` → `domain/Person.java` |
| **Polymorphism** | Abstract method `getDetails()` with multiple implementations | `Person` class hierarchy |
| **Encapsulation** | Private attributes with controlled access methods | All domain classes |

</details>

<details>
<summary><strong>🎨 Software Design Patterns</strong></summary>

| Design Pattern | Application | Code Implementation |
|----------------|-------------|-------------------|
| **Singleton Pattern** | Global configuration management | `service/AppConfig.java` |
| **Builder Pattern** | Structured object construction | `domain/Course.java` (inner class) |

</details>

<details>
<summary><strong>🔧 Advanced Java Capabilities</strong></summary>

| Technology | Application | Implementation File |
|------------|-------------|-------------------|
| **NIO.2 File Operations** | Advanced file handling | `io/DataImporter.java`, `io/BackupUtil.java` |
| **Stream API & Lambda** | Data filtering & transformation | `CourseService.java`, `DataImporter.java` |
| **Enhanced Enums** | Grade calculation system | `domain/Grade.java` |
| **Modern Date/Time** | Backup file timestamping | `io/BackupUtil.java` |

</details>

<details>
<summary><strong>🔍 Advanced Programming Techniques</strong></summary>

| Technique | Implementation | Technical Details |
|-----------|----------------|------------------|
| **Exception Handling** | Custom error management | `exception/StudentNotFoundException.java` |
| **Recursive Algorithms** | File system navigation | `calculateDirectorySize()` in `BackupUtil.java` |
| **Runtime Assertions** | Development-time validation | `Course.Builder` class checks |

</details>

---

## ⚡ System Operation & User Commands

### 🔧 Assertion Configuration
> **Critical:** Use the `-ea` parameter to activate assertion checking in the `Course.Builder` validation logic.

### 📋 Typical Usage Sequence

Standard application workflow:

```
🚀 System Initialization
├── 6️⃣ Load Data from CSV Files
├── 1️⃣ Display Student Registry (confirm import)
├── 2️⃣ Show Course Catalog (confirm import)
├── 3️⃣ Student Course Registration
│   ├── Student ID: S101
│   └── Course Code: MA201
├── 5️⃣ Generate Academic Transcript
└── 💾 Auto-Generated System Backup
```

### 📁 Backup Management System

System generates time-stamped backup files automatically:

![Backup Folder](screenshots/Backup_folder.png)

---

## 🎯 Core System Capabilities

- ✅ **Comprehensive OOP Architecture** with inheritance hierarchies and polymorphic behavior
- ✅ **Modern Java Features** leveraging Streams and functional programming paradigms
- ✅ **Industry-Standard Design Patterns** (Singleton, Builder methodologies)
- ✅ **Advanced File Operations** utilizing NIO.2 framework
- ✅ **Sophisticated Error Handling** through custom exception frameworks
- ✅ **Intelligent Backup System** with automated timestamping
- ✅ **Complete Academic Management** for student and course administration
- ✅ **Advanced GPA Computing** with weighted grade calculations

---

<div align="center">

**Developed with ❤️ using Java SE | Showcasing Contemporary Programming Excellence**

</div>
