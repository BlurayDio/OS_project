# 🧠 Virtual Memory Management Simulator (C Project)

This project is a **Virtual Memory Management Simulator** written in C that models how operating systems handle **paging**, **page tables**, **page replacement algorithms**, and **swap memory**.  
It simulates physical memory, swap space, page faults, and different replacement strategies like **FIFO**, **LRU**, and **RANDOM**.

---

## 📁 Project Structure

| File | Description |
|------|--------------|
| `main.c` | Entry point of the simulator. Initializes parameters, reads user input, and simulates memory access (Read/Write). |
| `vm.h` | Global definitions, constants, and macros used across modules. |
| `disk.c` / `disk.h` | Handles **swap space** (simulated disk I/O). Implements read/write to swap and statistics tracking. |
| `pagetable.c` / `pagetable.h` | Implements the **page table**, MMU (Memory Management Unit), and handles **page faults** and **frame allocation**. |
| `list.c` / `list.h` | Provides a simple **doubly linked list** implementation (used for page tracking if needed). |
| `replacement.c` | Implements **page replacement policies**: FIFO, LRU, and RANDOM. |
| `Makefile` *(optional)* | Can be used to compile and run all the modules together. |

---

## ⚙️ Compilation

Make sure you have GCC installed.

```bash
gcc main.c disk.c pagetable.c list.c -o vm_sim
```

(If you have separate files for replacement and vm modules, include them too.)

---

## 🚀 Usage

Run the compiled executable with the following format:

```bash
./vm_sim [#PAGE] [#FRAME] [#PROCESS] [REPLACEMENT_POLICY]
```

### Example:
```bash
./vm_sim 16 8 2 1
```

### Parameters:
| Argument | Meaning |
|-----------|----------|
| `#PAGE` | Total number of virtual pages per process (1–256) |
| `#FRAME` | Total number of physical memory frames (1–256) |
| `#PROCESS` | Number of processes in the system (1–256) |
| `REPLACEMENT_POLICY` | 0: RANDOM, 1: FIFO, 2: LRU |

---

## 🧩 Input Format

Input requests are read from **stdin** (standard input):

```
<pid> <type> <address> [<byte>]
```

| Field | Meaning |
|--------|----------|
| `pid` | Process ID (0 to NUM_PROC - 1) |
| `type` | Access type: `R` = Read, `W` = Write |
| `address` | Virtual address (in hex, e.g., 0x10) |
| `byte` | Data byte (only for write operations) |

### Example Input:
```
0 R 0x01
0 W 0x02 A
1 R 0x03
```

---

## 📊 Sample Output

```
# PAGE: 16, # FRAME: 8, # PROC: 2, Replacement Policy: 1 - FIFO
[pid 0, R] 0x1 --> 0x1: A [hit]
[pid 0, W] 0x2 --> 0x2: B [miss]
...
=====================================
Request: 10
Page Hit: 6 (60.00%)
Page Miss: 4 (40.00%)
Swap Disk read: 3
Swap Disk write: 2
```

---

## 🧮 Features

✅ Simulates:
- Paging and page tables  
- Page hits and misses  
- Page replacement using FIFO, LRU, and RANDOM  
- Swap disk read/write counts  
- Physical memory mapping and address translation  

✅ Statistics:
- Total requests  
- Hit/Miss ratio  
- Swap I/O stats  

---

## 🧰 Example Workflow

```bash
# Compile
gcc main.c disk.c pagetable.c list.c -o vm_sim

# Run simulation (e.g., 4 pages, 2 frames, 2 processes, FIFO policy)
./vm_sim 4 2 2 1 < input.txt
```

---

## 🧱 Dependencies

- Standard C libraries only (`stdio.h`, `stdlib.h`, `stdbool.h`)
- Works on any Linux / macOS / Windows (MinGW) environment

---

## 📘 Notes

- Each process maintains its own **page table**.
- **Swap space** is simulated using a 2D array (`SWAP_DISK[pid][page]`).
- **Physical memory** is simulated with a `PHYSICAL_MEM` array.
- For LRU replacement, an internal **counter** tracks recent usage.
- Debug mode can be enabled by removing `#define NDEBUG` in `vm.h`.

---

## 📈 System Flow (Simplified)

```
        +-------------+
        |  User Input |
        +------+------+ 
               |
               v
        +-------------+
        |     MMU     |  <-- Translates virtual to physical
        +------+------+ 
               |
        |---------------------------|
        |  Page Hit / Miss Check    |
        |---------------------------|
               |
     +----------+----------+
     |                     |
     v                     v
  Page Hit            Page Fault
                         |
                         v
          +----------------------------+
          | Page Replacement Algorithm |
          | (FIFO / LRU / RANDOM)      |
          +-------------+--------------+
                        |
                        v
                  +-------------+
                  |  Swap Disk  |
                  +-------------+
```

---

## ✍️ Author

**BlurayDio**  
🎓 Computer Science & Engineering Student  
💻 Focused on Operating Systems & Systems Programming  
🔗 [GitHub Profile](https://github.com/BlurayDio)

---
