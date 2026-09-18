# xV6 Operating System Optimisation

> A comprehensive collection of operating system optimization implementations for the MIT xV6 teaching kernel, focusing on memory management and process scheduling enhancements.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [Module Descriptions](#module-descriptions)
- [Getting Started](#getting-started)
- [Directory Guide](#directory-guide)

---

##  Project Overview

This project contains **advanced operating system implementations and optimizations** built on top of the **xV6 kernel** (MIT's educational UNIX-like operating system). It demonstrates key OS concepts through practical implementations of:

### **Key Focus Areas:**
-  **Memory Management** - Memory allocation strategies and paging techniques
-  **Process Scheduling** - CPU scheduling algorithms for efficient process execution

### **Educational Value:**
- Hands-on implementation of core OS concepts
- Real-world applications of scheduling algorithms
- Memory management optimization techniques
- Understanding kernel-level operations

---

##  Project Structure

```
d:\OS project\
├── README.md
└── xV6-Optimisation/
    └── OS-Lab/
        ├── Memory Management/
        │   ├── Lazy Memory Allocation/
        │   └── Paging/
        └── Scheduling/
            ├── Lottery Scheduling/
            └── SJF Scheduling/
```

---

##  Module Descriptions

### **1. Memory Management Optimizations**

#### **1.1 Lazy Memory Allocation**
- **Purpose**: Implements demand paging where memory is allocated on-demand rather than upfront
- **Key Files**:
  - `testlazy.c` - Test suite for lazy allocation functionality
  - `trap.c` - Trap handler for page faults
  - `vm.c` - Virtual memory management
  - `sysproc.c` - System procedures for memory operations
  - `Makefile` - Build configuration

**Benefits:**
- Reduced memory overhead
- Faster process creation
- Efficient resource utilization

#### **1.2 Paging**
- **Purpose**: Implements virtual memory with page-based address translation
- **Key Files**:
  - `defs.h` - Core definitions and function prototypes
  - `kalloc.c` - Kernel memory allocator
  - `mmu.h` - Memory Management Unit definitions
  - `vm.c` - Virtual memory implementation
  - `proc.c` - Process management
  - `proc.h` - Process structures
  - `trap.c` - Interrupt and trap handling
  - `memtest.c` - Memory testing utilities

**Features:**
- Page table management
- Virtual-to-physical address translation
- Memory protection mechanisms

---

### **2. Process Scheduling Optimizations**

#### **2.1 Lottery Scheduling**
- **Purpose**: Implements a probabilistic scheduling algorithm where CPU time is allocated via "lottery tickets"
- **Key Files**:
  - `lotterytest.c` - Test program for lottery scheduling
  - `proc.c`/`proc.h` - Process structure and management
  - `syscall.c`/`syscall.h` - System call implementations
  - `sysproc.c` - System procedures for process operations
  - `timewithtickets.c` - Ticket and timing management
  - `processlist.c` - Process list management
  - `rand.c` - Random number generation
  - `proc_info.h` - Process information structures
  - `user.h` - User-space definitions
  - `usys.S` - User-space system call stubs
  - `Makefile` - Build configuration

**Algorithm Highlights:**
- Probabilistic resource allocation
- Fairness through randomization
- Configurable ticket distribution
- Starvation prevention

#### **2.2 SJF Scheduling (Shortest Job First)**
- **Purpose**: Implements the SJF scheduling algorithm that prioritizes processes with shortest burst times
- **Key Files**:
  - `proc.c`/`proc.h` - Process structure and SJF logic
  - `syscall.c`/`syscall.h` - System call interface
  - `sysproc.c` - System procedures
  - `getProcInfo.c` - Retrieve process information
  - `getMaxPid.c` - Get maximum process ID
  - `getNumProc.c` - Get process count
  - `setBurstTime.c` - Set process burst time
  - `processInfo.h` - Process info structures
  - `param.h` - System parameters
  - `defs.h` - Definitions
  - `trap.c` - Interrupt handling
  - `test_1.c`, `test_2.c`, `test_3.c` - Test suites
  - `user.h` - User-space definitions
  - `usys.S` - System call stubs
  - `Makefile` - Build configuration

**Algorithm Highlights:**
- Minimizes average waiting time
- Requires burst time prediction/tracking
- Optimal for batch processing
- Lower context switching overhead

---

##  Getting Started

### **Prerequisites:**
- xV6 kernel source code
- GCC compiler (RISC-V or x86 cross-compiler)
- Make build system
- Basic understanding of operating systems concepts

### **Building a Module:**

1. Navigate to the desired module directory:
   ```bash
   cd xV6-Optimisation/OS-Lab/Memory\ Management/Lazy\ Memory\ Allocation/
   ```

2. Build the project:
   ```bash
   make
   ```

3. Run tests (specific commands depend on the module):
   ```bash
   make test
   # or run specific test files
   ./testlazy
   ```

---

##  Directory Guide

### **Memory Management Modules**

| Module | Location | Purpose |
|--------|----------|---------|
| **Lazy Allocation** | `/Memory Management/Lazy Memory Allocation/` | On-demand memory allocation implementation |
| **Paging** | `/Memory Management/Paging/` | Virtual memory and page table management |

### **Scheduling Modules**

| Module | Location | Purpose |
|--------|----------|---------|
| **Lottery Scheduling** | `/Scheduling/Lottery Scheduling/` | Probabilistic CPU scheduling |
| **SJF Scheduling** | `/Scheduling/SJF Scheduling/` | Shortest Job First scheduling |

---

##  Key Files Overview

### **Common Across Modules:**
- **Makefile** - Build system configuration
- **proc.c / proc.h** - Process management and scheduling logic
- **syscall.c / syscall.h** - System call interface
- **sysproc.c** - System procedures
- **trap.c** - Interrupt and exception handling
- **user.h** - User-space definitions
- **usys.S** - User-space system call stubs

### **Memory Management Specific:**
- **vm.c** - Virtual memory implementation
- **kalloc.c** - Kernel memory allocator
- **mmu.h** - Memory Management Unit definitions

### **Scheduling Specific:**
- **rand.c** - Random number generation (Lottery)
- **defs.h** - Function prototypes
- **param.h** - System parameters and tuning constants

---

##  Comparison Matrix

| Feature | Lazy Allocation | Paging | Lottery Scheduling | SJF Scheduling |
|---------|-----------------|--------|-------------------|----------------|
| **Category** | Memory Mgmt | Memory Mgmt | Scheduling | Scheduling |
| **Key Benefit** | Reduced overhead | Memory protection | Fair probabilistic | Optimal wait time |
| **Complexity** | Medium | High | Medium | High |
| **Use Case** | Dynamic processes | Protected memory | Interactive systems | Batch processing |

---

##  Notes for Contributors

- Each module is **self-contained** with its own Makefile
- Follow xV6 coding conventions and kernel style guidelines
- Thoroughly test modifications using provided test suites
- Document changes clearly in code comments
- Ensure compatibility with the base xV6 kernel

---

##  Related Concepts

- **Virtual Memory** - Address space abstraction and translation
- **Paging** - Dividing memory into fixed-size pages
- **Scheduling Algorithms** - CPU resource allocation strategies
- **Process Management** - Kernel structures for process control
- **Interrupts & Traps** - Handling asynchronous and synchronous events

---

##  Important Considerations

1. **Kernel-Level Code**: These implementations operate at the kernel level and require careful testing
2. **System-Specific**: Build configurations may need adjustment for your target system (x86 vs RISC-V)
3. **Educational Purpose**: Designed for learning; production systems may require additional optimizations
4. **Compatibility**: Ensure xV6 kernel version compatibility with implementation

---

**Last Updated**: August 30, 2026

For questions or issues, refer to individual module Makefiles and test files for specific usage instructions.
