# Revit and AutoCAD security dialogs

[По-русски](security-dialogs.md)

The viCAD add-ins are **not digitally signed** yet. Revit and AutoCAD protect you from unknown code, so on the first start
they ask whether to load it. This is expected.

## Revit 2026

![The Revit dialog “Security - Unsigned Add-In”, in Russian](../media/security-revit.png)

Revit shows the **Security - Unsigned Add-In** dialog. It says that the publisher of the add-in could not be verified and
names viCAD. The picture is from a Russian Revit; the buttons are in the same order.

- **Always Load**: Revit remembers your choice and does not ask again until viCAD is updated.
- **Load Once**: viCAD works now, and Revit asks again on the next start.
- **Do Not Load**: viCAD does not work until you restart Revit.

## AutoCAD 2027

![The AutoCAD dialog “Security - Unsigned Executable File”, in Russian](../media/security-autocad.png)

AutoCAD checks the module’s signature and folder (the `SECURELOAD` variable). The viCAD module is not signed, and
`%APPDATA%\Autodesk\ApplicationPlugins` is not a trusted folder by default. That is why AutoCAD shows the **Security -
Unsigned Executable File** dialog.

- **Always Load**: AutoCAD remembers this file and does not ask again.
- **Load Once**: AutoCAD asks again on the next start.
- **Do Not Load**: the module is not loaded until the next start.

### To stop AutoCAD from asking

Add the module folder to the trusted ones, with the **TRUSTEDPATHS** setting (Options, Files, Trusted Locations):

```
%APPDATA%\Autodesk\ApplicationPlugins\viCAD.bundle\Contents\Win64\2027
```

This is your decision: AutoCAD loads code from a trusted folder without asking. viCAD never adds the folder itself.

## After an update

A new version of viCAD means new files, so Revit and AutoCAD ask again (AutoCAD stops asking if you trust the folder, see
above). Once the add-ins are signed, trusting the publisher once will be enough.

## Is it safe?

viCAD installs only into your user’s folders. The server inside the programs listens on 127.0.0.1 only, and viCAD does not go
online: see [privacy.en.md](privacy.en.md). File hashes are in `SHA256SUMS.txt` on the release page.
