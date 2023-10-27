Installation for the Wabbajack Modlist is pretty straightforward and simple, as most of the necessary mods and files are included within the installation process of the Modlist.

## Preparing Game Installation

Thanks to the method that is used within this Modlist, there's not much you need to do to prepare your game other than having a clean game installation.

The way this Modlist manages direct root game files and mod files is by implementing a plugin for Mod Organizer called Root Builder, which directly injects any files that are meant to be inside of the Root folder such as ENBSeries. Further instructions can be found down below.

### Cleaning Game Files

1. Begin by (re)installing Skyrim AE, with all of the DLC.
2. After that, locate your MyGames SkyrimAE folder and delete all of the provided INIs inside of there.
    1. You can ignore this if you have other Modlists and instead make the INIs profile-specific
3. Launch the game via the Steam launcher to generate new INI files.

### Concerns for Default Game FIles

As many of you may be aware, many Wabbajack Modlists utilize a feature called Stock Game that prevents Modlists from overwriting the main directory of your game installation so you can simultaneously install multiple Modlists at once. This Modlist does not do that, instead it uses a plugin called **Root Builder**.

What **Root Builder** is, is it's a plugin that allows root directed files such as SKSE, ENBSeries, etc. to be directly or virtually implemented into the game folder without actually having to install it directly.

The benefits of this are as follows:

- Seamlessly integrate root files, such as SKSE, ENBseries and Presets directly into the game directory
- Installation of root mods like any other normal mod installation through Mod Organizer
- Simple enabling/disabling of root mods for further compatibility amongst other Modlists

The only downside to this is that you will have to Clear each Root Builder build every time you wish to switch to another Modlist. However if you're jumping Modlist to Modlist every day, you may as well settle down and build your own.

***If*** you would like to prevent this and go another step up, you can change the way Root Builder actually handles these files so you do not have to do this every time. This is not recommended, but will suffice if you wish to do so.

To simply make this change, go to the Root Builder plugin at the top of your Mod Organizer. Click **Root Builder > Root Builder**, then under **Mode** choose the USVFS + Links mode.

### Installing the Creation Kit

The Creation Kit is only necessary for my side of development, hence why it is required in the list. Nothing is needed to be done with it aside from installing it.

In Steam, type `Creation Kit` in your Library, locate the one for Skyrim and install on the same drive as your Skyrim installation.

## Wabbajack Installation

Download and install the Modlist via the [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/73801?tab=files) main file through the Wabbajack installer program.

I recommend using a folder structure similar to this:
```
Wabbajack (Make This)
┗ Downloads (Make This)
┗ Modlists (Make This)
  ┗ Fable Lore (Automatically Made by Wabbajack) 
    ┗ (Wabbajack Files Will Download Here)
```

Note that the installation of the Wabbajack Modlist ***REQUIRES*** to be installed on the same drive as your Skyrim AE installation, otherwise things will fail.

It is also highly recommended to ensure that your Skyrim AE installation is outside of any Windows Protected folders, I.E. **Program Files (x86)** and **Program Files**. Ideally, just simply install your games outside of your Windows installation drive.

Optionally, once you've got the Modlist installed, you can add a shortcut to the executable file inside of the Mod Organizer installation to directly launch the Modlist every time.

#### If you need a visual guide...

Check out this video by [Skoldire](https://www.youtube.com/@Skoldire) that gives a brief and quick demonstration on installing any Wabbajack modlist through the program.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=B8rRYK5bN4I" target="_blank"><img src="https://i.ytimg.com/vi/B8rRYK5bN4I/hq720.jpg?sqp=-oaymwEcCOgCEMoBSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLCK5E0b3iHiBQEknJ6gTF6onUfpMA" 
alt="Wabbajack Installation" width="1920" height="600" border="0" /></a>

### Building Root Files

The Modlist contains all of the necessary files for Skyrim AE to function with root files, such as SKSE, ENBSeries, etc.

While building root files manually is not necessary, it helps prevents any hiccups with Root Builder that may cause files to linger after closing the game. This way, it recognizes what needs to be removed when closing the game.

## Configuring Modlist

Once all the above is finished, go ahead and move onto the [next page](https://github.com/Rage-GitHub/Modding-Lounge/wiki/FL-Configuration) to configure any mod settings you may wish to tweak.