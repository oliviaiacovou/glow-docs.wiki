# Preparation
Start by opening GlowTool and clicking `Create Theme`.
Click `Extract New Theme`, GlowTool will create a new folder containing your system's assets, ready to edit.

Now, make sure you have a text editor you like and a graphics suite ready.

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