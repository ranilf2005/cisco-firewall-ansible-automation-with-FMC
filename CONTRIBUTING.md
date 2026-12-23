# Contributing

Thanks for helping improve this project. Bug reports, documentation fixes and new use cases are all welcome.

## Ground rules

- Follow the [Code of Conduct](./CODE_OF_CONDUCT.md).
- Never include passwords, tokens, customer data, real hostnames or production IP addresses in issues, commits or screenshots.
- Read [SECURITY.md](./SECURITY.md) before changing anything that writes to FMC.

## Rules for changes

1. Read-only playbooks may call any `get*` operation. Any playbook that creates, changes or deletes must show a plan, skip items that already exist, and stop unless run with `-e allow_changes=true`.
2. Keep credentials in environment variables or `ansible-vault`; never hard-code them in `group_vars` or playbooks.
3. Load `vars/fmc_connection.yml` with `vars_files` in every FMC playbook and include `tasks/preflight.yml` first.
4. Use fully qualified names (`cisco.fmcansible.fmc_configuration`, `ansible.builtin.*`).
5. Run `yamllint .`, `--syntax-check` and `ansible-lint ansible/playbooks/` before opening a pull request.

## Workflow

1. Fork the repository and create a branch: `git checkout -b feature/my-change`
2. Make your change and run the checks listed in the README ("Running the checks").
3. Test against a **lab** FMC (CML, a virtual lab or a test appliance) — never production.
4. Update `CHANGELOG.md` and the docs, then open a pull request describing what you changed and how you tested it.

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](./LICENSE).
