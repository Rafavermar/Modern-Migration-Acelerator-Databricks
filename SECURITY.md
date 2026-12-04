# Security Policy

## Reporting a vulnerability or an exposed secret

Please do not open a public issue for security problems. Use GitHub's private vulnerability reporting on this repository (**Security → Report a vulnerability**) and include the affected file, commit and a short description. Do not paste the secret value itself in the report.

## Secret handling rules for contributors

- Keep credentials in a local `.env` (ignored by Git), Databricks secret scopes or the customer's secret manager. Start from `.env.example`, which contains only empty values or placeholders.
- Sample metadata under `samples/` must use managed identity, Key Vault references or obvious placeholders such as `<SERVER>`, `<USER>` and `<PASSWORD>`. Never commit a real connection string, token, storage key or customer export.
- Scan your changes before opening a pull request, for example with `ggshield secret scan pre-commit` or `gitleaks protect --staged`.
- If a secret is committed by mistake, rotate it first. Removing it from a later commit does not remove it from Git history.
