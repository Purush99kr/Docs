# NPM Vulnerability Audit Guide

**Version:** 1.0
**Purpose:** Complete workflow for identifying, analyzing, and fixing vulnerabilities in Node.js projects.

---

# Table of Contents

1. Introduction
2. Understanding npm Audit
3. Basic Audit Workflow
4. Commands to Identify Vulnerabilities
5. Commands to Find Exact Vulnerable Packages
6. Understanding Audit Output
7. Fixing Vulnerabilities
8. Advanced Vulnerability Analysis
9. Third Party Security Tools
10. CI/CD Integration
11. Best Practices
12. Example Investigation Workflow

---

# 1. Introduction

Whenever you execute:

```bash
npm install
```

or

```bash
npm i
```

npm automatically checks your dependency tree against the npm Security Advisory Database.

Example output:

```
added 362 packages

4 vulnerabilities
  2 low
  1 moderate
  1 high

Run:
npm audit
```

This only tells you that vulnerabilities exist.

It does NOT tell:

- Which package
- Which version
- Dependency chain
- CVE
- Severity
- Patched version
- Recommended fix

For that, use `npm audit`.

---

# 2. Basic Audit Workflow

```
npm install
      │
      ▼
npm audit
      │
      ▼
Find vulnerable package
      │
      ▼
Identify dependency path
      │
      ▼
Find patched version
      │
      ▼
Update dependency
      │
      ▼
Re-run audit
      │
      ▼
0 vulnerabilities
```

---

# 3. Commands to Identify Vulnerabilities

## Show complete audit report

```bash
npm audit
```

Shows

- Vulnerable package
- Severity
- CVE
- Advisory
- Dependency path
- Fix availability

---

## Show JSON report

```bash
npm audit --json
```

Useful for:

- Parsing
- CI/CD
- Automation
- Reports

---

## Save report

```bash
npm audit --json > audit-report.json
```

---

## Open report in VS Code

```bash
code audit-report.json
```

---

# 4. Commands to Find Exact Vulnerable Packages

## Show dependency tree

```bash
npm ls
```

---

## Show package tree

Example:

```bash
npm ls lodash
```

Output:

```
project
└── webpack
    └── lodash@4.17.20
```

---

## Find why a package exists

```bash
npm explain lodash
```

or

```bash
npm why lodash
```

Shows

- Which dependency installed it
- Why it exists

---

## List outdated packages

```bash
npm outdated
```

Example

```
Package     Current   Wanted   Latest

react       18.2.0    18.2.0   19.0.1
vite         5.1.0     5.2.1    7.0.0
```

---

## Show package information

```bash
npm view express
```

---

Specific version

```bash
npm view express versions
```

---

Show latest version

```bash
npm show express version
```

---

Show all published versions

```bash
npm view express versions --json
```

---

# 5. Understanding npm audit Output

Example

```
lodash <=4.17.20

Severity: High

Command Injection

Patched in:
4.17.21

Dependency:

webpack
└── lodash
```

Meaning

| Field     | Description        |
| --------- | ------------------ |
| Package   | lodash             |
| Installed | <=4.17.20          |
| Severity  | High               |
| Issue     | Command Injection  |
| Fix       | Upgrade to 4.17.21 |
| Parent    | webpack            |

---

# 6. Fixing Vulnerabilities

## Automatic safe fix

```bash
npm audit fix
```

Only updates compatible versions.

---

## Force fix

```bash
npm audit fix --force
```

Can introduce

- Breaking changes
- Major version upgrades

Use carefully.

---

## Manual upgrade

Example

```bash
npm install lodash@latest
```

---

## Update package.json

```bash
npm update
```

---

## Clean installation

Delete

```
node_modules
package-lock.json
```

Then

```bash
npm install
```

---

## Verify

```bash
npm audit
```

---

# 7. Inspect Dependency Tree

Find package

```bash
npm ls minimist
```

Example

```
project

webpack

loader-utils

minimist
```

Meaning

```
Your project

↓

webpack

↓

loader-utils

↓

minimist
```

You don't directly install minimist.

webpack depends on it.

---

# 8. Advanced Vulnerability Analysis

## Dry run update

```bash
npm update --dry-run
```

---

## Check peer dependency issues

```bash
npm ls
```

---

## Verify package integrity

```bash
npm doctor
```

---

## Verify cache

```bash
npm cache verify
```

---

## Rebuild dependencies

```bash
npm rebuild
```

---

# 9. Third Party Security Tools

## 1. npm audit

Built-in

Pros

- Free
- Easy
- Uses npm advisory database

---

## 2. Snyk

Website

https://snyk.io

Install

```bash
npm install -g snyk
```

Login

```bash
snyk auth
```

Test

```bash
snyk test
```

Monitor

```bash
snyk monitor
```

Advantages

- Better explanations
- CVE links
- Dependency graph
- GitHub integration

---

## 3. OSV Scanner (Google)

https://osv.dev

Install

```bash
brew install osv-scanner
```

or

```bash
go install github.com/google/osv-scanner/cmd/osv-scanner@latest
```

Run

```bash
osv-scanner .
```

---

## 4. Trivy

Excellent for

- Docker
- Node
- Containers
- Images
- Kubernetes

Install

https://aquasecurity.github.io/trivy

Run

```bash
trivy fs .
```

---

## 5. Dependency Check (OWASP)

Website

https://owasp.org/www-project-dependency-check/

Supports

- Node
- Java
- .NET
- Python

---

## 6. Socket.dev

https://socket.dev

Detects

- Malware
- Suspicious packages
- Supply chain attacks

---

# 10. CI/CD Security

Run audit automatically

GitHub Actions

```yaml
- name: Install

  run: npm install

- name: Audit

  run: npm audit

- name: Build

  run: npm run build
```

Fail build if High vulnerability exists.

---

# 11. Best Practices

✅ Always commit package-lock.json

✅ Keep dependencies updated

```bash
npm outdated
```

weekly.

---

Run

```bash
npm audit
```

before every release.

---

Avoid

```bash
npm audit fix --force
```

in production without testing.

---

Prefer

```bash
npm audit fix
```

first.

---

Use Dependabot or Renovate Bot for automatic dependency updates.

---

Review changelogs before major upgrades.

---

Regularly remove unused dependencies.

```bash
npm prune
```

---

# 12. Example Investigation Workflow

Suppose

```
npm install

↓

4 vulnerabilities
```

Step 1

```bash
npm audit
```

↓

Find

```
lodash
```

↓

Step 2

```bash
npm ls lodash
```

↓

Find parent package

```
webpack
```

↓

Step 3

```bash
npm explain lodash
```

↓

Determine why installed

↓

Step 4

Check latest version

```bash
npm view lodash version
```

↓

Step 5

Update

```bash
npm install lodash@latest
```

↓

Step 6

Verify

```bash
npm audit
```

↓

If clean

```
found 0 vulnerabilities
```

Project is secure.

---

# Quick Command Cheat Sheet

| Purpose                | Command                              |
| ---------------------- | ------------------------------------ |
| Install packages       | `npm install`                        |
| Audit vulnerabilities  | `npm audit`                          |
| JSON report            | `npm audit --json`                   |
| Save report            | `npm audit --json > audit.json`      |
| Safe fixes             | `npm audit fix`                      |
| Force fixes            | `npm audit fix --force`              |
| List dependency tree   | `npm ls`                             |
| Find package source    | `npm explain <package>`              |
| List outdated packages | `npm outdated`                       |
| Package info           | `npm view <package>`                 |
| Latest version         | `npm show <package> version`         |
| All versions           | `npm view <package> versions --json` |
| Verify npm environment | `npm doctor`                         |
| Verify cache           | `npm cache verify`                   |
| Rebuild modules        | `npm rebuild`                        |
| Remove unused packages | `npm prune`                          |
| Dry-run updates        | `npm update --dry-run`               |

---

# Recommended Security Workflow

```text
npm install
      │
      ▼
npm audit
      │
      ▼
npm audit --json
      │
      ▼
npm explain <package>
      │
      ▼
npm ls <package>
      │
      ▼
npm outdated
      │
      ▼
npm audit fix
      │
      ▼
npm update
      │
      ▼
npm audit
      │
      ▼
Run Snyk / Trivy / OSV Scanner
      │
      ▼
Commit & Deploy
```

---

**Note:** Vulnerabilities may exist in **transitive dependencies** (packages required by your direct dependencies). In such cases, updating the parent package is often the correct fix rather than installing the vulnerable package directly.
