# Linkers and Loaders: Simple Summary

## 1. The big picture
- A program is stored on **disk** as a **binary executable file** (for example `a.out` on Linux or `prog.exe` on Windows).
- To run, it must be:
  1. **loaded into memory**
  2. placed inside a **process**
- After that, the program can run on a CPU core.

## 2. The full journey: source code → running program

```
main.c  ──(compiler)──►  main.o  ──(linker)──►  main  ──(loader)──►  running in memory
source file              object file            executable           process
                                 ▲
                         other .o files / libraries
                         (e.g. libc, math library -lm)
```

| Step | Tool | Input | Output |
|---|---|---|---|
| 1. Compile | **Compiler** (e.g. `gcc -c`) | Source file (`main.c`) | **Relocatable object file** (`main.o`) |
| 2. Link | **Linker** (e.g. `ld`) | Object files + libraries | **Executable file** (`main`) |
| 3. Load | **Loader** | Executable file | Program in memory, ready to run |

## 3. Step 1: Compiling → relocatable object file
- The compiler turns each source file into an **object file** (`.o`).
- It's called **relocatable** because it can be placed **anywhere in memory**. Its final addresses aren't fixed yet.

## 4. Step 2: Linking → executable file
- The **linker** combines all the object files into **one executable file**.
- It can also add **libraries**, such as:
  - the standard C library (`libc`)
  - the math library (added with the flag **`-lm`**)
- Think of it like **bundling** in web development: many separate files get combined into one runnable output.

## 5. Step 3: Loading → into memory
- The **loader** copies the executable into memory so it can run on the CPU.
- **Relocation** happens during linking and loading:
  - gives each part of the program its **final memory address**
  - updates the code and data to use those addresses
  - this makes sure the program can find its **variables** and call **library functions** correctly

## 6. What happens when you type `./main` (UNIX/Linux)
1. The **shell** creates a new process with the **`fork()`** system call
2. The shell calls the loader with the **`exec()`** system call, passing it the file name `main`
3. The **loader** loads the program into the **new process's memory**
4. The program starts running

- **GUI version:** double-clicking an app icon starts the loader in a similar way.

## 7. Static vs dynamic linking

| | **Static linking** | **Dynamic linking** |
|---|---|---|
| When are libraries added? | At **link time**, inside the executable | At **load time / run time** |
| Executable size | Bigger (includes all library code) | Smaller |
| Unused library code? | Included anyway | Only loaded **if needed** |
| Memory sharing | Each program has its own copy | **Many processes can share one copy** of the library |
| Examples | — | Windows **DLLs** (`.dll`), Linux **shared objects** (`.so`) |

- **How dynamic linking works:** the linker doesn't copy the library in. It adds **relocation info** (notes saying "this library is needed") so the library can be linked and loaded when the program starts.
- **Main benefit:** saves **disk space** and **memory** (more on memory sharing in Chapter 9).
- **Try it:** `ldd ./main` on Linux lists the dynamic libraries a program needs.

## 8. Standard file formats
- Object files and executables use a **standard format**. It contains:
  - the compiled **machine code**
  - a **symbol table**: metadata about the program's **functions and variables**
- The executable also stores the **entry point**: the address of the **first instruction** to run when the program starts.

| OS | Executable format |
|---|---|
| UNIX / Linux | **ELF** (Executable and Linkable Format) |
| Windows | **PE** (Portable Executable) |
| macOS | **Mach-O** |

- ELF has **separate formats** for relocatable files (`.o`) and executable files.
- **Try it:** `file ./main` or `readelf -h ./main` on Linux shows the ELF details, including the entry point.

---

## Quick recap
- **Compiler:** source code → relocatable object file (`.o`)
- **Linker:** combines object files + libraries → one executable
- **Loader:** puts the executable into memory so it can run
- **Relocation:** gives final memory addresses to code and data
- **`./main`:** shell runs `fork()` (new process), then `exec()` (load the program)
- **Dynamic linking:** libraries are loaded only when needed and can be shared → saves memory
- **File formats:** ELF (Linux), PE (Windows), Mach-O (macOS). Each holds machine code, a symbol table and an entry point
