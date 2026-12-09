# WinGuard Windows Hardening Toolkit

## Overview
WinGuard is a PowerShell security auditing and hardening tool developed for IS2083 Advanced Scripting, Lab 2.

## Features
- 10 Microsoft Security Baseline controls
- 5 advanced security controls
- Automated security auditing and remediation
- System Restore Point creation
- Before-and-after security scoring
- Automated security report generation

## Usage
Run Windows PowerShell as Administrator.

Audit mode:
`.\Harden-Windows.ps1`

Apply mode:
`.\Harden-Windows.ps1 -Mode Apply`

## Results
- Before hardening: 53/100
- After hardening: 93/100
- Baseline controls passed: 10/10
- Advanced controls passed: 4/5
- Security rating: STRONG

BitLocker remains an audit-only control. LSA protection requires a restart to take effect.

## Author
Solomon Frazier
