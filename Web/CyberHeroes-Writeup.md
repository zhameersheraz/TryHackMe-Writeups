# CyberHeroes — TryHackMe Writeup

**Challenge:** CyberHeroes  
**Category:** Web  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/cyberheroes](https://tryhackme.com/room/cyberheroes)  
**Target OS:** Linux  
**Solver:** zham  

**Flag:** `flag{edb0be532c540b1a150c3a7e85d2466e}`

---

## Description

> "Want to be a part of the elite club of CyberHeroes? Prove your merit by finding a way to log in!"

A web challenge where you must bypass a login page to join the elite CyberHeroes club. The vulnerability lies in client-side authentication — the credentials are hardcoded directly in the page's JavaScript source code.

---

## Prerequisites

- TryHackMe AttackBox or Kali Linux with VPN connected
- A browser with View Page Source capability

---

## Step 1: Start the Machine

From the TryHackMe room page, click **Start Machine** and wait for the IP to be assigned. Navigate to the target in your browser:
```
http://10.49.142.84
```

You are greeted with the CyberHeroes homepage. The sidebar shows three pages: **Home**, **About**, and **Login**.

---

## Step 2: Explore the Site

Navigate to the **About** page. It gives us a hint:

> "Find the vuln on our login page and login to join us."

This confirms the vulnerability is on the login page itself. Navigate to:
```
http://10.49.142.84/login.html
```

You are presented with a standard login form asking for a username and password.

---

## Step 3: View the Page Source

Press **Ctrl+U** to view the page source of `login.html`. Scroll down to the `<script>` section and find the `authenticate()` function:
```javascript
function authenticate() {
  a = document.getElementById('uname')
  b = document.getElementById('pass')
  const RevereString = str => [...str].reverse().join('');
  if (a.value=="h3ck3rBoi" & b.value==RevereString("54321@terceSrepuS")) {
    ...
  }
}
```

**What we found:**
- The authentication is done entirely **client-side** in JavaScript — no server validation
- The username is hardcoded in plaintext: `h3ck3rBoi`
- The password is hardcoded but **reversed**: `RevereString("54321@terceSrepuS")`

---

## Step 4: Decode the Password

The `RevereString` function reverses a string character by character:
```
"54321@terceSrepuS" reversed = "SuperSecret@12345"
```

✅ **Credentials found:**
- Username: `h3ck3rBoi`
- Password: `SuperSecret@12345`

---

## Step 5: Login and Get the Flag

Enter the credentials on the login page:

- **Username:** `h3ck3rBoi`
- **Password:** `SuperSecret@12345`

Click **LOGIN**.

**Result:**
```
Congrats Hacker, you made it !! Go ahead and nail other challenges as well :D
flag{edb0be532c540b1a150c3a7e85d2466e}
```

✅ **Flag: `flag{edb0be532c540b1a150c3a7e85d2466e}`**

---

## All Flags Summary

| Flag | Location | Value |
|------|----------|-------|
| Flag | Login page after authentication | `flag{edb0be532c540b1a150c3a7e85d2466e}` |

---

## Attack Chain Summary
```
Navigate to http://10.49.142.84
        ↓
About page → hint: "find the vuln on our login page"
        ↓
Navigate to login.html
        ↓
Ctrl+U → View Page Source → find authenticate() function
        ↓
Username hardcoded: h3ck3rBoi
Password reversed: RevereString("54321@terceSrepuS") = SuperSecret@12345
        ↓
Login → flag{edb0be532c540b1a150c3a7e85d2466e}
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Browser | Navigate the web app and view page source |
| Brain 🧠 | Reverse the password string manually |

---

## Key Takeaways

1. **Never trust client-side authentication** — any logic done in JavaScript is visible to anyone who views the page source
2. **Always check Ctrl+U** — hardcoded credentials in JavaScript are one of the most common beginner mistakes in web development
3. **Obfuscation is not security** — reversing a string is not encryption; it provides zero real protection
4. **Read the hints** — the About page explicitly said the vulnerability was on the login page
5. **Client-side vs server-side** — authentication must always be validated on the server, never in the browser
