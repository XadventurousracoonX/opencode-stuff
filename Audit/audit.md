---
description: Run deterministic offline security scanners and triage findings without modifying files
agent: plan
---
Perform a strict security audit of this project ($ARGUMENTS) based on the deterministic scanner output below. Do not modify any files.

### 1. Opengrep SAST Findings
!`opengrep scan --config ~/.local/share/opengrep-rules --quiet . || true`

### 2. Gitleaks Secret Scan (Working Tree & Git History)
!`gitleaks dir --redact --no-banner . || true`
!`gitleaks git --redact --no-banner . || true`

### 3. OSV-Scanner Offline Dependency Audit
!`OSV_SCANNER_LOCAL_DB_CACHE_DIRECTORY="$HOME/.cache/osv-scanner" osv-scanner scan source --offline -r . || true`

### Triage Instructions
1. Filter out likely false positives by reading the referenced source files and checking actual data flow and reachability.
2. Group confirmed vulnerabilities by severity (Critical, High, Medium, Low) with exact `file:line` references.
3. Show minimal patch diffs for each confirmed issue without applying them.

Once you are done, list all findings in a in-depth html file that explains everything in depth.
Link the GitHub repository if applicable.
