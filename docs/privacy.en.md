# What viCAD does on your computer

[По-русски](privacy.md)

viCAD works locally. This page lists everything it runs, listens on and writes.

## Network

- The viCAD MCP server runs inside Revit and AutoCAD. It listens on **127.0.0.1 only**, so other computers cannot connect to
  it.
- Every request to the server carries a key. The key is stored in a file in `%LocalAppData%\viCAD\bridges\` and in the
  connection settings of the open folder (`.mcp.json` and the files of other agents). Those settings hold only the agent key,
  which cannot open viCAD settings.
- **viCAD itself never goes online**: no telemetry, no update checks, and it does not send your documents anywhere. Updates
  come through the editor’s marketplace.
- The agent (Claude Code, Antigravity, Codex and others) is a separate program with its own provider. What the agent sends to
  that provider is up to the agent, not viCAD.

## Files

| Where | What | Written by |
|---|---|---|
| `%APPDATA%\Autodesk\Revit\Addins\2026\` | `vicad.addin`, `viCAD\`: the add-in | the installer (the extension or `install.ps1`) |
| `%APPDATA%\Autodesk\ApplicationPlugins\viCAD.bundle\` | the AutoCAD module | the installer |
| `%LocalAppData%\viCAD\` | settings, logs, server addresses and keys, the profile of the panel’s built-in browser | the add-ins and the extension |
| `Documents\viCAD\` | your library: scripts, agent skills, families | you, and the agent when you tell it to |
| project folder: `.mcp.json` | server address and key for Claude Code | the extension (turn it off with the `vicad.writeMcpConfig` setting) |
| project folder: `.agents\mcp_config.json`, `.codex\config.toml`, `.kilo\kilo.json`, `.vscode\mcp.json` | the same for Antigravity, Codex, Kilo Code and Copilot; other entries in these files are not changed | the extension (the `vicad.agentClients` setting chooses which) |
| project folder: `.gitignore` | lines for the files that hold the key, to keep it out of the repository | the extension |
| project folder: `CLAUDE.md`, `AGENTS.md` | a viCAD block between `viCAD:begin` and `viCAD:end`: a project description for the agent, without the key | the add-ins and the extension |
| next to the model or drawings: `.viCAD\` | the agent’s action journal, the task board, project memory | the add-ins |
| project folder: `.claude\skills\` | skills for Claude Code | the add-ins |

## What the agent can and cannot do

- The agent writes only to a document that belongs to the open project folder. Other open documents are read-only for it.
- Every action of the agent is recorded in the journal in `.viCAD\`, and you can undo it from the panel.
- **Reading files and folders** outside the project is **on** by default: the agent needs the briefs, spreadsheets and PDFs
  that sit near the project. Windows system folders, files with keys and passwords, and network folders outside the project
  are always blocked. If you don’t need this, turn it off in the panel settings.
- **Running programs and commands** and **writing files** other than documents are **off** by default. You turn them on in
  the same place. The agent can write only inside its own working folders.
- Both switches apply to Revit and AutoCAD at once. They do not control the agent’s own access to your disk.
- *Before version 0.3.0 this page wrongly said that reading files was off by default.*
- The C# scripts the agent writes for itself are listed in the panel (Workshop) and are recorded in the journal too.

## Deleting your data

Removing the add-ins also removes the viCAD entries that hold the key from the agent settings in the open folder. In your
other projects the entries stay: delete `vicad-revit` and `vicad-autocad` there yourself. Without the add-ins the key opens
nothing.

After you remove viCAD (see [install.en.md](install.en.md)), you can delete `%LocalAppData%\viCAD`, `Documents\viCAD`, the
`.viCAD\` folders in your projects and the viCAD blocks in `CLAUDE.md` and `AGENTS.md`. viCAD leaves nothing else on the
computer.
