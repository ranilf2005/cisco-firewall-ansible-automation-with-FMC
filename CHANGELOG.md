# Changelog

All notable changes to this project are documented here. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] – 2026-12-23

### Added
- Read-only playbooks: `get_domain.yml` (7A), `get_network_objects.yml` (7B), `get_security_zones.yml` (7C).
- `create_network_objects.yml` (7D) with duplicate detection and a plan → `-e allow_changes=true` → apply guardrail.
- Settings from environment variables (`.env.example`); preflight checks; TLS verification on by default.
- Lab guide (`docs/lab-guide.md`) for the dCloud Secure Firewall Automation lab, Part 3.
- CI: yamllint, syntax check, ansible-lint, secret check.
- Compliance files: LICENSE, NOTICE, SECURITY, CONTRIBUTING, CODE_OF_CONDUCT, AGENTS.md, issue templates.
