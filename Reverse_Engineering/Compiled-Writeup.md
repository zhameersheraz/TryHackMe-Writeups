# Compiled — TryHackMe Writeup

**Challenge:** Compiled  
**Category:** Reverse Engineering  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/compiled](https://tryhackme.com/room/compiled)  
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
2. **`ltrace` needs the right input format** — if `scanf` uses a pattern like `DoYouEven%sCTF`, input that doesn't match the prefix causes scanf to fail silently
3. **`scanf %s` stops at whitespace** — it does NOT stop at the literal text after `%s` in the format string
4. **"Not stripped" binaries are easier** — function names like `main`, `strcmp` are preserved, making analysis faster
5. **Always exit tool shells before running OS commands** — GDB and radare2 have their own interpreters
