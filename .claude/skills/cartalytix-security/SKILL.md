---
name: cartalytix-security
description: Use when checking Cartalytix dependency vulnerabilities, Trivy CI alerts or defensive security controls in a change.
---

# Establish coverage before reporting findings

For a dependency audit use `.github/workflows/security_scan.yml`. Inspect the current report for the requested revision or reproduce its pinned Trivy scan locally. From the repository root in PowerShell, with the matching Trivy installed, capture JSON in memory.

```powershell
$raw = trivy fs --scanners vuln --include-dev-deps --ignore-unfixed=false --severity UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL --exit-code 0 --timeout 10m --skip-dirs .git,.venv,node_modules,backend/.venv,frontend/node_modules,experiments/.venv,_docs,_src,security-report --format json .
if ($LASTEXITCODE -ne 0) { throw 'Incomplete scan' }
$report = $raw | ConvertFrom-Json
```

Check SchemaVersion and Results for all three targets — `backend/uv.lock`, `experiments/uv.lock`, `frontend/package-lock.json`. Missing targets, stale data or scanner errors mean incomplete coverage. Exit 0 alone says nothing about findings. Count HIGH and CRITICAL including unfixed entries as CI failures. Record target, advisory, severity, package, locked and fixed versions, direct/transitive dependency and exposure. Include lower levels. Container and OS packages are outside this scan.

For a defensive change review trace owner and admin boundaries, MCP scopes, cookie and Origin handling, input validation, encrypted credentials and sanitized errors, diagnostics and logs. Verify expected denials and a valid control in isolated tests with synthetic data. Report concrete impact and evidence without secrets. Do not probe live providers.

For audit-only work leave dependencies unchanged. If remediation is requested, choose a minimal compatible update, inspect the lockfile diff, rerun the same scan and affected suites. Report remaining risks separately.
