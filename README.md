# Rabin Toolkit v3.1.0

**Author:** Rabin  
**Platforms:** Termux (Android), Linux, macOS, Windows PowerShell and CMD  
**Purpose:** Cross-platform defensive security, privacy, and system-diagnostics CLI.

## Project archive

The complete source project, including the Python package, 23-category JSON catalog, tests, packaging metadata, license, and platform setup guide, is included in [`Rabin-Toolkit-v3.1.0.zip`](./Rabin-Toolkit-v3.1.0.zip).

## Safety scope

This is a defensive diagnostics and educational toolkit. It focuses on read-only checks, local file integrity, configuration visibility, awareness checklists, and safe validation. It does not implement exploitation, phishing delivery, payload deployment, denial-of-service, remote-access malware, credential attacks, or password cracking.

## Quick start

1. Download and extract `Rabin-Toolkit-v3.1.0.zip`.
2. Install Python 3.9 or newer.
3. From the extracted project directory, run:

```sh
python -m pip install .
rabin
```

For source development and tests:

```sh
python -m pip install -e .
python -m unittest discover -s tests
```

Use only on devices, files, domains, and environments you own or have explicit permission to assess.
