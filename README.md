

## 🚀 Features

* ✅ Recursive descent parser
* ✅ Expression handling (basic arithmetic)
* ✅ Code generation to x86 assembly
* ✅ Linux-compatible output (AT&T syntax)
* ✅ Simple execution via system calls
* ⚠️ Minimal type handling (educational focus)

---

## 🧠 Learning Goals

I designed to understand:

* How compilers work internally
* How high-level constructs map to assembly
* Syntax-directed translation
* Stack/register-based computation
* Basics of system-level programming

---

## 🏗️ Project Structure

```
.
├── src/            # Compiler source code
├── examples/       # Sample input programs
├── output/         # Generated assembly files
└── README.md
```

---

## ⚙️ How It Works

1. Input program is parsed using a **top-down recursive parser**
2. Expressions are translated into **assembly instructions**
3. Output is saved as a `.s` file
4. The assembly is compiled and linked to produce an executable

---

## ▶️ Running the Compiler

### Step 1: Generate Assembly

Run the compiler:

```bash
./compiler input.txt > test.s
```

---

### Step 2: Assemble & Link

```bash
as --32 -o test.o test.s
ld -m elf_i386 test.o -o test
```

---

### Step 3: Execute

```bash
./test
echo $?
```

👉 The program result is returned as the **exit code**.

---

## 🧾 Example Output (Assembly)

```asm
movl var, %ebx
movl $1, %eax   # sys_exit
int $0x80
```

---
