# CyberHeroes — TryHackMe Writeup

**Challenge:** CyberHeroes  
**Category:** Web  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** tryhackme.com/room/cyberheroes  
**Target OS:** Linux  
**Writeup by:** zham  
**Tags:** web  

---

## Description

“Want to be a part of the elite club of CyberHeroes? Prove your merit by finding a way to log in!”

A web challenge where you must bypass a login page to join the elite CyberHeroes club. The vulnerability lies in client-side authentication — the credentials are hardcoded directly in the page’s JavaScript source code.

## Prerequisites

- TryHackMe AttackBox or Kali Linux with VPN connected
- A browser with View Page Source capability

## All Flags Summary

| Flag | Location | Value |
|---|---|---|
| Flag | Login page after authentication | flag{edb0be532c540b1a150c3a7e85d2466e} |

## Attack Chain Summary

```bash
Navigate to http://10.49.142.84
   |
About page -> hint: "find the vuln on our login page"
   |
Navigate to login.html
   |
Ctrl+U -> View Page Source -> find authenticate() function
   |
Username hardcoded: h3ck3rBoi
Password reversed: RevereString("54321@terceSrepuS") = SuperSecret@12345
   |
Login -> flag{edb0be532c540b1a150c3a7e85d2466e}
```

## Tools Used

| Tool | Purpose |
|---|---|
| Browser | Navigate the web app and view page source |

## Key Takeaways

- **Never trust client-side authentication** — any logic done in JavaScript is visible to anyone who views the page source
- **Always check Ctrl+U** — hardcoded credentials in JavaScript are one of the most common beginner mistakes in web development
- **Obfuscation is not security** — reversing a string is not encryption, it provides zero real protection
- **Read the hints** — the About page explicitly said the vulnerability was on the login page
- **Client-side vs server-side** — authentication must always be validated on the server, never in the browser

## Step 1: Start the Machine

I click **Start Machine** from the TryHackMe room page and wait for the IP to be assigned. I navigate to the target in my browser.

```bash
http://10.49.142.84
```

I am greeted with the CyberHeroes homepage. The sidebar shows three pages: **Home**, **About**, and **Login**.

## Step 2: Explore the Site

I navigate to the **About** page. It gives a hint:

> “Find the vuln on our login page and login to join us.”

This tells me the vulnerability is on the login page itself. I navigate to it.

```bash
http://10.49.142.84/login.html
```

I am presented with a standard login form asking for a username and password.

## Step 3: View the Page Source

I press **Ctrl+U** to view the page source of login.html. I scroll down to the <script> section and find the authenticate() function.

```bash
function authenticate() {
  a = document.getElementById('uname')
  b = document.getElementById('pass')
  const RevereString = str => [...str].reverse().join('');
  if (a.value=="h3ck3rBoi" & b.value==RevereString("54321@terceSrepuS")) {
    ...
  }
}
```

What I find: - The authentication is done entirely **client-side** in JavaScript — there is no server validation - The username is hardcoded in plaintext: h3ck3rBoi - The password is hardcoded but **reversed**: RevereString("54321@terceSrepuS")

## Step 4: Decode the Password

The RevereString function reverses a string character by character. I reverse it manually in my head.

```bash
"54321@terceSrepuS" reversed = "SuperSecret@12345"
```

**Credentials found:** - Username: h3ck3rBoi - Password: SuperSecret@12345

## Step 5: Login and Get the Flag

I enter the credentials on the login page and click **LOGIN**.

```bash
Congrats Hacker, you made it !! Go ahead and nail other challenges as well :D
flag{edb0be532c540b1a150c3a7e85d2466e}
```

**Flag:****flag{edb0be****532c540b1a150c3a7e85d2466e}**
