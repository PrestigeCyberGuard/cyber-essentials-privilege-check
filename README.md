# Cyber Essentials — Privileged Account Check

A free, beginner-friendly set of scripts to check whether your Windows 
account is running with elevated (admin) privileges.

This is part of the **Prestige Cyber Guard** Cyber Essentials compliance 
series — practical tools to help UK businesses audit their security 
posture before assessment.

---

## Why this matters

Cyber Essentials requires that admin accounts are only used for admin 
tasks — not day-to-day work like email and browsing. Running with 
unnecessary elevated privileges means any malware you accidentally 
encounter inherits those admin rights, causing far greater damage.

This is assessed under the **User Access Control** control — one of 
the five core Cyber Essentials requirements.

---

## How to run

### PowerShell (recommended)

```powershell
$identity = [Security.Principal.WindowsIdentity]::GetCurrent()
$principal = [Security.Principal.WindowsPrincipal]$identity

if ($principal.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    Write-Host "Running as Administrator (elevated)" -ForegroundColor Green
} else {
    Write-Host "NOT running as Administrator" -ForegroundColor Yellow
}
```

### Command Prompt (one-liner)

```cmd
net session >nul 2>&1 && echo Elevated (Administrator) || echo NOT elevated
```

### Python

```python
import ctypes, sys

def is_admin():
    try:
        return ctypes.windll.shell32.IsUserAnAdmin()
    except Exception:
        return False

if is_admin():
    print("Running as Administrator (elevated)")
else:
    print("NOT running as Administrator")
    print("Re-run this script as Administrator to get elevated access.")
```

---

## What the results mean

| Result | Meaning |
|---|---|
| ✅ NOT elevated | Good — running as a standard user as Cyber Essentials requires |
| ⚠️ Elevated | Review needed — should this account need admin rights for daily use? |

---

## Full guide

Read the full blog post with step-by-step instructions and Cyber 
Essentials context:

👉 https://www.prestigecyberguard.co.uk/blog/is-your-windows-account-running-with-more-power-than-it-should-be

---

## About Prestige Cyber Guard

We help UK businesses achieve and maintain Cyber Essentials 
certification — making cybersecurity clear, practical, and affordable.

🌐 [prestigecyberguard.co.uk](https://www.prestigecyberguard.co.uk)  
📧 hello@prestigecyberguard.co.uk

---

## Part of a series

| Script | Control | Status |
|---|---|---|
| Privileged account check | User Access Control | ✅ This repo |
| Malware protection check | Malware Protection | ✅ [View repo](https://github.com/PrestigeCyberGuard/cyber-essentials-malware-check.ps1) |
| Firewall check | Firewalls | 🔜 Coming soon |
| Secure configuration check | Secure Configuration | 🔜 Coming soon |
| Security update check | Patch Management | 🔜 Coming soon |
