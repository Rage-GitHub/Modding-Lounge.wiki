Installation for the Wabbajack Modlist is pretty straightforward and simple, as most of the necessary mods and files are included within the installation process of the Modlist.

## Preparing Game Installation

Thanks to the method that is used within this Modlist, there's not much you need to do to prepare your game other than having a clean game installation.

The way this Modlist manages direct root game files and mod files is by implementing a plugin for Mod Organizer called Root Builder, which directly injects any files that are meant to be inside of the Root folder such as ENBSeries. Further instructions can be found down below.

### Cleaning Game Files

1. Begin by (re)installing Fallout: New Vegas, with all of the DLC.
2. After that, locate your MyGames Fallout: New Vegas folder and delete all of the provided INIs inside of there.
    1. You can ignore this if you have other Modlists and instead make the INIs profile-specific
3. Launch the game via the Steam launcher to generate new INI files.

### Concerns for Default Game Files

As many of you may be aware, many Wabbajack Modlists utilize a feature called Stock Game that prevents Modlists from overwriting the main directory of your game installation so you can simultaneously install multiple Modlists at once. This Modlist does not do that, instead it uses a plugin called **Root Builder**.

What **Root Builder** is, is it's a plugin that allows root directed files such as NVSE, ENBSeries, etc. to be directly or virtually implemented into the game folder without actually having to install it directly.

The benefits of this are as follows:

- Seamlessly integrate root files, such as NVSE, ENBseries and Presets directly into the game directory
- Installation of root mods like any other normal mod installation through Mod Organizer
- Simple enabling/disabling of root mods for further compatibility amongst other Modlists

The only downside to this is that you will have to Clear each Root Builder build every time you wish to switch to another Modlist. However if you're jumping Modlist to Modlist every day, you may as well settle down and build your own.

***If*** you would like to prevent this and go another step up, you can change the way Root Builder actually handles these files so you do not have to do this every time. This is not recommended, but will suffice if you wish to do so.

To simply make this change, go to the Root Builder plugin at the top of your Mod Organizer. Click **Root Builder > Root Builder**, then under **Mode** choose the USVFS + Links mode.

### Patching Game Executables

Before beginning any sort of modding, patching your games executables to 4GB is necessary, that way the game can run properly with certain mods.

To begin:

1. Download and extract [4GB Patcher](https://www.nexusmods.com/Core/Libs/Common/Widgets/DownloadPopUp?id=1000075100&game_id=130) from Nexus anywhere on your computer.
2. Drag and drop the executable in the extracted contents to your games folder.
3. In your games folder, right-click the **FNVpatch.exe** and **Run as administrator**

## NVHR Installation

New Vegas Heap Replacer is a quintessential mod for accomplishing a properly modded Fallout: New Vegas experience. To perform this, began by:

1. Download and extract [NVHR](https://www.nexusmods.com/newvegas/mods/69779) anywhere on your computer.
2. In your Fallout: New Vegas game folder, drag and drop the contents of NVHR into it.
3. On game boot-up you should notice a command prompt pop-up, that indicates it is now properly loaded.

## Wabbajack Installation

Download and install the Modlist via the [Nexus Mods](https://www.nexusmods.com/fallout4/mods/54871?tab=files) main file through the Wabbajack installer program.

I recommend using a folder structure similar to this:
```
Wabbajack (Make This)
┗ Downloads (Make This)
┗ Modlists (Make This)
  ┗ Wasteland Prospects (Automatically Made by Wabbajack) 
    ┗ (Wabbajack Files Will Download Here)
```

Note that the installation of the Wabbajack Modlist ***REQUIRES*** to be installed on the same drive as your Fallout: New Vegas installation, otherwise things will fail.

It is also highly recommended to ensure that your Fallout: New Vegas installation is outside of any Windows Protected folders, I.E. **Program Files (x86)** and **Program Files**. Ideally, just simply install your games outside of your Windows installation drive.

Optionally, once you've got the Modlist installed, you can add a shortcut to the executable file inside of the Mod Organizer installation to directly launch the Modlist every time.

### Building Root Files

The Modlist contains all of the necessary files for Fallout: New Vegas to function with root files, such as NVSE, ENBSeries, etc.

While building root files manually is not necessary, it helps prevents any hiccups with Root Builder that may cause files to linger after closing the game. This way, it recognizes what needs to be removed when closing the game.

## Configuring Modlist

Once all the above is finished, go ahead and move onto the [next page](https://github.com/Rage-GitHub/Modding-Lounge/wiki/WP-Configuration) to configure any mod settings you may wish to tweak.