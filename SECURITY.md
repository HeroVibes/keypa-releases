# Security Policy - HVMPS Keypa

## Supported Versions

Only the latest Official (`stable`) release and current public Beta (`beta`) release hosted on [HeroVibes/keypa-releases](https://github.com/HeroVibes/keypa-releases/releases) receive security fixes and auto-updates.

## Reporting a Vulnerability

If you discover a security issue in **HVMPS Keypa**, its installer/updater, or the HVMPS License API:

1. **Do NOT open a public GitHub issue** with exploit steps or sensitive tokens.
2. Report privately via:
   - Email: `support@hvmps.com` (Subject: `Security Report - HVMPS Keypa`)
   - Contact form: https://hvmps.com/contact
3. Include Keypa version, Windows build, reproduction steps, and any sanitized diagnostic findings.

## Security Architecture Notes

- **Zero Keystroke Telemetry**: Keypa never logs or transmits typed characters, passwords, clipboard contents, or screen captures off-device.
- **Cryptographic License Verification**: `KYPA-` license keys carry ECDSA P-256 (SHA-256) signatures verified offline against the embedded HVMPS public key; online activation stores anonymous random install tokens (`10` device cap by default) rather than hardware serials.
- **Local Encrypted Storage**: Stored license receipts and tokens are encrypted with Windows DPAPI (`CurrentUser` scope) and redacted automatically from crash reports and diagnostic ZIP exports.
- **Signed Release Manifests**: Verify installer integrity with `SHA256SUMS.txt` on every GitHub Release.
