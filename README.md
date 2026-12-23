# ForestDelta

**An Active Directory security audit tool for Windows.** ForestDelta reads your domain and tells you who could take it over, what to fix first and, at the next audit, whether the fix worked. It never changes anything in the directory.

> **Coming soon.** There is no version to download yet. Follow this repository (**Watch > Custom > Releases**) to get a notification when it is out.

[Website](https://forestdelta.com) · [Example report](https://forestdelta.com/example) · [All the features](https://forestdelta.com/features) · [Guide](https://forestdelta.com/guide)

[![Example report of an invented domain: risk score, categories and findings](https://forestdelta.com/img/report-overview.png)](https://forestdelta.com/example)

## What you get

- **A risk score** from 0 to 100, a maturity level, and the five actions that remove the most risk.
- **Attack paths to Tier 0**: groups, owners, permissions and GPOs, followed step by step up to the domain admins.
- **Checks on Kerberos, admin accounts, Group Policy, passwords and certificate services**, each with its reason and how to fix it.
- **ANSSI control points and MITRE ATT&CK** beside your findings.
- **A comparison of two audits**: what is fixed, what is new, what is still there.
- **An optional Entra ID audit** through a read-only app.

The report is one HTML file that opens offline. It stays on your computer unless you choose to send it.

## What you need

A 64-bit Windows computer and any account of the domain. `ForestDelta.exe` is a single file: nothing to install.

## Free and Pro

The Active Directory audit is free for non-commercial use, your own company included. Pro is for paid work and adds a few features, such as scheduled audits and several domains in one report. [Compare Free and Pro](https://forestdelta.com/editions)

## Questions and problems

Write to contact@forestdelta.com, or open an issue here. Never put a real report, a domain name or an account name in an issue: everyone can read it. For a security vulnerability, follow the [security policy](https://forestdelta.com/security).

## About this repository

It holds the releases and their notes. The source code of ForestDelta is not published. Use ForestDelta only on directories you own or are authorised to assess. [Licence](https://forestdelta.com/licence)
