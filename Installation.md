Installation for the Wabbajack Modlist is pretty straightforward and simple, as most of the necessary mods and files are included within the installation process of the Modlist.

## Preparing Game Installation

Thanks to the method that is used within this Modlist, there's not much you need to do to prepare your game other than having a clean game installation.

The way this Modlist manages direct root game files and mod files is by implementing a plugin for Mod Organizer called Root Builder, which directly injects any files that are meant to be inside of the Root folder such as ENBSeries. Further instructions can be found down below.

### Cleaning Game Files

1. Begin by (re)installing Fallout 4, with all of the DLC.
2. After that, locate your MyGames Fallout4 folder and delete all of the provided INIs inside of there.
    1. You can ignore this if you have other Modlists and instead make the INIs profile-specific
3. Launch the game via the Steam launcher to generate new INI files.

### Concerns for Default Game FIles

As many of you may be aware, many Wabbajack Modlists utilize a feature called Stock Game that prevents Modlists from overwriting the main directory of your game installation so you can simultaneously install multiple Modlists at once. This Modlist does not do that, instead it uses a plugin called **Root Builder**.

What **Root Builder** is, is it's a plugin that allows root directed files such as F4SE, ENBSeries, etc. to be directly or virtually implemented into the game folder without actually having to install it directly.

The benefits of this are as follows:

- Seamlessly integrate root files, such as F4SE, ENBseries and Presets directly into the game directory
- Installation of root mods like any other normal mod installation through Mod Organizer
- Simple enabling/disabling of root mods for further compatibility amongst other Modlists

The only downside to this is that you will have to Clear each Root Builder build every time you wish to switch to another Modlist. However if you're jumping Modlist to Modlist every day, you may as well settle down and build your own.

***If*** you would like to prevent this and go another step up, you can change the way Root Builder actually handles these files so you do not have to do this every time. This is not recommended, but will suffice if you wish to do so.

<details>
  <summary>Changing Root Builder Mode</summary>

To simply make this change, go to the Root Builder plugin at the top of your Mod Organizer. Click **Root Builder > Root Builder**, then under **Mode** choose the USVFS + Links mode.

![Root Builder Mode](https://cdn.discordapp.com/attachments/1006009070953713755/1012332780107087963/unknown.png)

</details>

## Wabbajack Installation

Download and install the Modlist via the [Nexus Mods](https://www.nexusmods.com/fallout4/mods/54871?tab=files) main file through the Wabbajack installer program.

I recommend using a folder structure similar to this:
```
Wabbajack (Make This)
┗ Downloads (Make This)
┗ Modlists (Make This)
  ┗ Atomic Warfare (Automatically Made by Wabbajack) 
    ┗ (Wabbajack Files Will Download Here)
```

Note that the installation of the Wabbajack Modlist ***REQUIRES*** to be installed on the same drive as your Fallout 4 installation, otherwise things will fail.

It is also highly recommended to ensure that your Fallout 4 installation is outside of any Windows Protected folders, I.E. **Program Files (x86)** and **Program Files**. Ideally, just simply install your games outside of your Windows installation drive.

Optionally, once you've got the Modlist installed, you can add a shortcut to the executable file inside of the Mod Organizer installation to directly launch the Modlist every time.

### Building Root Files

The Modlist contains all of the necessary files for Fallout 4 to function with root files, such as F4SE, ENBSeries, etc.

It is ***REQUIRED*** that you build these root files before proceeding, otherwise issues may arise once you start to try and play.

1. Inside of the Modlist Mod Organizer installation, click the Puzzle Piece dropdown and click Root Builder.
2. In the list for Root Builder, click the Build button.

  ![Root Builder](https://cdn.discordapp.com/attachments/1006009070953713755/1011807258704879726/unknown.png)

Any time you are finished running this Modlist and wish to switch to another one of the same game type, simply come back to this menu and click Clear.


## Changing INI Core Count Variable

There is a core count variable called `iNumHWThreads=6` set within the **Fallout4Custom.ini** file under the `[General]` section. Change this value to the amount of PHYSICAL cores your have, I.E. if it's a 6 Core 12 Thread CPU, you set the value to 6 and not 12. 

This can help accelerate script loading as well as rendering assets needed rendered from the GPU, allowing for more optimal performance.

## Optimizing INIs to Your Hardware

Generally, INIs are shipped with predefined variables. For this case, the modlist is shipped with the High preset defined by BethINI. This can be changed if you can not run the BethINI High preset. 

With Mod Organizer closed, launch open BethINI (This guide assumes you have preemptively installed BethINI as per the requirements) In the setup tab, make sure all of the locations are pointed to the correct directory, I.E. the INI path to your **Documents > MyGames > Fallout4** folder. 

In BethINI, set the resolution to your current display's resolution, choose the Preset given by default when you launch the Fallout 4 Launcher, and hit Recommended Tweaks. Ensure that **Load Loose Files** and **Enable File Selection** are ticked on. Save and Exit.

Make sure that in the Fallout4Custom.ini, which can be edited from Mod Organizer using the INI Editor in the Puzzle Piece Dropdown, that these values match as follows:

```INI
[Decals]
bDecals=1
bSkinnedDecals=1
uMaxSkinDecalPerActor=5
uMaxSkinDecals=10

[Display]
bDynamicObjectQueryManager=1 
bMultiThreadedRendering=1 
bMultiThreadedAccumulation=1 
bMultiThreadedRenderingUNP=1
fSAOBias=0.6
fSAOIntensity=7.1
fSAORadius=108.2

[General]
iTextureDegradeDistance0=1600
iTextureDegradeDistance1=3000
iTextureUpgradeDistance0=1200
iTextureUpgradeDistance1=2400
sStartingConsoleCommand=bat godrays;bat cl
```

## Enabling/Disabling Mods

Some mods within this modlist aren't entirely required, but recommended to fit with the modlist style. However, if these mods don't fit your needs or wants, you can simply disable them.

Find below the list of optional mods you can disable below:

- FallUI Collection (If you disable the Item Sorter mod, disable the Inventory one as well)
- LC and CC Texture Mods (No need to rebuild LODs or anything, just disable them)
- LevelUpMenuEx
- PipBoyTabs
- Thaylar's Armor and Clothing Enhanced
- Uneducated Shooter (Disable within Mod Organizer)

### Installing Fallout 4 HD Overhaul by Luxor [Optional]

As many of you know, FO4HD Overhaul is an extremely large and ambitious project by Luxor providing retextures of ***EVERY*** item in the game, from caps to skyscrapers. Of course, the download size, requirements to run it, and sheer overhaul from this mod may not suit everyones wants or needs. For this reason, as of Version 1.2.0 of the modlist, I've excluded it as a separate step of installation for the Modlist.

With the Modlist, comes pregenerated LOD files for the current state of the Modlist. If you plan on installing FO4HD Overhaul, you will have to, instead run and generate new LOD files for it.

After you've succesfully downloaded and installed the Modlist, install any of the FO4HD Overhaul files you wish to use. This can be done easily by preemptively seting the Download location during the Wabbajack Modlist installation to a folder where the archives are already present, with meta data files, or by simply dragging and dropping those archives into the Downloads tab of Mod Organizer.

#### Generating LOD Files

1. Witihin the LODGeneration mod at the bottom of the list in the left pane, open the folder for that in File Explorer and delete the Textures and Meshes folders.
2. In the executables list, select xLODGenx64 and let it start up. (This step assumes you've preemptively installed xLODGenx64 and added it as an executable)
3. In the Worldspaces list, right-click and hit Select All
4. In Luxor's LOD Generation Guide, thank you Luxor, match your LOD Generation settings to the ones provided on the [Nexus Page](https://www.nexusmods.com/fallout4/mods/49362)
5. Once everything's ready to go, hit Generate. Give or take about 30 minutes to complete the generation.
6. Now close the program, and in your Overwrite folder, drag and drop the Textures and Meshes folder into the LODGeneration mod folder.
