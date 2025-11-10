**_Written by allannyholm_**

In **System Settings** find the General -> Login Items and Extensions section. Disable `ammonia` via slider

Then afterwards in Terminal do this
`sudo rm /Library/LaunchDaemons/com.bedtime.ammonia.plist && sudo rm -rf /private/var/ammonia/ && sudo reboot `

_**Or simply all the things in Terminal:**_

`sudo launchctl unload /Library/LaunchDaemons/com.bedtime.ammonia.plist && sudo rm /Library/LaunchDaemons/com.bedtime.ammonia.plist && sudo rm -rf /private/var/ammonia/ && sudo reboot `

**This ^will first unload the ammonia daemon from login, delete the ammonia folder and reboot your Mac all at once**

If you also are determined to delete the themes folder you'll have to do this:

`sudo launchctl unload /Library/LaunchDaemons/com.bedtime.ammonia.plist && sudo rm /Library/LaunchDaemons/com.bedtime.ammonia.plist && sudo rm -rf /private/var/ammonia/ && sudo rm -rf /Library/GlowThemes/ && sudo reboot`
 
**This ^ will first unload the ammonia daemon from login, delete the ammonia folder and the GlowThemes folder and reboot your Mac all at once. You won't be notified for each individual task and you'll have no option to opt out of the process because it's a quick one off command with all the things.**

The GlowTool itself can be deleted after the reboot with just AppCleaner or move to Trash

You'll want the reboot command there otherwise you'll leave the whole system hung up.