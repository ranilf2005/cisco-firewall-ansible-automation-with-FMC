# Changelog

All notable changes to this project are documented here. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/).

## [1.2.0] – 2026-12-23

### Changed
- Repository is fully self-contained: the lab guide, README and docs reference only files in this repository (no external lab site, no starter-kit folder needed).
- Removed lab-environment specifics (lab IP addresses, host names, access steps and default credentials). Settings templates now hold `<...>` placeholders that you replace with your own FMC address and API credentials.
- Placeholders that are left unchanged are detected and reported with a clear message before anything contacts FMC.
- Certificate verification is on in every example; turn it off only for a lab FMC with a self-signed certificate.

## [1.1.0] – 2026-12-23

### Changed
- Aligned with the original lab starter kit's Ansible playbooks: same playbooks and FMC operations; list operations now request `limit: 1000` as the starter did.
- README and lab guide explain the differences from the starter (connection settings in one file, settings from environment variables) and add rollback notes.

### Added
- `docs/REFERENCES.md`.

### Removed
- The uploaded starter-kit folder (plain-text placeholder password in `group_vars/all.yml`, certificate checks off, Python/Terraform code for the other repos). Its Ansible content is merged here.

## [1.0.0] – 2026-12-23

### Added
- Read-only playbooks: `get_domain.yml` (7A), `get_network_objects.yml` (7B), `get_security_zones.yml` (7C).
- `create_network_objects.yml` (7D) with duplicate detection and a plan → `-e allow_changes=true` → apply guardrail.
- Settings from environment variables (`.env.example`); preflight checks; TLS verification on by default.
- Lab guide (`docs/lab-guide.md`), Part 3 of the series.
- CI: yamllint, syntax check, ansible-lint, secret check.
- Compliance files: LICENSE, NOTICE, SECURITY, CONTRIBUTING, CODE_OF_CONDUCT, AGENTS.md, issue templates.
