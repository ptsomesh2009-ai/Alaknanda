# ALAKNANDA v1.4.2

**A Chromium-based safe browsing interface with an integrated website security audit terminal.**

Developed by **Somesh Nova Studios**.

[![Version](https://img.shields.io/badge/version-1.4.2-blue)](https://github.com/ptsomesh2009-ai/Alaknanda/releases)
[![Platform](https://img.shields.io/badge/platform-Windows-0078D4)](https://www.microsoft.com/windows)
[![Engine](https://img.shields.io/badge/engine-Chromium%20%2F%20WebView2-4285F4)](https://learn.microsoft.com/microsoft-edge/webview2/)

ALAKNANDA is a Windows desktop application that combines a Chromium-based browsing interface with built-in website safety checks and a multi-level security audit terminal. Version 1.4.2 adds the Security Audit Terminal for examining several common website security configurations.

> **Important:** ALAKNANDA's checks are indicators, not a guarantee that a website is safe. A clean audit does not prove that a site is trustworthy, and a warning does not by itself prove malicious intent. Use independent security tools and your own judgement for important decisions.

## Contents

- [Overview](#overview)
- [Features](#features)
- [Security Audit Terminal](#security-audit-terminal)
- [Threat blocking](#threat-blocking)
- [Requirements](#requirements)
- [Download and installation](#download-and-installation)
- [Running the application](#running-the-application)
- [Audit workflow](#audit-workflow)
- [Application files](#application-files)
- [Data and privacy considerations](#data-and-privacy-considerations)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Version information](#version-information)
- [Credits](#credits)
- [Disclaimer](#disclaimer)

## Overview

ALAKNANDA is designed to provide a single desktop interface for everyday web browsing and basic website security inspection.

The application includes:

- A Chromium embedded browsing engine using Microsoft Edge WebView2.
- A safe-browsing interface with URL screening and threat-blocking messages.
- A Security Audit Terminal with five selectable audit levels.
- Checks for connection protocol, SSL/TLS certificate status, HTTP response security headers, cookie attributes, redirects, and suspicious URL patterns.
- A security audit summary that can include a score.

## Features

### Chromium-based browsing

ALAKNANDA uses the Chromium-based Microsoft Edge WebView2 runtime to display websites inside the desktop application.

### Safe-browsing checks

The application contains URL threat-screening logic and can display a blocking page when a link is identified as unsafe by its built-in checks.

### Security Audit Terminal

The integrated audit terminal offers five levels of website inspection, from basic connection checks through a deeper set of redirect and URL-content checks.

### Audit findings and recommendations

The audit output can report findings using statuses such as **PASS**, **INFO**, **WARN**, **FAIL**, and **CRITICAL**, with suggested remediation for supported checks.

## Security Audit Terminal

The audit terminal is organized into five levels.

| Level | Audit area | What it examines |
|---|---|---|
| 1 | Basic Connection Check | Whether the site uses HTTP or HTTPS and basic protocol information. |
| 2 | SSL/TLS Certificate Audit | Certificate validity and available certificate details. |
| 3 | HTTP Security Headers | Selected response headers and possible technology disclosure. |
| 4 | Cookie Security Analysis | Cookie attributes including `Secure`, `HttpOnly`, and `SameSite`. |
| 5 | Full Deep Audit | Redirect behaviour and URL checks against built-in suspicious-pattern indicators. |

### Level 1 — Basic Connection Check

Checks whether the target uses an encrypted HTTPS connection or unencrypted HTTP. An HTTP-only connection may expose traffic to interception or modification.

### Level 2 — SSL/TLS Certificate Audit

Examines available SSL/TLS certificate information and can identify conditions such as an expired certificate or unavailable certificate details.

A valid certificate helps authenticate the connection to a domain and encrypt traffic. It does **not** establish that the website itself is honest or harmless.

### Level 3 — HTTP Security Headers

Inspects selected HTTP response headers. The audit includes checks related to:

- `Strict-Transport-Security` (HSTS)
- Server header disclosure
- `X-Powered-By` disclosure
- Other available security-header information

The presence or absence of a particular header should be interpreted in the context of the website and its application.

### Level 4 — Cookie Security Analysis

Examines cookies made available to the audit and checks for important attributes:

- **Secure** — restricts cookie transmission to secure connections.
- **HttpOnly** — prevents ordinary page JavaScript from reading the cookie.
- **SameSite** — controls when cookies are sent with cross-site requests.

Not every website needs to set cookies. The audit may report that no cookies were found.

### Level 5 — Full Deep Audit

Performs additional checks that include:

- HTTP-to-HTTPS redirect behaviour.
- Potential HTTPS-to-HTTP downgrade redirects.
- URL matching against ALAKNANDA's built-in suspicious keyword/pattern indicators.
- A consolidated security audit summary and score.

A pattern match is a reason to investigate a URL, not definitive proof that it is malicious.

## Threat blocking

When a URL is identified by ALAKNANDA's screening logic as unsafe, the application can show a security-block page instead of proceeding normally.

The block page communicates that the link was blocked because it matched malware-, phishing-, or scam-related indicators.

Threat detection can produce both false positives and false negatives. Do not treat the block system as a replacement for endpoint protection, browser updates, or careful link verification.

## Requirements

- **Operating system:** Windows 10 or Windows 11.
- **Architecture:** 64-bit Windows.
- **Browser runtime:** Microsoft Edge WebView2 Runtime.
- **Network:** Internet access is required for browsing and online website audits.

If WebView2 is not installed or is damaged, install or repair the Microsoft Edge WebView2 Runtime from Microsoft's official documentation:

https://learn.microsoft.com/microsoft-edge/webview2/

## Download and installation

1. Open the [GitHub Releases](https://github.com/ptsomesh2009-ai/Alaknanda/releases) page.
2. Download the ALAKNANDA v1.4.2 ZIP package.
3. Extract the ZIP archive to a folder.
4. Keep the application executable and its accompanying DLL in the same folder.
5. Confirm that the WebView2 Runtime is installed.
6. Run `Alaknanda_v1.4.2.exe`.

Only download releases from the project's official repository. If Windows displays a security warning, verify the download source before deciding whether to run it.

## Running the application

After extraction, launch:

`Alaknanda_v1.4.2.exe`

The application opens the ALAKNANDA browsing interface. Use the available browser controls to visit websites. Open the Security Audit Terminal to enter a website address and select an audit level.

For an audit, enter a complete URL where possible, including its scheme (for example, `https://example.com`), then run the desired audit level. Wait for an active audit to finish before starting another one.

## Audit workflow

A suggested workflow when reviewing a website:

1. Start with **Level 1** to check whether the connection uses HTTPS.
2. Use **Level 2** to review available certificate information.
3. Use **Level 3** to inspect selected HTTP security headers.
4. Use **Level 4** to review cookie security attributes, if the site sets cookies.
5. Use **Level 5** for redirect and suspicious URL-pattern checks.
6. Read the complete findings and recommendations rather than relying only on the score.

For a meaningful review, examine the site you intend to visit and ensure the entered domain is correct. Avoid submitting private, authenticated, or internal URLs to tools unless you understand how the audit handles them.

## Application files

The v1.4.2 release package contains:

| File | Purpose |
|---|---|
| `Alaknanda_v1.4.2.exe` | Main Windows application. |
| `Alaknanda_icon.ico` | Application icon resource. |
| `WebView2Loader.dll` | Microsoft Edge WebView2 loader library used by the application. |

Keep the files together after extraction. Do not remove or rename the WebView2 loader DLL.

## Data and privacy considerations

This release uses WebView2 for website rendering and performs online checks that require access to the target website.

This README does not make claims about telemetry, analytics, local browsing-history retention, cookie storage, or the handling of audit inputs because those behaviours are not fully documented here. Review the application's behaviour and the relevant runtime settings before using it with sensitive information.

As with any browser, do not enter passwords or confidential information on websites you do not trust.

## Limitations

- Security checks are limited to the checks implemented in the application; they are not a complete penetration test.
- A valid HTTPS certificate does not mean a website is legitimate.
- Header and cookie results depend on what the target server returns and what the audit can access.
- Redirect behaviour can vary by URL, session, region, and server configuration.
- Built-in suspicious URL patterns cannot identify every phishing or malicious site.
- Audit scores are indicative summaries, not formal security certifications.
- The application requires a working WebView2 Runtime for its embedded browsing interface.

## Troubleshooting

### The application does not open

- Confirm that you are using a supported 64-bit Windows version.
- Extract the entire ZIP archive before launching the executable.
- Keep `WebView2Loader.dll` in the same folder as the executable.
- Install or repair the Microsoft Edge WebView2 Runtime.

### Websites do not load

- Check your internet connection.
- Confirm that the website is reachable in another up-to-date browser.
- Check whether a firewall, proxy, or network policy is blocking the connection.

### The audit cannot retrieve certificate or header details

- Confirm that the URL is correct and publicly reachable.
- Try again later; the server or network may be temporarily unavailable.
- Some sites restrict automated requests or return different responses depending on the request.

### A website is blocked unexpectedly

- Recheck the spelling and domain of the URL.
- Treat the block as a warning to investigate, not as a final verdict.
- Do not bypass a warning unless you have independently verified the destination and understand the risk.

## Version information

| Property | Value |
|---|---|
| Product | ALAKNANDA |
| Release | 1.4.2 |
| Release type | Feature update |
| Application | Windows desktop |
| Browser engine | Chromium-based Microsoft Edge WebView2 |
| Developer | Somesh Nova Studios |

### v1.4.2 highlights

- Introduction of the Security Audit Terminal.
- Five-level website security audit workflow.
- SSL/TLS certificate checks.
- HTTP security-header inspection.
- Cookie attribute analysis.
- Redirect and suspicious URL-pattern checks.
- Consolidated audit findings and security score.

## Credits

**ALAKNANDA** is developed by **Somesh Nova Studios**.

- Website: https://someshnovastudios.in
- GitHub repository: https://github.com/ptsomesh2009-ai/Alaknanda

## Disclaimer

ALAKNANDA is provided as a browsing and website-inspection utility. It is not a substitute for professional security testing, a dedicated endpoint security product, or independent verification of a website.

The developer makes no guarantee that all malicious websites will be detected or that every audit result will be accurate or complete. Use the software responsibly and only audit websites you are authorized to assess.
