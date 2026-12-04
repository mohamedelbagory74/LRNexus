# Security policy

## Reporting a vulnerability

Please report security issues **privately**: use **Security → Report a vulnerability** on this repository. Don't open a public issue for them.

Please include:
- the LR Nexus version;
- what you found and how to reproduce it;
- the possible impact.

**Never include real tokens, passwords, host names, IP addresses or customer data.** Use placeholders instead.

## Verifying a download

Every release zip contains `SHA256SUMS.txt`. Before running the exe, check it:

```powershell
Get-FileHash .\LRNexus.exe -Algorithm SHA256
```

The hash must match the `LRNexus.exe` line. Only download LR Nexus from this repository's Releases page.

## How LR Nexus protects your SIEM and your data

- **Read-only by default.** Changes (list editing, AIE rule enable / disable) are off until you allow them per connection. Each change shows its impact first, needs your confirmation, and is written to a local audit log.
- **No rule authoring.** LR Nexus never creates, edits or deletes AIE rules, and never restarts the AI Engine.
- **Encrypted connections only.** It uses HTTPS only (`http://` is refused), doesn't follow redirects, and pins self-signed certificates. SQL connections are encrypted and read-only.
- **Secrets in Windows Credential Manager.** The API token and the optional SQL password never go into files, logs or error messages.
- **Local data.** The `LRNexus-data` folder (profiles, cache, audit log) is restricted to your account, Administrators and SYSTEM. The cache isn't encrypted, so use BitLocker where needed.
- **Offline.** It needs no internet and sends no telemetry. It contacts only your LogRhythm server.

## Supported versions

Only the latest release gets security fixes.
