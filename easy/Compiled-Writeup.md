# Compiled — TryHackMe Writeup

**Challenge:** Compiled  
**Category:** Reverse Engineering  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** tryhackme.com/room/compiled  
**Target OS:** N/A (Binary Analysis)  
**Writeup by:** zham  
**Tags:** reversing  

---

## Description

“Strings can only help you so far.”

A reverse engineering challenge where you are given a compiled 64-bit ELF binary. The goal is to find the hidden password inside it. The tagline is a direct hint — strings shows you pieces, but you need disassembly to understand the full picture.

## Background Knowledge (Read This First!)

### What is an ELF Binary?

ELF (Executable and Linkable Format) is the standard binary format for Linux executables. When a program is compiled, the source code is converted into machine instructions stored in an ELF file. To understand what a binary does without the source code, you disassemble it — converting the machine instructions back into readable assembly.

### What is Reverse Engineering?

Reverse engineering a binary means analysing a compiled program to understand its logic without having the original source code. Common tools include strings (extract readable text), ltrace (trace library calls at runtime), and disassemblers like radare2 (convert machine code into assembly you can read).

### What is a Known Plaintext in RE?

In reverse engineering, you often know what the correct output should be — for example, the program prints Correct! or Try again!. Working backwards from that output through the disassembly tells you exactly what input the program expects.

### What is scanf Format Matching?

scanf in C reads input according to a format string. The format DoYouEven%sCTF means scanf expects the input to literally start with DoYouEven, then captures whatever comes next (the %s part) into a variable, and expects CTF to follow. The %s specifier stops reading at whitespace — it does not stop at the literal text CTF in the format string.

## Prerequisites

- Kali Linux
- Tools: file, strings, ltrace, gdb, radare2

## Mistakes Made

### ❌ ltrace showed wrong strcmp arguments
After typing `test`, ltrace showed `strcmp("", "__dso_handle")` — an empty string, not `"test"`. The `scanf` format `DoYouEven%sCTF` requires input to match that exact pattern. Typing just `test` doesn't match the `DoYouEven` prefix, so `scanf` captured nothing and left `s1` empty. This is why disassembly is necessary to understand the exact format expected.

### ❌ Tried `DoYouEvenStringsForNoobCTF` as the password
Saw `StringsI` + `sForNoob` + `DoYouEven%sCTF` in strings output and assumed the password was some combination of those. Those strings are built on the stack for a different check path in the binary — without disassembly, there's no way to know which string is actually compared at runtime.

### ❌ Tried `DoYouEven_initCTF` instead of `DoYouEven_init`
Saw `DoYouEven%sCTF` in the format string and included `CTF` at the end. But `scanf %s` reads until whitespace — it does NOT stop at the literal `CTF` text after `%s` in the format. So `_initCTF` got captured instead of just `_init`.

### ❌ Ran shell commands inside GDB / Radare2
Tried running `strings ./binary` while still inside GDB, which gave `Undefined command: "strings"`. GDB and radare2 have their own command shells — always type `quit` / `q` to exit first before running OS commands.

---

## All Flags Summary

| Flag | Location | Value |
|---|---|---|
| Password | Recovered by disassembling scanf format and strcmp target | DoYouEven_init |

## Attack Chain Summary

```bash
file -> ELF 64-bit binary, not stripped
   |
ltrace -> scanf fails, empty string, not enough info
   |
strings -> finds fragments: "DoYouEven%sCTF", "_init"
   |
r2 pdf @ main -> scanf extracts middle %s -> strcmp against "_init"
   |
Input: "DoYouEven_init" -> Correct!
```

## Tools Used

| Tool | Purpose |
|---|---|
| file | Identify binary type |
| ltrace | Trace library calls at runtime |
| strings | Extract printable strings from binary |
| radare2 | Disassemble and analyse binary |

## Key Takeaways

- **strings****is a starting point, not the answer** — disassemble to understand how the strings are actually used
- **ltrace****needs the right input format** — if scanf uses a pattern like DoYouEven%sCTF, input that does not match the prefix causes scanf to fail silently
- **scanf %s****stops at whitespace** — it does not stop at the literal text after %s in the format string
- **Not stripped binaries are easier** — function names like main and strcmp are preserved, making analysis faster
- **Always exit tool shells before running OS commands** — GDB and radare2 have their own interpreters; type q to exit first

## Step 1: Read the Source Code

There is no source code given for this challenge. I start by identifying what I am working with.

## Step 2: Identify the Binary

I open a terminal and run file on the binary to see what type it is:

![Terminal session showing the solve](assets/Compiled/session.png)

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ file Compiled-1688545393558.Compiled
Compiled-1688545393558.Compiled: ELF 64-bit LSB pie executable, x86-64, dynamically linked, not stripped
```

What I learn from this: - 64-bit ELF Linux binary - Dynamically linked (uses external libraries like libc) - Not stripped — symbol names like main and strcmp are preserved, which makes analysis easier

## Step 3: Try ltrace

ltrace intercepts library calls at runtime and prints their arguments. I run it and type test as input to see what happens:

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ ltrace ./Compiled-1688545393558.Compiled
# type: test
strcmp("", "__dso_handle") = -95
strcmp("", "_init")        = -95
printf("Try again!")
```

scanf returned 0 — it did not capture my input at all. The strcmp calls are comparing empty strings against symbol names. ltrace is not enough here because I do not know what format scanf expects, so my input never gets read properly.

## Step 4: Try strings

I run strings to extract printable text from the binary:

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ strings ./Compiled-1688545393558.Compiled
StringsI
sForNoob
DoYouEven%sCTF
_init
Correct!
Try again!
```

I can see StringsI, sForNoob, DoYouEven%sCTF, and _init. The pieces are there but I do not know how they connect. The challenge tagline makes sense now — strings alone is not the answer.

## Step 5: Disassemble with Radare2

I open the binary in radare2 with analysis enabled:

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ r2 -A ./Compiled-1688545393558.Compiled
```

Inside radare2 I print the disassembly of main:

```bash
[0x00001060]> pdf @ main
```

Key parts of the assembly output:

```bash
; builds "StringsIsForNoobs" on the stack (red herring)
movabs rax, 'StringsI'
movabs rdx, 'sForNoob'

; reads input using format "DoYouEven%sCTF" -> captures middle part into s1
lea rax, str.DoYouEven_sCTF
call scanf

; compares s1 against "_init"
lea rdx, str._init
call strcmp(s1, "_init")
; equal     -> Correct!
; not equal  -> Try again!
```

The logic is now clear: - scanf("DoYouEven%sCTF") reads my input and extracts the %s middle part into s1 - s1 is then compared against "_init" - To get Correct!, s1 must equal "_init" — so I need to type DoYouEven_init and scanf will capture _init as s1

I type q to exit radare2.

## Step 6: Confirm the Password

I run the binary and type the password:

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo "DoYouEven_init" | ./Compiled-1688545393558.Compiled
Password: Correct!
```

FLAG: DoYouEven_init

## Step 1: Identify the Binary

```bash
file Compiled-1688545393558.Compiled
```

**Result:**
```
ELF 64-bit LSB pie executable, x86-64, dynamically linked, not stripped
```

**What we know:**
- 64-bit ELF Linux binary
- Dynamically linked (uses external libraries like libc)
- **Not stripped** — symbol names are preserved, which helps with analysis

---

## Step 2: Try ltrace

`ltrace` intercepts library calls like `strcmp()` and prints both arguments — often revealing a hardcoded password comparison directly.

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

`scanf` returned 0 — it didn't capture the input properly. The `strcmp` calls were comparing empty strings against symbol names. `ltrace` alone was not enough here.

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

This is exactly the room's hint in action — strings can only help you so far. The pieces are visible but the logic connecting them is not.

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
- To get `Correct!`, `s1` must equal `"_init"` — so type `DoYouEven_init` and scanf captures `_init` as `s1`, stops at the newline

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
