# Task Manager Pause Button

[![Windhawk users](https://windhawk-badges.luizbizzio.workers.dev/badges/task-manager-pause-button/users.svg?icon=windhawk&labelMode=short)](https://windhawk.net/mods/task-manager-pause-button)
[![Windhawk rating](https://windhawk-badges.luizbizzio.workers.dev/badges/task-manager-pause-button/rating.svg?icon=windhawk&labelMode=short)](https://windhawk.net/mods/task-manager-pause-button)
[![Mod version](https://windhawk-badges.luizbizzio.workers.dev/badges/task-manager-pause-button/version.svg?icon=windhawk)](https://windhawk.net/mods/task-manager-pause-button)

Add a native **Pause / Resume** button next to **Run new task** in the
Windows 11 Task Manager. Pause the list to check process details without
constant updates. The mod automatically selects the available pause method
for your Task Manager build.

![Task Manager Pause Button](assets/task-manager-pause-button-cover.png)

## Features

- Add a native **Pause / Resume** button to the **Processes** and **Details** pages.
- Keep the list paused even when Task Manager loses focus when direct refresh control is available.
- Automatically fall back to the Ctrl-key refresh hold when the direct refresh hook is unavailable.
- Keep the Pause / Resume state in sync when switching between supported pages.
- Resume list updates when switching to other Task Manager pages.
- Use the same XAML style and light or dark theme as the built-in Task Manager buttons.
- Keep Ctrl-based shortcuts working normally when using direct refresh control.
- Pause list updates without suspending or stopping Windows processes.
- Work without Windows Registry changes, extra programs, or configuration.

## Installation

1. Install [Windhawk](https://windhawk.net/) if you do not already have it.
2. Open the [Task Manager Pause Button page](https://windhawk.net/mods/task-manager-pause-button), or search for **Task Manager Pause Button** in Windhawk.
3. Click **Install**.

Close and reopen Task Manager if the button does not appear right away.

## How to use

1. Open **Task Manager** and go to **Processes** or **Details**.
2. Click **Pause** next to **Run new task** to hold the current list.
3. Click **Resume** to start updating the list again.

The mod only pauses **Task Manager's list updates**. Your apps and
processes continue to run normally.

## How it works

The mod automatically selects one of two pause methods when Task Manager starts:

- **Direct refresh control:** Uses the internal `TmTraceControl::IsUpdateEnabled` function to pause list updates. This keeps the list paused when Task Manager loses focus, including when you use **Open file location**, without interfering with normal Ctrl-based shortcuts.
- **Ctrl-key fallback:** If the direct refresh symbol is unavailable or its hook cannot be installed, the mod uses Task Manager's built-in Ctrl-key refresh hold through `GetKeyState`, as in v1.1.0. The fallback is intended to improve compatibility with older Windows 11 builds.

Only one pause method is installed at a time. No manual configuration is
required, and neither method changes the **Real time update speed** setting.

## Compatibility and limitations

- Designed for the Windows 11 Task Manager using `Windows.UI.Xaml` on x86-64 systems.
- In fallback mode, the list may resume updating when Task Manager loses focus while still paused (the button shows Resume). Task Manager also behaves as if Ctrl is held while paused: for example, **Run new task** can open Command Prompt (elevated if Task Manager is elevated) instead of the normal Run dialog. Other apps are unaffected.
- Detects the tested command-bar layout without relying on the display language. It can also use English/Portuguese labels or control identifiers on other layouts. The **Pause** and **Resume** labels remain in English.
- Uses Windhawk symbols for navigation between **Processes** and **Details**, including shared functions when present. A Windows update may change Task Manager internals or symbol availability and require a compatibility update.
- If an icon cannot be created, the text-only **Pause / Resume** button remains usable.

## Troubleshooting

If the button does not appear, confirm that the mod is enabled, close and
reopen Task Manager, and check the **Processes** or **Details** page.

Enable logging for the mod in Windhawk and reopen Task Manager to see which
pause method is active:

- `Pause backend: direct refresh (TmTraceControl::IsUpdateEnabled)`
- `Pause backend: Ctrl-key fallback (GetKeyState)`

If the issue continues, check the Windhawk mod log for symbol resolution,
hook installation, or button insertion errors.
You can [open a GitHub issue](https://github.com/luizbizzio/task-manager-pause-button/issues)
with your Windows build, Task Manager version, mod version, steps to reproduce
the problem, and relevant logs.

## Author and license

Created by **[Luiz Bizzio](https://github.com/luizbizzio)**. [Sponsor this project](https://github.com/sponsors/luizbizzio).

Licensed under **Apache 2.0**; see [LICENSE](LICENSE).
