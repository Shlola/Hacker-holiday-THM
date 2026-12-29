# <span style="color:#ff69b4">Room 404</span>

**TryHackMe — Hacker Holiday, Day 2**

> “He booked the quiet room. It's not on the floor plan, not in the brochure, not on any door. But port `8080` is wide open, and the rooms it never lists are the ones worth finding.”

## <span style="color:#ff69b4">Welcome to the Byte Lotus</span>

The Wi-Fi is open, the app is free, and the concierge already knows your coffee order. As a guest, you begin by noticing the details: a room absent from the floor plan, packets leaving every night at the same hour, and a profile assembled from two breakfasts and a livestream.

The Byte Lotus guest-experience platform went live in a hurry, and the night-shift developer shipped more than the website.

<p align="center">
  <img src="./assets/media/image1.png" width="380" alt="Room 404 challenge banner">
</p>

## <span style="color:#ff69b4">Challenge overview</span>

This challenge revolves around the **Byte Lotus**, a rushed and over-engineered guest-experience platform. Hidden resources and overlooked development artifacts reveal more than the public website intends.

The goal of **Room 404** is to investigate a web service running on port `8080` and discover unlisted or sensitive components exposed to the public.

<p align="center">
  <img src="./assets/media/image2.png" width="800" alt="Byte Lotus website">
</p>

<p align="center">
  <img src="./assets/media/image3.png" width="800" alt="Web application evidence">
</p>

## <span style="color:#ff69b4">Initial enumeration</span>

My first thought while examining the website was that it did not have a login page. That does not mean credentials cannot exist elsewhere, so I started directory enumeration to understand how the application was built.

```bash
gobuster dir -u http://<TARGET_IP>:8080 -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt
```

Choosing the right wordlist can be tricky. I selected a common discovery list because it covers the basics without making the scan take all night.

### <span style="color:#ff69b4">Finding the exposed repository</span>

The results included a directory named `.git/HEAD`, with an HTTP `200` response. This meant the directory existed and could be accessed even though it was not visible through the website interface.

## <span style="color:#ff69b4">Dumping the repository</span>

To retrieve the contents of the `.git` directory, I used `git-dumper`, as suggested by the challenge instructions. The tool "dumped" the repository files into a local directory.

```bash
git-dumper http://<TARGET_IP>:8080/.git loot
```

<p align="center">
  <img src="./assets/media/image4.png" width="520" alt="Git repository contents discovered with git-dumper">
</p>

After dumping the repository, I inspected the output with `ls` to view its directories and files, including permissions and hidden entries.

```bash
cd loot
ls -lsa
```

At this point, I found the files I needed and printed their contents to the terminal, revealing the challenge flag.

<p align="center">
  <img src="./assets/media/image5.png" width="720" alt="Repository inspection and flag discovery">
</p>

<p align="center">
  <img src="./assets/media/image6.png" width="800" alt="Challenge flag evidence">
</p>

## <span style="color:#ff69b4">Why this is dangerous</span>

An exposed `.git` directory can contain:

- Full commit history
- Source code
- Configuration files
- Hardcoded secrets, API keys, passwords, and tokens
- Developer notes
- Unreleased features
- Sensitive internal logic

> <span style="color:#ff69b4"><strong>Critical impact:</strong></span> An attacker can reconstruct the entire project and use repository history to discover secrets or weaknesses that are no longer present in the current source.

In a real environment, this could expose:

- Database credentials
- Admin panels
- API endpoints
- Authentication logic
- Vulnerable code
- Deployment scripts

This is more than an information leak: it can become a **full source-code compromise**.

## <span style="color:#ff69b4">Attack path</span>

1. **Directory enumeration** — Tools such as Gobuster, Dirsearch, or FFUF identify `.git/` as an accessible path.
2. **Repository extraction** — Tools such as `git-dumper`, GitTools, or DVCS-Pillage download the entire repository.
3. **Source-code review** — Attackers search for:
   - Hardcoded secrets
   - Hidden routes
   - Debug endpoints
   - Vulnerable logic
   - Credentials in old commits
4. **Privilege escalation** — With internal knowledge, attackers can:
   - Bypass authentication
   - Exploit hidden features
   - Access admin areas
   - Inject malicious payloads
   - Pivot deeper into the environment

> <span style="color:#ff69b4"><strong>Severity:</strong></span> Exposing `.git` is commonly considered critical, with a CVSS score around **9.0–10.0**.

## <span style="color:#ff69b4">How to prevent this vulnerability</span>

### 1. Never deploy `.git` to production

Deployment should use:

- CI/CD pipelines
- Build artifacts
- Exported static files
- Containers

### 2. Block access at the web-server level

**Nginx**

```nginx
location ~ /\.git {
    deny all;
    return 404;
}
```

**Apache**

```apache
RedirectMatch 404 /\.git
```

### 3. Use `.gitignore` properly

Ensure sensitive files are not committed:

- `.env`
- `config.php`
- API keys
- Database credentials

### 4. Scan for exposed repositories

Use tools such as:

- **Gitrob**
- **TruffleHog**
- **Gitleaks**

These tools detect secrets in commits before deployment.

### 5. Perform regular security testing

Include:

- Directory enumeration
- Source-code reviews
- Automated secret scanning
- Penetration testing

### 6. Educate developers

Many exposures happen because developers:

- Deploy directly from their local machine
- Copy project folders without cleaning them
- Do not understand the risk of `.git` leaks

<p align="center">
  <span style="color:#ff69b4"><strong>Pink reminder:</strong> never ship your .git directory to production.</span>
</p>
