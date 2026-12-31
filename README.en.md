# viCAD: Revit and AutoCAD for your AI agent

[По-русски](README.md)

viCAD lets the AI agent in your editor work in the Revit and AutoCAD documents you have open. You set the task in the editor.
The agent (Claude Code, Antigravity, Codex) reads the model and the drawings, changes them and prepares sheets. You see every
action in the panel and can undo it.

![The viCAD panel in the editor](media/panel-editor.en.png)

## What you need

- Windows 10 or 11, 64-bit.
- **Revit 2026** and/or **AutoCAD 2027** (or a specialized toolset based on AutoCAD 2027).
- VS Code 1.90 or later, or a compatible editor: Antigravity, Cursor.
- **An agent that supports MCP:** Claude Code, Antigravity, Codex, Kilo Code or GitHub Copilot. viCAD does not run or replace
  the agent. The agent is yours, and viCAD gives it the tools.
- WebView2 Runtime, for the panel inside Revit and AutoCAD. Windows 11 already has it.

## Getting started

When you install the extension, the editor opens the “Get started with viCAD” page with five steps. The panel shows the same
thing: it knows which step comes next and offers one button for it.

1. **Install the add-ins.** Close Revit and AutoCAD, then choose **Install add-ins**. You don’t need administrator rights.
2. **Open your project folder**, the one that holds the model or the drawings.
3. **Open a model or drawing.** The panel lists the files in the folder, and **Open** starts the right program with that file.
   The first time, the program asks about an unsigned add-in. Choose **Always Load**; there is more on this below.
4. **Give the agent a task.** viCAD writes the settings that let the agent find the Revit tools (`vicad-revit`) and the AutoCAD
   tools (`vicad-autocad`) into the project folder: `.mcp.json` for Claude Code, and a separate file for each other agent found
   on the computer. Agents read these files when they start, so begin a new chat. Codex first asks whether you trust the
   folder; until you do, it does not read project settings.
5. **Follow the work in the panel.** Focus shows what the agent is doing now. Actions shows what it changed and lets you undo it.

To see which agents have their settings and why others don’t, open **Connections** and find the Agents card. If your agent is not
there, use the Copy button to get the address and key for its MCP settings.

You can install, update or remove the add-ins at any time with **viCAD: Install or Update the Revit and AutoCAD Add-ins** and
**viCAD: Remove the Revit and AutoCAD Add-ins**. After an update of the extension, it offers to update the add-ins too.

## What it can do

**Revit 2026.** About two hundred tools on top of the Revit API: reading the model, editing elements and parameters, modeling,
views and sheets, schedules, model checks, structure and reinforcement. When a tool is missing, the agent writes a C# script for
itself. Scripts are saved to a library, and you see them in the Workshop section of the panel.

**AutoCAD 2027.** Reading drawings, layers and objects, a map of the project’s drawings; editing text and attributes, moving
objects; drafting with AutoCAD commands, as scripts that you undo in one step; layouts, viewports and title blocks; output to
PDF and PNG.

**One panel for both programs.** It works in the editor, inside Revit (the viCAD tab on the ribbon) and inside AutoCAD (the viCAD
tab or the `VICAD` command):

- **Focus**: what the agent is doing now, the current step and the open documents;
- **Board**: a task board. You write cards, and the agent takes them in order;
- **Actions**: the journal of changes, with undo;
- **Workshop**: the agent’s scripts, to view, run or delete;
- **Sessions**: who did what in the project;
- **Connections**: which documents the agent sees, and which agents have their settings;
- **Settings**: language, theme, the agent’s access to your disk, where the files are.

The panel and its messages are in English or Russian. They follow the language of the editor or the program, or the one you
choose.

## Security dialogs on the first start

The viCAD add-ins are not digitally signed yet. That is why:

- **Revit** shows the “Security - Unsigned Add-In” dialog. Choose **Always Load**.
- **AutoCAD** shows the “Security - Unsigned Executable File” dialog. Choose **Always Load**.

Both programs ask again after a viCAD update, because a new build is a new file. To see the dialogs and to learn how to stop
AutoCAD from asking, read [docs/security-dialogs.en.md](docs/security-dialogs.en.md).

## What viCAD does on your computer

- A local MCP server runs inside Revit and AutoCAD. It listens on **127.0.0.1 only**, so other computers cannot connect to it.
- The extension and the add-ins write:
  - the add-ins, to `%APPDATA%\Autodesk\Revit\Addins\2026` and `%APPDATA%\Autodesk\ApplicationPlugins`;
  - connection settings, to the open folder: `.mcp.json` and the files of other agents (`.agents/mcp_config.json`,
    `.codex/config.toml`, `.kilo/kilo.json`, `.vscode/mcp.json`). They hold the agent key, so the extension adds them to
    `.gitignore` and never writes the key to a file that git already tracks;
  - a project description for the agent: a viCAD block in `CLAUDE.md` and `AGENTS.md`. Your own text there is not changed;
  - the `.viCAD\` working folder next to the model or drawings: the action journal, the task board, project memory;
  - settings, logs and the profile of the panel’s built-in browser, to `%LocalAppData%\viCAD`;
  - your library of agent scripts and skills, to `Documents\viCAD`.
- viCAD **sends nothing over the network**: no documents and no usage data. What the agent does with your data is up to its
  provider.

More in [docs/privacy.en.md](docs/privacy.en.md) and [docs/how-it-works.en.md](docs/how-it-works.en.md).

## How viCAD keeps the agent within limits

- The agent writes only to a document that belongs to the open project folder. Any other document is read-only for it.
- Every action of the agent is recorded in the journal, and you can undo it from the panel.
- **Reading files outside the project folder is on.** Running programs and writing files other than documents are **off**. Both
  switches are in the panel settings and apply to Revit and AutoCAD at once. Windows system folders, files with keys, and
  network folders outside the project are always blocked.
- An organization can block agent scripts, running programs and reading files through the Windows registry:
  [docs/IT.en.md](docs/IT.en.md).
- The agent can change your documents. Keep backups and check its work.

## Limitations

- Only **Revit 2026** and **AutoCAD 2027**. Other years are not supported yet. If you have another year, the extension says so
  and installs nothing.
- The add-ins are not digitally signed (see above).
- Tool descriptions and skills, which only the agent reads, are in Russian. You can talk to the agent in any language.
- The tools have been tested with Claude Code and Antigravity. For Codex, reading the project settings has been tested. The
  settings for Kilo Code and Copilot follow their documentation.
- Windows only. Remote environments (WSL, SSH, containers) are not supported: Revit and AutoCAD must be on the same computer as
  the editor.

## Installing without an editor

For administrators: each [release](https://github.com/moiseenkovv-sketch/vicad/releases) has a `vicad-addins-<version>.zip`
archive with an `install.ps1` script. See [docs/install.en.md](docs/install.en.md).

## Removing viCAD

First run **viCAD: Remove the Revit and AutoCAD Add-ins** with Revit and AutoCAD closed, then uninstall the extension. If you
uninstall the extension first, the add-ins stay in the programs. To remove them, run `uninstall.ps1` from the release archive.

## Bugs and questions

[github.com/moiseenkovv-sketch/vicad/issues](https://github.com/moiseenkovv-sketch/vicad/issues). Please include the viCAD
version, the Revit or AutoCAD year, your editor, and the output of “viCAD: Write Details to the Log”.

---

viCAD is proprietary freeware, © 2026 viway. See [LICENSE.txt](LICENSE.txt) and
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Autodesk, Revit and AutoCAD are trademarks of Autodesk, Inc. viCAD is not
affiliated with or endorsed by Autodesk, Inc.
