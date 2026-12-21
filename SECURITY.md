# Security Policy

## Supported Versions

OPEN-DARK is currently in its repository foundation and documentation phase (**Under Active Development**). Security updates and fixes are applied directly to the `main` branch.

| Version / Branch | Supported |
| --- | --- |
| `main` | Yes |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

If you discover a potential security vulnerability, credential exposure, or sensitive data leak in this repository:

1. Use **GitHub Private Vulnerability Reporting** (Security Advisories) in this repository:
   `https://github.com/saikriz898/open-drak/security/advisories/new`
2. Include a clear description of the issue, steps to reproduce (if applicable), and any relevant context.
3. Allow maintainers reasonable time to investigate and address the report before any public disclosure.

> **Note:** If Private Vulnerability Reporting is not yet enabled on the repository, maintainers should enable it under **Settings → Security → Code security and analysis → Private vulnerability reporting**.

## Responsible Disclosure

We ask all researchers and contributors to follow responsible disclosure practices:

- Report issues privately and promptly.
- Avoid accessing, modifying, or exfiltrating data that does not belong to you.
- Do not publicly disclose details of a vulnerability until a fix or mitigation has been released and coordinated with maintainers.

## Sensitive Information Handling

- Never commit API keys, tokens, passwords, certificates, private keys, or `.env` files.
- Never post credentials or personal information in issues, pull requests, or commit messages.
- If a secret is accidentally committed, treat it as compromised: revoke or rotate it immediately and notify maintainers privately.

## Security Best Practices

- Keep local development environments clean and use `.gitignore` rules to exclude sensitive files.
- Verify the integrity of dependencies and third-party actions before introducing them.
- Follow the principle of least privilege for workflows, tokens, and integrations.
