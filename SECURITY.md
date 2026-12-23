# Security

This project automates changes to Cisco Secure Firewall Management Center (FMC). It is built for **labs, demos and workshops**. Read this before pointing it at any FMC.

## Built-in guardrails

| Guardrail | How |
|---|---|
| Read-only first | Playbooks 7A–7C only read from FMC. |
| Plan, then apply | `create_network_objects.yml` shows what it would create and stops unless run with `-e allow_changes=true`. |
| No duplicates | Existing network and host objects with the same name are detected and skipped. |
| Preflight checks | Every playbook checks the FMC URL is `https://`, credentials are set and `domain_uuid` is known before calling FMC. |
| TLS verified by default | `fmc_verify_ssl` defaults to `true`; turning it off prints a warning. |
| No secrets in Git | Credentials come from environment variables (`.env`, git-ignored) or `ansible-vault`; CI checks for hard-coded passwords. |
| No deployment | Playbooks only save configuration on FMC; deploy to the FTD yourself. |

## Operator responsibilities

- Use a **dedicated FMC API user** with only the roles it needs, separate from GUI accounts.
- Keep credentials out of Git. Use the provided example files and the `.gitignore`; in production use a secrets manager, CI/CD secrets, `ansible-vault` or a vault.
- **Certificate verification is on by default.** Turn it off only for lab FMCs with self-signed certificates.
- Run against a lab FMC first. Review the output and the pending changes in FMC before deploying to any FTD.
- Sanitize logs and screenshots (hostnames, IP addresses, IDs, usernames) before sharing.

## Reporting a vulnerability

Please **do not** open a public issue for security problems. Use GitHub's private vulnerability reporting ("Security" tab → "Report a vulnerability") on this repository. For vulnerabilities in Cisco products themselves, contact the Cisco PSIRT: <https://sec.cloudapps.cisco.com/security/center/resources/security_vulnerability_policy.html>.
