# viCAD for IT departments

[По-русски](IT.md)

What viCAD installs, what it listens on, where it writes and how to restrict it.

## In short

- It installs into the user profile and needs no administrator rights. There are no services, drivers or scheduled tasks.
- The server runs inside the Revit and AutoCAD processes and listens on `127.0.0.1` only.
- viCAD does not go online. The agent does; it is a separate program chosen by the user.
- Scripts, running programs and reading files outside the project can be blocked through the registry.

## What is installed

| Where | What |
|---|---|
| `%APPDATA%\Autodesk\Revit\Addins\2026\` | `vicad.addin` and the `viCAD\` folder: the Revit add-in |
| `%APPDATA%\Autodesk\ApplicationPlugins\viCAD.bundle\` | the AutoCAD module |
| the editor's extensions folder | the `viway.vicad` extension |

To install without an editor, each release has a `vicad-addins-<version>.zip` archive with `install.ps1` and `uninstall.ps1`.
It installs the add-ins for one user: the one who ran it. See [install.en.md](install.en.md).

## Code signing

The add-ins are **not signed** yet. Revit and AutoCAD ask whether to load them; the dialogs are described in
[security-dialogs.en.md](security-dialogs.en.md). File hashes are in `SHA256SUMS.txt` on the release page.

## Network

- The address is `127.0.0.1`, with separate ports for Revit and AutoCAD. A free port is picked once and then kept. You can set
  it with an environment variable: `VICAD_MCP_PORT` for Revit, `VICAD_AUTOCAD_MCP_PORT` for AutoCAD.
- No firewall rule is needed: other machines cannot connect to the server.
- Every request carries a key. There are two: the service key, used by the panel and the extension, and the agent key, kept in
  the agents' settings in the project folder. The agent key cannot change viCAD settings.
- The panel inside Revit and AutoCAD is shown by Microsoft Edge WebView2 Runtime. Its updates follow your Edge policies.

## Data

| Where | What |
|---|---|
| `%LocalAppData%\viCAD\` | settings, logs, server keys, the list of folders the user trusts, the WebView2 profiles (one for Revit, one for AutoCAD) |
| `Documents\viCAD\` | the user's own library: scripts and skills |
| `.viCAD\` next to the model | the agent's action journal, task board, project memory |
| agent files in the project folder | address and key: `.mcp.json`, `.agents\mcp_config.json`, `.codex\config.toml`, `.kilo\kilo.json`, `.vscode\mcp.json` |

The agent key is never written to a file tracked by git. More in [privacy.en.md](privacy.en.md).

## What the agent can do

| | By default | Controlled by |
|---|---|---|
| Change documents from the open project folder | yes | the journal and undo in the panel |
| Change documents outside that folder | no | — |
| Read files and folders outside the project | **yes** | a switch in the panel settings, policy |
| Run programs, write files | no | a switch in the panel settings, policy |
| Run its own C# scripts inside Revit | yes, with no more network or disk access than allowed above | policy |

Windows system folders, files with keys and passwords, and network folders outside the project are always blocked. The agent
itself (Claude Code, Codex and others) has its own access to the disk and commands. viCAD does not control it; agents have
their own policies for that.

## Organisation policy

Registry key `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\viCAD`, `DWORD` values. `1` blocks; `0` or no value leaves the choice to the
user.

| Value | What it blocks |
|---|---|
| `DisableAgentScripts` | C# scripts in Revit, Dynamo graphs with code and AutoLISP, for both the agent and the user in the panel |
| `DisableAgentShell` | running programs and writing files; the switch in the panel cannot be turned on |
| `DisableAgentFileAccess` | reading files outside the project; the switch in the panel cannot be turned on |

To block all three:

```
reg add "HKLM\SOFTWARE\Policies\viCAD" /v DisableAgentScripts    /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\Policies\viCAD" /v DisableAgentShell      /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\Policies\viCAD" /v DisableAgentFileAccess /t REG_DWORD /d 1 /f
```

- The policy overrides user settings and environment variables. It takes effect after Revit and AutoCAD restart.
- Block scripts together with commands: if commands are allowed, the agent can run other code without scripts.
- If the key exists but cannot be read, all three blocks apply.
- To check, look in `%LocalAppData%\viCAD\logs`: at startup the log has a line «политика организации».

## Removal

The command **viCAD: Remove the Revit and AutoCAD Add-ins** or `uninstall.ps1` removes the add-ins. The data listed above stays:
delete it by hand if you do not need it.
