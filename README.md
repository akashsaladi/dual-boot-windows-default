<div align="center">

# Dual Boot: Windows by Default

Keep the Linux boot menu, but start Windows when no key is pressed.

![Boot menu](https://img.shields.io/badge/boot%20menu-GRUB-blue)
![Systems](https://img.shields.io/badge/systems-Windows%2011%20%2B%20Linux-green)

[Part 1: Linux](#part-1-do-this-in-linux) · [Part 2: Windows](#part-2-do-this-in-windows) · [Daily use](#daily-use) · [Undo](#undo) · [Troubleshooting](#troubleshooting)

</div>

## Table of contents

- [Overview](#overview)
- [How it works](#how-it-works)
- [Part 1: do this in Linux](#part-1-do-this-in-linux)
- [Part 2: do this in Windows](#part-2-do-this-in-windows)
- [Daily use](#daily-use)
- [Undo](#undo)
- [Troubleshooting](#troubleshooting)

## Overview

Right now the boot menu starts Linux if nothing is pressed. After Part 1 it will start Windows instead. The menu still appears, so Linux can be picked at any time.

Part 2 turns on Hibernate (keeps open work) and Fast Startup (faster boot). Do Part 1 first.

Checklist:

- [ ] Part 1: Windows is the default in the boot menu
- [ ] Part 2: Hibernate and Fast Startup are on

## How it works

```mermaid
flowchart LR
    A[Turn on laptop] --> B[Boot menu]
    B -->|No key pressed| C[Windows]
    B -->|Pick Linux| D[Linux]
```

## Part 1: do this in Linux

These commands are for Ubuntu, Linux Mint and Debian. Use the real Linux desktop. **They will not work in WSL**, because WSL does not control the boot menu.

**Step 1.** In Windows, choose **Restart** (not Shut down). Pick Linux in the boot menu.

**Step 2.** Open the Terminal and find the name of the Windows entry:

```bash
W=$(sudo grep -m1 "^menuentry 'Windows" /boot/grub/grub.cfg | cut -d"'" -f2)
echo "Windows entry: $W"
```

It should print something like this:

```text
Windows entry: Windows Boot Manager (on /dev/nvme0n1p1)
```

**If there is no name after `Windows entry:`, stop here** and see [Troubleshooting](#troubleshooting).

**Step 3.** Back up the settings file. Use the same Terminal window for steps 3 to 5.

```bash
[ -f /etc/default/grub.bak ] || sudo cp /etc/default/grub /etc/default/grub.bak
```

**Step 4.** Set Windows as the default and update the menu:

```bash
[ -n "$W" ] && sudo sed -i "s|^GRUB_DEFAULT=.*|GRUB_DEFAULT=\"$W\"|" /etc/default/grub && sudo update-grub
```

**Step 5.** Check it:

```bash
grep "^GRUB_DEFAULT" /etc/default/grub
```

The line should contain the Windows name from step 2.

**Step 6.** Restart and do not press anything. The menu should show Windows highlighted, then start Windows when the countdown ends.

## Part 2: do this in Windows

Do this only after Part 1 works.

**Step 1.** Open PowerShell, run this, and click **Yes** on the admin prompt:

```powershell
Start-Process powershell -Verb RunAs -ArgumentList '-NoProfile -Command "powercfg /hibernate on; powercfg /hibernate /type full"'
```

**Step 2.** Open the power button settings:

```powershell
control.exe /name Microsoft.PowerOptions /page pageGlobalSettings
```

**Step 3.** Click **Change settings that are currently unavailable**. Tick **Turn on fast startup** and **Hibernate**, then click **Save changes**.

## Daily use

| What you want | What to choose in Windows |
|---|---|
| Come back later with everything still open | **Hibernate**, then let the menu start Windows |
| Finish for the day | **Shut down** |
| Use Linux next | **Restart**, then pick Linux in the menu |

**Always use Restart before going to Linux.** With Fast Startup on, Shut down leaves Windows partly hibernated. If Linux writes to the Windows drives in that state, files can be damaged. The same applies after Hibernate.

Save important files before hibernating. Hibernate is not a backup.

## Undo

Put the old boot menu settings back (in Linux):

```bash
sudo cp /etc/default/grub.bak /etc/default/grub && sudo update-grub
```

Turn off Hibernate and Fast Startup (in Windows PowerShell):

```powershell
Start-Process powershell -Verb RunAs -ArgumentList '-NoProfile -Command "powercfg /hibernate off"'
```

## Troubleshooting

| Problem | What to do |
|---|---|
| Step 2 prints no name | Run `sudo grep "^menuentry" /boot/grub/grub.cfg` and look for the Windows line. Do not continue until you have found it. |
| `No such file or directory` or `update-grub: command not found` | This Linux is not Ubuntu, Mint or Debian, so the commands are different. Run `cat /etc/os-release` to see which one it is. |
| It still starts Linux | Run step 5 again. If the name is correct, run `sudo update-grub` and restart. |
| It starts Linux again after an update | The Windows entry may have a new name. Repeat steps 2, 4 and 5. |
| Linux opens a Windows drive as read-only | Windows was not fully closed. Start Windows, choose **Restart**, then pick Linux. Do not force the drive to open. |
