# How viCAD works

[По-русски](how-it-works.md)

viCAD connects the AI agent in your editor to the model or drawing you have open in Revit and AutoCAD. You give the
agent a task, it does the work in the program, and you see every action and can undo it.

## The three parts

1. **The add-in** runs inside Revit 2026 or AutoCAD 2027. It reads and changes the open document the same way other
   add-ins do. It answers requests from this computer only.
2. **The editor extension** installs the add-ins, finds the running programs and tells the agent where to reach them.
   The viCAD panel is part of the extension; Revit and AutoCAD have the same panel inside.
3. **The agent** is Claude Code, Antigravity, Codex or another one that supports MCP. It is yours: viCAD does not start
   it or replace it, only gives it tools.

The agent does not see the model itself. It asks the add-in for what the task needs: the list of sheets, wall
parameters, a picture of a view.

## What happens when you open a project folder

1. The extension looks for running Revit and AutoCAD and checks that a document from this folder is open there.
2. If so, it connects on its own and writes agent settings to the folder: `.mcp.json` for Claude Code and one file for
   each other agent found on the computer.
3. A viCAD block appears in `CLAUDE.md` and `AGENTS.md`: which documents belong to the project and where the agent
   should start. Your own text stays as it is.
4. Start the agent in this folder. It sees the `vicad-revit` and `vicad-autocad` tools and can begin.

If the program is not running yet, that is fine: the extension connects once it has loaded.

## Why the agent will not damage someone else's document

- **The folder decides what is yours.** The agent changes only documents from the open project folder. It leaves other
  open models and drawings alone.
- **Every action is recorded.** The Actions section shows what was done, when and by which agent, and lets you undo it.
- **Files and programs have their own switches** in the panel settings. The agent can read files outside the project from
  the start; it can run programs and write files only after you turn that on.
- **This does not replace a backup.** An agent makes mistakes, as people do. Check its work.

## What goes to the internet

From viCAD, nothing: no telemetry, no update checks, none of your documents. The agent is a separate program, and it
sends its provider what it read for the task. If your documents must not be shown to that provider, check its terms
before you start. Network and file details are in [privacy.en.md](privacy.en.md).

## If there is no connection

| What the panel shows | What to do |
|---|---|
| The program is running but there is no connection | See whether it is waiting for an answer about an unsigned add-in: [security-dialogs.en.md](security-dialogs.en.md). |
| The add-in was installed while the program was open | Restart the program. |
| Another model is open | Open a document from the project folder, and the panel will connect on its own. |
| The agent does not see the tools | Connections → Agents shows whether its settings were written, and if not, why. |
| Nothing helped | The extension log on the start screen names the cause. |
