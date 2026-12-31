# Installing viCAD

[По-русски](install.md)

viCAD has two parts:

- the **editor extension** `viway.vicad` (VS Code, Antigravity, Cursor): the panel, the connection to the programs and the
  connection settings for agents;
- the **add-ins**: one inside Revit 2026 and one inside AutoCAD 2027. The agent works with documents through them.

You normally install only the extension. It installs the add-ins for you.

## From a marketplace (the usual way)

1. In the editor, open Extensions, find **viCAD** (publisher **viway**) and choose Install.
   - VS Code: [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=viway.vicad);
   - Antigravity, Cursor and other editors that use Open VSX: [open-vsx.org](https://open-vsx.org/extension/viway/vicad).
2. The extension finds Revit 2026 and AutoCAD 2027 and offers to install the add-in. Choose **Install**. Close the program
   if the extension asks you to.
3. Start Revit or AutoCAD and answer the security dialog: [security-dialogs.en.md](security-dialogs.en.md).

If you missed the offer, run **viCAD: Install or Update the Revit and AutoCAD Add-ins** (Ctrl+Shift+P).

## From a VSIX file

The [releases](https://github.com/moiseenkovv-sketch/vicad/releases) page has
`viway.vicad-<version>@win32-x64.vsix`. To install it:

```
code --install-extension viway.vicad-<version>@win32-x64.vsix
```

You can also do it in the editor: Extensions, “…”, “Install from VSIX”. The rest is the same as above.

## Without an editor: the add-in archive

For administrators and computers without an editor. Each release has `vicad-addins-<version>.zip`:

1. Close Revit and AutoCAD.
2. Extract the archive.
3. Run `powershell -ExecutionPolicy Bypass -File install.ps1`

Parameters: `-Programs revit-2026` or `-Programs autocad-2027` installs into one program only; `-Force` replaces a viCAD that
this installer did not put there. You don’t need administrator rights: the files go to the current user’s `%APPDATA%`. If
several people use the computer, each of them has to install viCAD.

To check the archive, run `Get-FileHash vicad-addins-<version>.zip` and compare the result with `SHA256SUMS.txt` in the
release.

The extension recognises add-ins installed by the script and updates them, and the script does the same for the extension’s.

## Where the files go

| Program | Folder |
|---|---|
| Revit 2026 | `%APPDATA%\Autodesk\Revit\Addins\2026\vicad.addin` and `…\2026\viCAD\` |
| AutoCAD 2027 | `%APPDATA%\Autodesk\ApplicationPlugins\viCAD.bundle\` |

The installer leaves a `.vicad-install.json` file in `viCAD\` and in `viCAD.bundle\`. That is how it tells its own
installation from someone else’s, which it does not touch.

## Updating

The marketplace updates the extension, and the extension then offers to update the add-ins. Revit and AutoCAD must be closed.
Install a newer archive over the old one with the same `install.ps1`.

## Removing

1. Close Revit and AutoCAD and run **viCAD: Remove the Revit and AutoCAD Add-ins**, or run `uninstall.ps1` from the archive.
2. Uninstall the extension in the editor.

Your viCAD data stays: `%LocalAppData%\viCAD` (settings, logs), `Documents\viCAD` (your library of scripts and skills) and the
`.viCAD\` folders next to your models. You can delete them by hand.

## If something is wrong

| What you see | What to do |
|---|---|
| Revit is not found | Check that Revit is running and the add-in is installed: **viCAD: Write Details to the Log**, the add-ins part. |
| The extension does not offer to install | **viCAD: Write Details to the Log** lists the programs it found and their state. viCAD does not support Revit 2025 and 2027 or AutoCAD 2025 and 2026 yet. |
| The extension says viCAD was not installed by it | The program’s folder has a different build of viCAD. Run the install command and confirm the replacement. |
| Revit or AutoCAD does not load the add-in | “Do Not Load” was chosen in the security dialog: [security-dialogs.en.md](security-dialogs.en.md). |

If that did not help, open an [issue](https://github.com/moiseenkovv-sketch/vicad/issues).
