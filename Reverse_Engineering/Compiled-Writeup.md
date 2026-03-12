# Compiled — TryHackMe Writeup

**Challenge:** Compiled  
**Category:** Reverse Engineering  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** tryhackme.com/room/compiled  
**Target OS:** N/A (Binary Analysis)  
**Solver:** zham

**Flags:**
- Password: `DoYouEven_init`

---

## Description

"Strings can only help you so far."

A reverse engineering challenge where you are given a compiled 64-bit ELF binary. The goal is to find the hidden password inside it. The tagline is a direct hint — `strings` shows you pieces, but you need disassembly to understand the full picture.

---

## Prerequisites

- Kali Linux
- Tools: `file`, `strings`, `ltrace`, `gdb`, `radare2`

---

## Step 1: Identify the Binary

```bash
file Compiled-1688545393558.Compiled
```

**Result:**
```
ELF 64-bit LSB pie executable, x86-64, dynamically linked, not stripped
```

---

## Step 2: Try ltrace

`ltrace` intercepts library calls like `strcmp()` — sometimes it directly shows the password being compared.

```bash
ltrace ./Compiled-1688545393558.Compiled
# type: test
```

**Result:**
```
strcmp("", "__dso_handle") = -95
strcmp("", "_init")        = -95
printf("Try again!")
```

`scanf` returned 0 — it didn't capture the input properly. `ltrace` alone wasn't enough here.

---

## Step 3: Try strings

```bash
strings ./Compiled-1688545393558.Compiled
```

**Interesting output:**
```
StringsI
sForNoob
DoYouEven%sCTF
_init
Correct!
Try again!
```

Pieces are visible but without disassembly, it's hard to know how they connect.

---

## Step 4: Disassemble with Radare2

```bash
r2 -A ./Compiled-1688545393558.Compiled
```

Inside radare2:
```
pdf @ main
```

**Key parts of the assembly:**

```asm
; builds "StringsIsForNoobs" on the stack (red herring)
movabs rax, 'StringsI'
movabs rdx, 'sForNoob'

; reads input using format "DoYouEven%sCTF" → captures middle part into s1
lea rax, str.DoYouEven_sCTF
call scanf

; compares s1 against "_init"
lea rdx, str._init
call strcmp(s1, "_init")
; equal    → Correct!
; not equal → Try again!
```

**The logic:**
- `scanf("DoYouEven%sCTF")` reads input and extracts the `%s` middle part into `s1`
- `s1` is then compared against `"_init"`
- So the correct input is `DoYouEven_init` — scanf captures `_init` as `s1`, hits the newline, and stops

---

## Step 5: Confirm the Password

```bash
echo "DoYouEven_init" | ./Compiled-1688545393558.Compiled
```

**Result:**
```
Password: Correct!
```

✅ **Password: `DoYouEven_init`**

---

## Mistakes Made

### ❌ Tried `DoYouEvenStringsForNoobCTF` as the password
Saw `StringsI` + `sForNoob` in strings output and assumed it was the answer. Those strings are just built on the stack as a red herring — never actually used as the password comparison.

### ❌ Tried `DoYouEven_initCTF` instead of `DoYouEven_init`
Added `CTF` at the end thinking it was part of the password. But `scanf %s` stops at whitespace, not at the literal `CTF` suffix in the format string — so `_initCTF` got captured instead of just `_init`.

### ❌ Ran shell commands inside GDB / Radare2
Tried running `strings ./binary` while still inside GDB. These tools have their own shell — always type `quit` / `q` to exit first.

---

## Attack Chain Summary

```
file → ELF 64-bit binary
   ↓
ltrace → scanf fails, not enough info
   ↓
strings → finds fragments: "DoYouEven%sCTF", "_init"
   ↓
r2 pdf @ main → scanf extracts middle %s → strcmp against "_init"
   ↓
Input: "DoYouEven_init" → Correct!
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| `file` | Identify binary type |
| `ltrace` | Trace library calls at runtime |
| `strings` | Extract printable strings from binary |
| `radare2` | Disassemble and analyze binary |

---

## Key Takeaways

1. **`strings` is a starting point, not the answer** — disassemble to understand how the strings are actually used
2. **`scanf %s` stops at whitespace** — it does NOT stop at the literal text after `%s` in the format string
3. **"Not stripped" binaries are easier** — function names like `main`, `strcmp` are preserved, making analysis faster
