Room 404

Tryhackme Haker Holiday, day 2

He booked the quiet room. It's not on the floor plan, not in the
brochure, not on any door. But port 8080 is wide open, and the rooms it
never lists are the ones worth finding.

“He booked the quiet room. It's not on the floor plan, not in the
brochure, not on any door. But port 8080 is wide open, and the rooms it
never lists are the ones worth finding.

Welcome to the Byte Lotus, where the WiFi is open, the app is free, and
the concierge already knows your coffee order. You spend these first
days as a guest who simply notices things — a room that isn't on the
floor plan, packets that leave every night at the same hour, a profile
assembled from two breakfasts and a livestream.

The Byte Lotus guest-experience platform went live in a hurry, and the
night-shift developer shipped more than the website.”

<img src="./assets/media/image1.png"
style="width:2.38575in;height:0.90638in" />

This challenge revolves around the Byte Lotus — a rushed,
over‑engineered guest‑experience platform where hidden resources and
overlooked development artifacts reveal more than the website intends.
The goal of the Room 404 task was to investigate a web service running
on port 8080 and uncover any unlisted or sensitive components exposed to
the public.

<img src="./assets/media/image2.png"
style="width:6.26806in;height:3.79444in" />

<img src="./assets/media/image3.png"
style="width:6.26806in;height:2.86389in" />

My first thoughts about the website while examining it was there is no
login page, so there should be no credentials on the website source or
any directory it might have. So, I choose to start with Gobusters, to
understand better how this website is built.

Command used:

Gobuster dir -u <http://ip_adress:8080> -w
/user/share/wordlists/SecLists/Discovery/Web-Content/common.txt

Choosing the right wordlist can be tricky, but I just choose the list I
saw the most people for this kind of CTF’s. Which would cover the basics
but won’t take all night.

In the results, I found a directory named .git/HEAD, which got the
response 200. That mean’s that a directory of that name exists and even
though is not visible on the website itself, could be reached.

To get the content of the .git directory, I used a command called
git-dumper, as said in the instructions, I need to “dump” the
information and that command was perfect for this CTF.

It gave a list of directories, which some returned 404, which means that
it does not exist and some returned 200, which could indicate that there
is more to look for on this webpage. But it wasn’t what I was looking
for (loot is just a directory I made to dump the information into).

Git-dumper <http://ip_adress:8080/.git> loot

<img src="./assets/media/image4.png"
style="width:3.20278in;height:2.96181in" />

After dumping the content of the .git directory to a file, I looked at
what was stored in it, and used the command ls -lsa in order to see
everything in the directory, including permission required to actually
open the files.

At this point, I found the files I needed, and printed out to the
terminal, discovering the flag.

<img src="./assets/media/image5.png"
style="width:4.44854in;height:1.31268in" />

<img src="./assets/media/image6.png"
style="width:6.26806in;height:1.98542in" />

**Why This Is Dangerous**

The .git directory contains:

- Full commit history

- Source code

- Configuration files

- Hardcoded secrets (API keys, passwords, tokens)

- Developer notes

- Unreleased features

- Sensitive internal logic

By accessing this directory, an attacker can reconstruct the entire
project. In your case, using git-dumper allowed you to retrieve the
repository and ultimately discover the challenge flag:

“After dumping the content of the .git directory to a file… I found the
files I needed… discovering the flag.”

In a real environment, this could expose:

- Database credentials

- Admin panels

- API endpoints

- Authentication logic

- Vulnerable code

- Deployment scripts

This is not just an information leak — it is a **full source code
compromise**.

1.  **Directory Enumeration** Tools like Gobuster, Dirsearch, or FFUF
    identify .git/ as an accessible directory.

2.  **Repository Extraction** Tools such as:

    - git-dumper

    - GitTools

    - DVCS-Pillage download the entire repository.

3.  **Source Code Review** Attackers search for:

    - Hardcoded secrets

    - Hidden routes

    - Debug endpoints

    - Vulnerable logic

    - Credentials in old commits

4.  **Privilege Escalation / Full Compromise** With internal knowledge,
    attackers can:

    - Bypass authentication

    - Exploit hidden features

    - Access admin areas

    - Inject malicious payloads

    - Pivot deeper into the system

This is why exposing .git is considered a **critical vulnerability (CVSS
9.0–10.0)**.

**🛡️ How to Prevent This Vulnerability**

**1. Never Deploy .git to Production**

The .git directory should **never** be present on a public-facing
server. Deployment should use:

- CI/CD pipelines

- Build artifacts

- Exported static files

- Containers

**2. Block Access at the Web Server Level**

If .git must exist (rare cases), block it:

**Nginx:**

Code

location \~ /\\.git {

deny all;

return 404;

}

**Apache:**

Code

RedirectMatch 404 /\\.git

**3. Use .gitignore Properly**

Ensure sensitive files are not committed:

- .env

- config.php

- API keys

- Database credentials

**4. Scan for Exposed Git Repositories**

Use tools like:

- gitrob

- trufflehog

- gitleaks

These detect secrets in commits before deployment.

**5. Perform Regular Security Testing**

Include:

- Directory enumeration

- Source code reviews

- Automated scanning

- Penetration testing

**6. Educate Developers**

Many exposures happen because developers:

- Deploy directly from their local machine

- Copy project folders without cleaning them

- Don’t understand the risk of .git leaks

Training prevents these mistakes.
