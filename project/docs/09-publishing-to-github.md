# 09 — Publishing This Project to GitHub

Exact, copy-pasteable steps to get this repo onto GitHub cleanly and professionally.

## 1. One-Time Setup (skip if already done on your machine)

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## 2. Create the Repository on GitHub

1. Go to [github.com/new](https://github.com/new)
2. **Repository name:** `breachrange-ad-detection-lab` (or your preferred name — keep it lowercase with hyphens)
3. **Description:** `A self-built Active Directory lab simulating real attacks (brute-force, MITRE ATT&CK via Atomic Red Team) and detecting them with Splunk + Sysmon.`
4. Visibility: **Public** (so it's visible in your portfolio)
5. **Do NOT** initialize with a README, `.gitignore`, or license — you already have all three locally, and initializing remotely will cause a conflict when you push.
6. Click **Create repository**.

## 3. Initialize and Push the Local Project

From inside your project folder (the one containing `README.md`, `docs/`, `configs/`, `screenshots/`):

```bash
cd /path/to/breachrange-ad-detection-lab

# Initialize git
git init

# Stage everything
git add .

# Review what's about to be committed — make sure no real passwords,
# license keys, or internal-only info are in here (see Step 5 below)
git status

# First commit
git commit -m "Initial commit: AD attack simulation & Splunk detection lab documentation"

# Rename the default branch to main (if not already)
git branch -M main

# Link to the GitHub repo you just created
git remote add origin https://github.com/<your-username>/breachrange-ad-detection-lab.git

# Push
git push -u origin main
```

## 4. Adding Screenshots Later

As you capture screenshots (see `screenshots/README.md` for the convention):

```bash
# Copy new screenshots into the screenshots/ folder, matching the structure, then:
git add screenshots/
git commit -m "Add screenshots for Splunk setup and brute-force detection"
git push
```

## 5. Before You Push — Sanitization Checklist

Double-check the following before your **first** push (and any time you add new files):

- [ ] No real passwords, hashes, or private keys anywhere (including inside screenshots — crop out password fields if they were ever visible on-screen during capture)
- [ ] No real external/public IP addresses, VPN configs, or anything tied to a non-lab network
- [ ] No Splunk license files or Windows product keys
- [ ] Large binary installers (`.deb`, `.msi`, `.iso`, VM disk files) are **not** committed — link to the official download pages instead (already excluded via `.gitignore`)
- [ ] The `rockyou.txt` wordlist itself is not committed (it's public and large — reference it by name/path instead; already excluded via `.gitignore`)

## 6. Polishing the Repo for Portfolio Visibility

1. **Add topics** (GitHub repo page → ⚙️ next to "About"): `active-directory`, `splunk`, `siem`, `sysmon`, `mitre-attack`, `atomic-red-team`, `detection-engineering`, `cybersecurity`, `homelab`
2. **Pin this repo** on your GitHub profile (Profile → Customize your pins) so it's one of the first things visitors see.
3. **Add a repo description and website link** (if you write a blog post about it later) in the "About" section.
4. Consider adding a **social preview image** (Settings → General → Social preview) — a screenshot of your Splunk dashboard or architecture diagram works well here.
5. If you want a quick view without cloning, GitHub automatically renders `README.md` on the repo's main page, including the Mermaid diagram — no extra setup needed.

## 7. Suggested Commit History (if you want a clean, readable log)

Rather than one giant commit, you can structure your history to mirror the project stages — useful if you want your commit log itself to read as a narrative of the build:

```bash
git add README.md docs/01-architecture.md docs/02-lab-setup.md
git commit -m "docs: lab architecture and VM provisioning"

git add docs/03-splunk-deployment.md configs/
git commit -m "docs: Splunk, Universal Forwarder, and Sysmon deployment"

git add docs/04-active-directory-setup.md
git commit -m "docs: Active Directory forest, OUs, and domain join"

git add docs/05-attack-simulation-bruteforce.md
git commit -m "docs: RDP brute-force simulation (T1110 / T1021.001)"

git add docs/06-atomic-red-team-mitre-mapping.md
git commit -m "docs: Atomic Red Team execution and MITRE ATT&CK mapping"

git add docs/07-detection-queries-spl.md
git commit -m "docs: SPL detection queries for all attack stages"

git add docs/08-lessons-learned-and-next-steps.md docs/09-publishing-to-github.md
git commit -m "docs: lessons learned, roadmap, and GitHub publishing guide"

git add LICENSE .gitignore
git commit -m "chore: add MIT license and gitignore"

git push -u origin main
```
