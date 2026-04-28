# W1seGuy — TryHackMe Writeup

**Challenge:** W1seGuy  
**Category:** Cryptography  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/w1seguy](https://tryhackme.com/room/w1seguy)  
**Target OS:** N/A (Network / Crypto)  
**Writeup by:** zham

**Flags:**
- Flag 1: `THM{p1alntExtAtt4ckcAnr3alLyhUrty0urxOr}`
- Flag 2: `THM{BrUt3_ForC1nG_XOR_cAn_B3_FuN_nO?}`

---

## Description

"Your friend told me you were wise, but I don't believe them. Can you prove me wrong?"

A crypto challenge focused on XOR known plaintext attack. The server XORs the flag with a random 5-character key and sends you the result as hex. Since we know the flag starts with `THM{`, we can recover the key and get both flags.

---

## Prerequisites

- Kali Linux
- TryHackMe VPN connected
- Tools: `python3`, `nc`

---

## Background Knowledge (Read This First!)

### What is XOR?

XOR (exclusive OR) is a bitwise operation used in basic encryption. When you XOR two values together, the result can be reversed by XORing again with the same value. This is the core property that makes it useful — and breakable.

For example:

```
plaintext  XOR key = ciphertext
ciphertext XOR key = plaintext
```

The problem with XOR encryption is that if you know any part of the plaintext, you can recover the key directly from the ciphertext at the same positions. This is called a **known plaintext attack**.

### What is a Known Plaintext Attack?

A known plaintext attack works when you already know what part of the encrypted message says. In CTFs, flags almost always start with a known prefix like `THM{`, `FLAG{`, or `CTF{`. That prefix is our known plaintext.

Since:
```
ciphertext[i] = plaintext[i] ^ key[i % keylen]
```

We can rearrange to:
```
key[i] = ciphertext[i] ^ plaintext[i]
```

So XORing the first 4 bytes of the ciphertext with `THM{` gives us 4 out of 5 key bytes directly.

### What is Hex Encoding?

When the server sends the XOR'd flag, it is not sent as raw bytes — it is hex encoded first. Hex encoding converts each byte into two printable characters (0–9, a–f). For example, the byte `0x54` becomes the string `54`.

To decode hex in Python:

```python
raw = bytes.fromhex("54484d7b...")
```

### What is Brute Force?

Brute force means trying every possible value for something unknown until you find the one that works. Here, we already have 4 out of 5 key bytes from the known plaintext attack. The 5th byte is unknown, but the source code tells us the key only uses `ascii_letters + digits` — that is 62 possible characters. We loop through all 62 and check which one produces a valid flag.

---

## Step 1: Read the Source Code

I download the source file from Task 1 on TryHackMe. Reading it tells me exactly how the encryption works:

```python
def setup(server, key):
    flag = 'THM{thisisafakeflag}'
    xored = ""
    for i in range(0, len(flag)):
        xored += chr(ord(flag[i]) ^ ord(key[i % len(key)]))
    hex_encoded = xored.encode().hex()
    return hex_encoded
```

What I learn from this:
- The key is exactly 5 characters long
- The key is randomly generated from `ascii_letters + digits` (A–Z, a–z, 0–9)
- Each flag character is XORed with `key[i % 5]` — meaning the key repeats
- The result is hex encoded and sent to me
- If I send the correct key back to the server, it gives me Flag 2

---

## Step 2: Connect to the Server and Receive the Ciphertext

I start the machine from Task 2, note the IP, and connect with `nc` to see what the server sends:

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nc TARGET_IP 1337
This XOR encoded text has flag 1: 2c1d3b083b49341a1d3f3d2d02323f0c61151828...
```

The server sends back a hex string. That is the flag XOR'd with the random key.

---

## Step 3: Write the Solve Script

I create the script with nano:

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nano solve.py
```

I paste the following inside:

```python
import socket
import string

s = socket.socket()
s.connect(('TARGET_IP', 1337))

data = s.recv(4096).decode()
print(data)

hex_encoded = data.split(': ')[1].strip()
raw = bytes.fromhex(hex_encoded)

known = 'THM{'
key = ''
for i in range(4):
    key += chr(raw[i] ^ ord(known[i]))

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

I save with Ctrl+O, press Enter to confirm, then Ctrl+X to exit.

The script works like this:
1. Connect to the server and receive the hex-encoded ciphertext
2. XOR the first 4 bytes of the ciphertext with `THM{` to recover 4 key bytes
3. Loop through all 62 possible characters for the 5th byte
4. Decrypt the full ciphertext with each candidate key
5. Check if the result starts with `THM{` and ends with `}` — if yes, that is the key
6. Send the key to the server and receive Flag 2

---

## Step 4: Run the Script

I replace `TARGET_IP` with my machine's IP from TryHackMe, then run:

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 solve.py
This XOR encoded text has flag 1: 2c1d3b083b49341a1d3f3d2d02323f0c61151828...
Key: xUvsK
Flag 1: THM{p1alntExtAtt4ckcAnr3alLyhUrty0urxOr}
What is the encryption key? Congrats! That is the correct key! Here is flag 2: THM{BrUt3_ForC1nG_XOR_cAn_B3_FuN_nO?}
```

FLAG 1: `THM{p1alntExtAtt4ckcAnr3alLyhUrty0urxOr}`
FLAG 2: `THM{BrUt3_ForC1nG_XOR_cAn_B3_FuN_nO?}`

Note: The key is randomly generated every connection, so the key will be different each run — but the script handles this automatically.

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
   |
Connect to server port 1337 → receive hex-encoded XOR'd flag
   |
Known plaintext attack: XOR ciphertext[0-3] with "THM{" → 4 key bytes
   |
Brute force 5th key byte through ascii_letters + digits (62 candidates)
   |
Validate: decrypted starts with "THM{" and ends with "}"
   |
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

1. **XOR is reversible with known plaintext** — if you know part of the plaintext, you recover the key directly without any guessing
2. **CTF flags have predictable prefixes** — `THM{`, `FLAG{`, `CTF{` are goldmines for known plaintext attacks
3. **Short XOR keys are brute forceable** — a 5-char key from a known charset has at most 62 possibilities for the unknown byte
4. **Read the source code first** — Task 1 existed for a reason; the source reveals the exact charset and key length
5. **XOR is not encryption** — using a short repeating key with predictable plaintext is completely broken
