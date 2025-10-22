In order to make themes that look like older Mac OS versions, you'll need the assets (graphics, images, icons etc.) from your target version. It's not a simple task, and a lot of them won't be hi-res enough for modern screen resolutions so they'll need work.

Unfortunately I don't have all the answers for where you can find everything, but I have some pointers and tips to help.

# The Process

All of these files will need extracting in some way, if you have access to hardware running your target version then that will be a big help, and be useful as a reference. Get some way of transferring files ready, it may be useful to use target disk mode if possible.

## File Types

Get familiar with these files, you will see them a lot! Below are the most common types and how to work with them.

### .pkg

Used for installer files, no extra software needed to open these up. 

1. Right click on the file and click `Show Package Contents` (if that button doesn't show then you will need to use **unpkg** to extract it). 
2. Open the Contents folder, find the `Archive.pax.gz` file and move it where you want the files extracted
3. Extract the .gz file, and then extract the .pax file inside.

Now whatever you're looking for inside the .pkg file will be available to find.

### .rsrc

These resource files contain extra data for an application, and often has assets that we need. They're very unusual files compared to what you will normally see, so you can't just use regular tools. **ResForge** works great for .rsrc files and is very easy to use.

<img width=50% alt="image" src="https://github.com/user-attachments/assets/f714934e-d4e3-4057-805a-edb2c5bc9b57" />

### .app

Application files (which are actually just folders) can have many things inside, most commonly icons and UI elements. To open these you just need to right click and select `Show Package Contents`.

### .icns

These files contain different sizes of icons, usually an application icon. You can open these with Preview but it's a lot easier to use icon-extractor if you have more than one file to extract. An example of a batch command: `icon-extractor batch /Applications -o ~/Desktop/icons --save-icns` (the --save-icns is important, you'll need them for your theme).

# Tools

### [unpkg](https://unpkg.com)

### [ResForge](https://github.com/andrews05/ResForge)

### [icon-extractor](https://github.com/xupeng/icon-extractor)