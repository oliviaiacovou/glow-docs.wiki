# Preparation

**Backup your current system.**

It is necessary to disable both System Integrity Protection (SIP) and Library Validation (but you don’t have to disable authenticated-root).

## 1. Boot into recovery

### For **Silicon based (ARM)** systems:

Restart with macOS Recovery System (by holding the Touch ID button during startup until “Continue holding for startup options…” appears).
After a while, choose “Options…”, click “Continue”, select your admin user, click “Next” and confirm with the corresponding password.

### For **Intel** based systems: 

Restart with macOS Recovery System by holding down [Command] + [R].

## 2. Disabling SIP 

Select (from the menu bar) Utilities > Terminal and enter the command: `csrutil disable` in order to disable SIP.
Restart your computer for the changes to take effect and to exit macOS Recovery System.


# Add NVRAM option (for Apple Silicon machines only)

If using an Intel machine, you can skip this step.

Open Terminal and type `sudo nvram boot-args=-arm64e_preview_abi` then press enter. Changes will not take effect until after a reboot

# Installing Ammonia

Because Glow actually tweaks the system, you need to install a so-called tweak manager to enable this. In this case you have to install Ammonia first using the dedicated installer, which you can download [here](https://github.com/CoreBedtime/ammonia/releases).

Simply open the pkg and install.

# Installing Glow

Glow tweaks a set of elements, which are basically part of macOS. You can download the latest installer for Glow (glow.pkg) from [the Discord server](https://discord.gg/wY6qYxz9rq) in the `glow-download` channel.
Double-click on the downloaded Installer and follow the designated steps.
Finally restart your system again.


# Checking installation

Before you start to use Glow, it is advisable to check whether all necessary settings and components have been installed correctly.
Within /private/var you should see a folder with the name “ammonia”.
If that is not present, try to redo all steps indicated above.

# Installing your first theme

Now you've got everything setup, you need to download a theme! There's a few in the Discord to choose from, pick one you like and download it. 

Head to /Library/GlowThemes/ and extract the theme there into it's own folder. That's it!

Now go to GlowTool and select the theme, it'll restart your session and close all your currently open applications in order to load the theme.
