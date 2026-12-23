# Changelog

All notable changes to this project are documented here. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/).

## [1.1.0] – 2026-12-23

### Changed
- Aligned with the dCloud starter kit's `ansible/` folder: same playbooks and FMC operations; list operations now request `limit: 1000` as the starter did.
- README and lab guide explain the differences from the starter (connection settings in one file, settings from environment variables) and add rollback notes.

### Added
- `docs/REFERENCES.md`.

### Removed
- The uploaded `secure-firewall-automation-starter/` copy (plain-text placeholder password in `group_vars/all.yml`, certificate checks off, Python/Terraform code for the other repos). Its Ansible content is merged here.

## [1.0.0] – 2026-12-23

### Added
- Read-only playbooks: `get_domain.yml` (7A), `get_network_objects.yml` (7B), `get_security_zones.yml` (7C).
- `create_network_objects.yml` (7D) with duplicate detection and a plan → `-e allow_changes=true` → apply guardrail.
- Settings from environment variables (`.env.example`); preflight checks; TLS verification on by default.
- Lab guide (`docs/lab-guide.md`) for the dCloud Secure Firewall Automation lab, Part 3.
- CI: yamllint, syntax check, ansible-lint, secret check.
- Compliance files: LICENSE, NOTICE, SECURITY, CONTRIBUTING, CODE_OF_CONDUCT, AGENTS.md, issue templates.
