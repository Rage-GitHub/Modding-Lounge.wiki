# Thorough Instructions Before Beginning

Below is a comprehensive list of information you are required to follow/read while operating with this Modlist. Much of the information provided goes over setting up the Modlist efficientily and safely without any hiccups.

If you skip over any of these instructions, support for any issues you come across in the future while operating this Modlist may not be available.

## Cleaning Game Files

Modlists from Wabbajack generally require a clean installation of Fallout 4 and no mods installed whatsoever. For this reason, before you install anything, perform a clean installation of Fallout 4. To do so, follow these steps:

Locate your games directory, right-click the game folder and hit delete
Navigate to Documents > MyGames and delete the Fallout4 folder
Go back to your launcher, then reinstall Fallout 4.
Once it's installed, boot the game up and let the launcher load default values

It is highly recommended, if at all, required for you to install Fallout 4 outside of your C: drive and somewhere on another drive like an SSD or M.2. This will substantially help in load times, file redundancy and generally good practices.

## Installing the Modlist via Wabbajack

Now that you've performed a clean install for Fallout 4 and generated all of the necessary files, it's time to install the modlist itself.

To begin, go to the a new drive location (Same location to where Fallout 4 is installed), I.E. the base directory for a drive, create a new folder and call it whatever you please, Wabbajack ideally. Inside of that folder, download the Wabbajack tool itself and run it inside of that folder. Create a new folder inside of the Wabbajack directory and call it Modlists.

The folder structure should look as follows:

```BLANK
Wabbajack (Make This)
┗ Downloads (Make This)
┗ Modlists (Make This)
  ┗ Atomic Warfare (Automatically Made by Wabbajack) 
    ┗ (Wabbajack Files Will Download Here)
```

Now, launch Wabbajack and download the Wabbajack file from the Files tab on Nexus and click the Install From Drive button in Wabbajack. Locate the Wabbajack file and click open. Choose the install location inside of the Modlists folder you created above earlier. You can specify the download location for the wabbajack mods to install to another location if you choose. Once finished, hit the button to the right and it will begin downloading everything needed.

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
sStartingConsoleCommand=bat stealth;bat godrays;bat cl
```

## Enabling/Disabling Mods

Some mods within this modlist aren't entirely required, but recommended to fit with the modlist style. However, if these mods don't fit your needs or wants, you can simply disable them.

Find below the list of optional mods you can disable below:

- Fallout 4 HD Overhaul (Installation instructions found below, for adding to the modlist separately)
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

### Installing ShadowBoost [Optional, But Recommended]

ShadowBoost is a method of maintaining decent quality shadows with dynamic rendered distances to preserve framerate at a specified target. For this reason, we will be using it in our modlist. In the Modlist, I provide an already created ASI file for the Modlist so you don't have to, all you have to do is install the mod.

1. Visit the [ShadowBoost website](http://www.dev-c.com/fallout4/shadowboost/), and in the box at the bottom, click the Download button.
2. In your Mod Organizer, drag and drop the archive into the Downloads tab.
3. Install the mod, and at the popup for the incorrect Data folder structure screen, right-click on the `<data directory>` and click **Create new directory**. Name it Root
4. Drag and drop the files bin folder into the Root folder. Click okay and agree on the next screen.

## Building Root Directory Files [Important!]

Shipped with the Modlist is a plugin called Rootbuilder to maintain and store all Root files such as F4SE and ENB within the Mod Organizer file system without even having to install a single thing.

For this reason, every instance (Or Computer) has a different setup and requires this to be run before deploying and launching the game.

1. In Mod Organizer, click the Plugins dropdown (The puzzle piece), open the Root Builder dropdown and select Root Builder.
2. If there is currently a build, it will show three buttons lit up. Hit the **- Clear** button.
3. After that, click the **Build** button and then the **Sync** button. This will build the files to your game installation.
