# Security

## Reporting a vulnerability

Please **do not open a public issue** for a security problem. Report it privately through
GitHub: **Security → Report a vulnerability** on this repository
(https://github.com/moiseenkovv-sketch/vicad/security/advisories/new).

Include the viCAD version, Revit/AutoCAD year, and steps to reproduce. You will get an answer
within a week.

## What viCAD exposes

- The MCP server inside Revit and AutoCAD listens on **127.0.0.1 only** and requires a per-bridge
  token on every request.
- viCAD makes **no outbound network requests** (no telemetry, no update checks).
- The agent's access to files outside the project and to running programs is **off by default**.

Details: [docs/privacy.md](docs/privacy.md).

---

## Сообщить об уязвимости

Пожалуйста, **не открывайте публичный issue** о проблеме безопасности. Сообщите закрыто через
GitHub: **Security → Report a vulnerability** в этом репозитории. Укажите версию viCAD, год
Revit/AutoCAD и шаги воспроизведения. Ответ — в течение недели.
