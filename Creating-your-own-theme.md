# Preparation
Start by opening GlowTool and clicking `Create Theme`.
Click `Extract New Theme`, GlowTool will create a new folder containing your system's assets, ready to edit.

Now, make sure you have a text editor you like and a graphics suite ready.

# Adding Application Icons

This is a pretty simple process, all you need is a `.png` and `.icns` file for each app. To make a `.icns` file, you can use an application like [icns creator](https://github.com/alptugan/icns-creator/tree/v3.6.3), this will make a `.icns` file which contains different sizes of your icon, all contained in one file.

To have full retina compatibility, your icon needs to be at least 256x256, preferably 1024x1024.

## Get the Bundle ID

To change the icon in the dock, you'll need the bundle ID. Open Terminal, paste `codesign -dr - ` (including the space on the end) and then drag the app into the window to insert the filename.

<img width=50% alt="image" src="https://github.com/user-attachments/assets/275021d8-8858-4164-9681-92cde2fd0aad" />

The bundle ID in this case would be `com.cdprojektred.cyberpunk.gog`.

## Adding the icons to the theme

Now that you have the bundle ID, we can get started. 

First we'll add the `.icns` file. This needs to match the name of the application, for example: to change the icon for System Settings, the filename would be `System Settings.icns`. Once it's renamed, add the file to the theme folder.

Now, onto the `.png` files. Add the full resolution version first, name it the bundle ID with @2x at the end, like `com.apple.systempreferences@2x.png` or `com.apple.MobileSMS@2x.png`. Now you need to add the lower resolution version, scale the image down to 128x128, and then name it just the bundle ID, such as `com.apple.MobileSMS.png`

It will look something like this in the end:

<img width=50% alt="image" src="https://github.com/user-attachments/assets/f46cc3f5-794a-410b-93d9-4d8aa44d3352" />

<img width=50% alt="image" src="https://github.com/user-attachments/assets/30282717-73b5-4b22-93bf-281e5460f98f" />

# settings.plist

| Name                        | Type       | Explanation                   |
|-----------------------------|------------|-------------------------------|
| gHideDecora                 | boolean    | hide title bar highlight      |
| gMicaTile                   | dictionary | tile mica                     |
| gMicaSlices                 | dictionary | mica slices                   |
| gColors                     | dictionary | color entries                 |
| gControlSpacing             | number     | traffic light spacing         |
| gHideWindowRim              | boolean    | self-explanatory              |
| gWindowShadowActiveRadius   | number     | self-explanatory              |
| gWindowShadowInactiveRadius | number     | self-explanatory              |
| gFontReplacements           | dictionary | font overrides                |
| gDockSlices                 | dictionary | Dock slices, similar to mica  |
| gDockTouchesGround          | boolean    | touch the ground dock!        |
| gDockBottom                 | integer    | height from bottom of screen  |
| gDockRight                  | integer    | distance from right of screen |
| gDockLeft                   | integer    | distance from left of screen  |
| gPatchAppearance            | boolean    | patch nsappearance option     |
| gMiniToolbar                | boolean    | small toolbars                |
| gTitlebarHeights            | integer    | title bar height              |

an example settings.plist is included in the basic theme