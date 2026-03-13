# W1seGuy — TryHackMe Writeup

**Challenge:** W1seGuy  
**Category:** Cryptography  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/w1seguy](https://tryhackme.com/room/w1seguy)  
**Target OS:** N/A (Network / Crypto)  
**Solver:** zham

**Flags:**
- Flag 1: `THM{p1alntExtAtt4ckcAnr3alLyhUrty0urxOr}`
- Flag 2: `THM{BrUt3_ForC1nG_XOR_cAn_B3_FuN_nO?}`

---

## Description

"Your friend told me you were wise, but I don't believe them. Can you prove me wrong?"

A crypto challenge focused on **XOR known plaintext attack**. The server XORs the flag with a random 5-character key and sends you the result as hex. Since we know the flag starts with `THM{`, we can recover the key and get both flags.

---

## Prerequisites

- Kali Linux
- TryHackMe VPN connected
- Tools: `python3`, `nc`

---

## Step 1: Read the Source Code (Task 1)

Download the source file from Task 1. Reading it reveals exactly how the encryption works:

```python
def setup(server, key):
    flag = 'THM{thisisafakeflag}'
    xored = ""
    for i in range(0, len(flag)):
        xored += chr(ord(flag[i]) ^ ord(key[i % len(key)]))
    hex_encoded = xored.encode().hex()
    return hex_encoded
```

**What we learn:**
- Key is exactly **5 characters** long, randomly chosen from `ascii_letters + digits`
- Each flag character is XORed with `key[i % 5]`
- Result is hex encoded and sent to us
- Send the correct key back → server gives Flag 2

---

## Step 2: Understand the Known Plaintext Attack

Since the flag always starts with `THM{`, we already know the first 4 characters of the plaintext. XOR has a special property:

```
ciphertext[i] = plaintext[i] ^ key[i % 5]
```

Rearranging:
```
key[i] = ciphertext[i] ^ plaintext[i]
```

So XORing the first 4 ciphertext bytes with `THM{` gives us 4 out of 5 key bytes. We then brute force the 5th byte through all valid characters.

---

## Step 3: Write the Solve Script

```bash
nano solve.py
```

Paste this:

```python
import socket
import string

s = socket.socket()
s.connect(('TARGET_IP', 1337))

data = s.recv(4096).decode()
print(data)

hex_encoded = data.split(': ')[1].strip()
raw = bytes.fromhex(hex_encoded)

# Known plaintext attack — flag starts with THM{
known = 'THM{'
key = ''
for i in range(4):
    key += chr(raw[i] ^ ord(known[i]))

# Brute force 5th key byte (ascii_letters + digits only, same as source)
charset = string.ascii_letters + string.digits
for c in charset:
    full_key = key + c
    decrypted = ''
    for i in range(len(raw)):
        decrypted += chr(raw[i] ^ ord(full_key[i % 5]))

    if decrypted.startswith('THM{') and decrypted.endswith('}'):
        print(f'Key: {full_key}')
        print(f'Flag 1: {decrypted}')

        s.sendall((full_key + '\n').encode())
        import time; time.sleep(1)
        flag2 = s.recv(4096).decode()
        print(flag2)
        break

s.close()
```

Save with **Ctrl+O → Enter → Ctrl+X**

---

## Step 4: Start the Machine and Run the Script

Click **Start Machine** in Task 2 on TryHackMe, replace `TARGET_IP` with your machine's IP, then run:

```bash
python3 solve.py
```

**Result:**
```
This XOR encoded text has flag 1: 2c1d3b083b49341a1d3f3d2d02323f0c61151828...
Key: xUvsK
Flag 1: THM{p1alntExtAtt4ckcAnr3alLyhUrty0urxOr}
What is the encryption key? Congrats! That is the correct key! Here is flag 2: THM{BrUt3_ForC1nG_XOR_cAn_B3_FuN_nO?}
```

✅ **FLAG 1: `THM{p1alntExtAtt4ckcAnr3alLyhUrty0urxOr}`**  
✅ **FLAG 2: `THM{BrUt3_ForC1nG_XOR_cAn_B3_FuN_nO?}`**

**Note:** The key is randomly generated every connection, so your key will be different each run — but the script handles this automatically.

---

## All Flags Summary

| Flag | Location | Value |
|------|----------|-------|
| Flag 1 | Decrypted from hex using recovered XOR key | `THM{p1alntExtAtt4ckcAnr3alLyhUrty0urxOr}` |
| Flag 2 | Returned by server after sending correct key | `THM{BrUt3_ForC1nG_XOR_cAn_B3_FuN_nO?}` |

---

## Attack Chain Summary

```
Read source code → understand XOR encryption with 5-char key
   ↓
Connect to server port 1337 → receive hex-encoded XOR'd flag
   ↓
Known plaintext attack: XOR ciphertext[0-3] with "THM{" → 4 key bytes
   ↓
Brute force 5th key byte through ascii_letters + digits
   ↓
Validate: decrypted starts with "THM{" and ends with "}"
   ↓
Send key to server → Flag 2 returned
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| `python3` | Connect to server, perform known plaintext attack, brute force key |
| `nc` | Manual connection to test server responses |

---

## Key Takeaways

1. **XOR is reversible with known plaintext** — if you know part of the plaintext, you can recover the key directly
2. **CTF flags have predictable prefixes** — `THM{`, `FLAG{`, `CTF{` are goldmines for known plaintext attacks
3. **Short XOR keys are brute forceable** — a 5-char key from a known charset has at most 62 possibilities for the unknown byte
4. **Read the source code first** — Task 1 existed for a reason; the source reveals the exact charset and key length
5. **XOR is not encryption** — using a short repeating key with predictable plaintext is completely broken
