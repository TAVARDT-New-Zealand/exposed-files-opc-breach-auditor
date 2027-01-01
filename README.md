<p align="center">
  <a href="https://ag.tavardt.com/nz/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Exposed Files & NZ Privacy Act & OPC Auditor

[![CI](https://github.com/TAVARDT-New-Zealand/exposed-files-opc-breach-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-New-Zealand/exposed-files-opc-breach-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/nz/exposed-files-scanner/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

New Zealand Privacy Act 2020 Part 6 (mandatory notification of notifiable privacy breaches to the OPC) and NCSC-NZ perimeter hygiene.

***

## 1. Critical Routes & Soft-404 False-Positive Filtering

Unlike naive scanners that only check HTTP 200, this auditor validates content signatures (`.env`, `.git/HEAD`, `.sql`, `.json`, `.aws/credentials`) and discards HTML soft-404 pages.

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python scanner.py https://your-site.co.nz
python scanner.py https://your-site.co.nz --markdown --strict
```

```text
============================================================================
  TAVARDT: Exposed Files & NZ Privacy Act & OPC Auditor
============================================================================
  Target: https://your-site.co.nz
  Score:  [####################] 100/100 (Grade A+)
  Status: SECURE (>= 80)
============================================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: Exposed Files Audit
on: [push, pull_request]

jobs:
  exposed-files:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-New-Zealand/exposed-files-opc-breach-auditor@v1
        with:
          target: https://your-site.co.nz
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this support New Zealand Privacy Act 2020 Part 6 compliance?

Part 6 requires notifying the OPC as soon as practicable of privacy breaches likely to cause serious harm. Finding exposed `.env`, `.sql`, or `.git` files early prevents credential and database leaks.

### 2. How does the scanner filter out soft-404 false positives?

Each path is verified against expected content signatures rather than HTTP 200 alone, eliminating HTML fallback false positives.

### 3. What remediation is needed when an exposure is confirmed?

Restrict dotfile access via server/WAF rules, delete public dumps, and rotate every exposed key or password.

### 4. How can NZ teams automate this in CI/CD?

Configure the GitHub Action with `strict: "true"` to fail builds on any confirmed exposure.

### 5. Does it send intrusive payloads?

No. It performs 12 standard read-only HTTP GET checks.

***

## Useful Links

* **Free Web Scanner:** https://tools.tavardt.com/nz/exposed-files-scanner/
* **Corporate Portal:** https://ag.tavardt.com/nz/
* **Technical Contact:** https://ag.tavardt.com/nz/contact/

***

## Licence

Distributed under the MIT Licence. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
