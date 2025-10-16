# SPOS-Practical | System Programming & Operating System Lab Implementations

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)](https://www.java.com/)
[![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)](<https://en.wikipedia.org/wiki/C_(programming_language)>)
[![LEX](https://img.shields.io/badge/LEX-4B8BBE?style=for-the-badge&logo=gnu&logoColor=white)](<https://en.wikipedia.org/wiki/Lex_(software)>)
[![YACC](https://img.shields.io/badge/YACC-FF6B6B?style=for-the-badge&logo=gnu&logoColor=white)](https://en.wikipedia.org/wiki/Yacc)

> **Complete collection of System Programming and Operating System practical implementations for Computer Science students and professionals**

## 🚀 Quick Start

```bash
git clone https://github.com/gauravxtech/SPOS-Practical.git
cd SPOS-Practical
# Navigate to specific implementation directory
cd PassOneAssembler
javac *.java
java Main
```

## 📚 Table of Contents

- [Overview](#overview)
- [Group A - Assemblers & Macro Processors](#group-a---assemblers--macro-processors)
- [Group B - Lexical Analysis & Parsing](#group-b---lexical-analysis--parsing)
- [Group C - Operating System Algorithms](#group-c---operating-system-algorithms)
- [Group D - Memory Management](#group-d---memory-management)
- [Technologies Used](#technologies-used)
- [Installation & Setup](#installation--setup)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This repository contains **comprehensive implementations** of core **System Programming** and **Operating System** concepts, designed for:

- 🎓 **Computer Science Students** - Complete lab practicals with detailed explanations
- 👨‍💻 **Software Developers** - Reference implementations for system-level programming
- 🏫 **Educators** - Teaching resources with working code examples
- 📖 **Self-learners** - Step-by-step implementations with documentation

### Key Features

- ✅ **Production-ready code** with proper error handling
- 📝 **Detailed documentation** and inline comments
- 🧪 **Test cases** and sample inputs/outputs
- 🔧 **Cross-platform compatibility** (Windows/Linux/macOS)
- 📊 **Performance analysis** and complexity explanations

---

## 🔧 Group A - Assemblers & Macro Processors

### 1. [Two-Pass Assembler (Pass One)](./PassOneAssembler/)

**Implementation:** Java OOP | **Concepts:** Symbol Table, Literal Table, Intermediate Code

```java
// Key Features:
- Symbol table construction
- Literal table management
- Location counter maintenance
- Intermediate code generation
```

**Learning Outcomes:** Understanding assembler design, symbol resolution, and code translation phases.

### 2. [Two-Pass Assembler (Pass Two)](./PassTwoAssembler/)

**Implementation:** Java OOP | **Concepts:** Machine Code Generation, Address Resolution

```java
// Key Features:
- Machine code generation
- Symbol address resolution
- Error handling and reporting
- Object code output
```

### 3. [Macro Processor (Pass One)](./PassOneMacroProcessor/)

**Implementation:** Java OOP | **Concepts:** Macro Definition Table (MDT), Macro Name Table (MNT)

```java
// Key Features:
- Macro definition recognition
- Parameter handling
- Nested macro support
- MDT/MNT construction
```

### 4. [Macro Processor (Pass Two)](./PassTwoMacroProcessor/)

**Implementation:** Java OOP | **Concepts:** Macro Expansion, Parameter Substitution

```java
// Key Features:
- Macro call expansion
- Parameter substitution
- Conditional assembly
- Output code generation
```

---

## 🔍 Group B - Lexical Analysis & Parsing

### 1. [Dynamic Link Library (DLL)](./DLL/)

**Implementation:** C/Java JNI | **Concepts:** Shared Libraries, Native Interface

```c
// Mathematical operations DLL
- Addition, Subtraction, Multiplication
- Cross-platform compatibility
- JNI integration examples
```

### 2. [LEX - Java Token Recognition](./LEX_JAVA_PROGRAM_TOKENS/)

**Implementation:** LEX/Flex | **Concepts:** Lexical Analysis, Token Generation

```lex
// Recognizes Java tokens:
- Keywords (class, public, static, etc.)
- Identifiers and literals
- Operators and delimiters
- Comments and whitespace handling
```

### 3. [LEX - File Statistics](./LEX_FILE_STATS/)

**Implementation:** LEX/Flex | **Concepts:** Pattern Matching, File Processing

```lex
// Counts and analyzes:
- Lines, words, characters
- Different token types
- File structure analysis
```

### 4. [YACC - Variable Declaration Parser](./YACC_VARIABLE_DECLARATION/)

**Implementation:** YACC/Bison | **Concepts:** Syntax Analysis, Grammar Rules

```yacc
// Validates Java variable declarations:
- Type checking (int, float, char, etc.)
- Syntax validation
- Error reporting
```

### 5. [YACC - Sentence Recognition](./YACC_SENTENCE_CHECK/)

**Implementation:** YACC/Bison | **Concepts:** Context-Free Grammar, Parse Trees

```yacc
// Recognizes sentence structures:
- Simple sentences
- Compound sentences
- Grammar rule validation
```

---

## ⚙️ Group C - Operating System Algorithms

### 1. [CPU Scheduling Algorithms](./Scheduling%20Algorithms/)

**Implementation:** Java OOP | **Concepts:** Process Management, Scheduling Policies

#### Algorithms Implemented:

- **FCFS (First Come First Serve)** - Non-preemptive scheduling
- **SJF (Shortest Job First)** - Preemptive shortest remaining time
- **Priority Scheduling** - Non-preemptive priority-based
- **Round Robin** - Preemptive time-slice scheduling

```java
// Features:
- Gantt chart generation
- Turnaround time calculation
- Waiting time analysis
- Response time metrics
```

### 2. [Banker's Algorithm](./Bankers_Algorithm/)

**Implementation:** Java OOP | **Concepts:** Deadlock Avoidance, Resource Allocation

```java
// Deadlock prevention features:
- Safe state detection
- Resource request validation
- Allocation matrix management
- Need matrix calculation
```

### 3. [UNIX System Calls](./UNIX_SYSTEM_CALLS/)

**Implementation:** C/Shell Script | **Concepts:** Process Management, System Programming

```c
// System calls implemented:
- fork() - Process creation
- exec() family - Program execution
- wait() - Process synchronization
- ps - Process status
```

---

## 💾 Group D - Memory Management

### 1. [Page Replacement Algorithms](./PAGE_REPLACEMENT_ALGORITHMS/)

**Implementation:** Java OOP | **Concepts:** Virtual Memory, Paging

#### Algorithms Implemented:

- **FIFO (First In First Out)** - Simple queue-based replacement
- **LRU (Least Recently Used)** - Optimal for temporal locality
- **Optimal Algorithm** - Theoretical best performance

```java
// Performance metrics:
- Page fault calculation
- Hit ratio analysis
- Memory utilization
- Algorithm comparison
```

---

## 🛠️ Technologies Used

| Technology       | Purpose                             | Version     |
| ---------------- | ----------------------------------- | ----------- |
| **Java**         | Core implementations, OOP concepts  | JDK 8+      |
| **C**            | System calls, low-level programming | GCC 7+      |
| **LEX/Flex**     | Lexical analyzer generation         | 2.6+        |
| **YACC/Bison**   | Parser generation                   | 3.0+        |
| **Shell Script** | UNIX system programming             | Bash 4+     |
| **Make**         | Build automation                    | GNU Make 4+ |

---

## 🚀 Installation & Setup

### Prerequisites

```bash
# Java Development Kit
sudo apt-get install openjdk-11-jdk

# GCC Compiler
sudo apt-get install gcc

# LEX and YACC
sudo apt-get install flex bison

# Make utility
sudo apt-get install make
```

### Quick Setup

```bash
# Clone the repository
git clone https://github.com/gauravxtech/SPOS-Practical.git
cd SPOS-Practical

# For Java programs
cd PassOneAssembler
javac *.java
java Main

# For C programs
cd ../UNIX_SYSTEM_CALLS
gcc -o program program.c
./program

# For LEX programs
cd ../LEX_FILE_STATS
lex program.l
gcc lex.yy.c -o lexer
./lexer input.txt

# For YACC programs
cd ../YACC_SENTENCE_CHECK
yacc -d program.y
lex program.l
gcc y.tab.c lex.yy.c -o parser
./parser
```

---

## 📊 Learning Path

### Beginner Level

1. Start with **PassOne Assembler** - Understand symbol tables
2. Move to **LEX File Stats** - Learn pattern matching
3. Try **FCFS Scheduling** - Basic OS concepts

### Intermediate Level

1. **Two-Pass Assembler** complete implementation
2. **Macro Processor** - Advanced text processing
3. **Banker's Algorithm** - Resource management

### Advanced Level

1. **YACC Parsers** - Compiler construction
2. **Page Replacement** - Memory management
3. **UNIX System Calls** - Low-level programming

---

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### How to Contribute

1. 🍴 Fork the repository
2. 🌟 Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. 💾 Commit changes (`git commit -m 'Add AmazingFeature'`)
4. 📤 Push to branch (`git push origin feature/AmazingFeature`)
5. 🔄 Open a Pull Request

---

## 📈 Repository Stats

![GitHub stars](https://img.shields.io/github/stars/gauravxtech/SPOS-Practical?style=social)
![GitHub forks](https://img.shields.io/github/forks/gauravxtech/SPOS-Practical?style=social)
![GitHub issues](https://img.shields.io/github/issues/gauravxtech/SPOS-Practical)
![GitHub license](https://img.shields.io/github/license/gauravxtech/SPOS-Practical)

---

## 🏷️ Keywords

`system-programming` `operating-system` `java` `c-programming` `assembler` `macro-processor` `lexical-analysis` `yacc` `lex` `cpu-scheduling` `bankers-algorithm` `page-replacement` `unix-system-calls` `computer-science` `algorithms` `data-structures` `compiler-design` `memory-management` `process-scheduling` `deadlock-avoidance`

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Gaurav Kumar Singh** - [@gauravxtech](https://github.com/gauravxtech)

---

## 🌟 Show Your Support

Give a ⭐️ if this project helped you learn system programming concepts!

---

**Made with ❤️ for the Computer Science Community**
