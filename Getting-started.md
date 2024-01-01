##### Table of Contents
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started#running-foundry>Running Foundry
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started#installing-star-wars-ffg>Installing Star Wars FFG
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started#creating-a-world>Creating a world
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started#importing-oggdude-data>Importing OggDude data
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started#importing-star-wars-adversaries-data>Import Star Wars Adversaries data
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started#what-next>What next?

# Running Foundry
This implementation of Star Wars FFG is intended to be used with [Foundry Virtual Tabletop](https://foundryvtt.com/).  You have two major options for how to run it (both of which require purchasing Foundry):
1. Self-hosted, e.g. on your computer
2. The Forge

Running Foundry in The Forge [costs money](https://forge-vtt.com/plans) but abstracts away the need for setting up the software and making it accessible to your players, while self-hosting the software gives complete control over the assets and costs nothing extra, but requires you to be more hands-on.

The official Foundry wiki has [more information](https://foundryvtt.wiki/en/setup) about how to perform the actual setup.

# Installing Star Wars FFG
Once you have a copy of Foundry up and running, you'll need to install the game system. To do so, follow these steps:
1. Select `Game Systems`
2. Select `Install System`
3. Search for "star wars"
4. Select `Star Wars FFG system for Foundry VTT`
5. Click `Install`

![](https://i.imgur.com/C4jbdEb.png)

# Creating a world
Now that the system is installed, you'll need to create a world. Head back to `Game Worlds`, click `Create World`, and make sure you select `Star Wars FFG` from the `Game System` drop down.

![](https://i.imgur.com/cVeaPos.png)

# Importing Data
Because the content of FFG Star Wars is copyrighted, you'll need to fill content in yourself.  To assist in this, the developers have created several tools which permit you to import data from other, more commonly used tools.

## Importing OggDude data
To import the vast majority of item data, you can use the [OggDude](https://www.swrpgcommunity.com/gm-resources/apps-dice-utilities/oggdudes-generator) dataset importer.
1. From within your world, select `Game Settings`
2. Click `Configure Settings`
3. Select `System Settings`
4. Click `OggDude Dataset Importer`
5. ZIP up the `Data` folder of your OggDude Character Generator (picture below)
6. Select your zipped *data* file using the "Choose File" file picker
7. Click `Load File`
8. Select the types of things you'd like to import
9. Click `Start Import`

The resulting data is added to a series of Compendiums. 

![The Data file zipped](https://i.imgur.com/rfQPJss.png)

![Imported Data](https://i.imgur.com/S7uopaX.png)
 
**Note**

If any of the compendiums are blank it also usually means there is an issue with your dataset, but if on the dev branch it could also be a bug, bring it up in the Discord channel.

**Another Note**

Do NOT lock the imported compendiums. If you do so, you will not be able to import PCs or NPCs from OggDude's.


## Importing Star Wars Adversaries data
You can import all of the NPCs listed on [Star Wars Adversaries](http://swa.stoogoff.com/) as well. To do so:
1. Navigate to the [Github page](https://github.com/stoogoff/sw-adversaries)
1. Click the green `Code` button and select `Download ZIP`
1. From within your world, select `Game Settings`
1. Click `Configure Settings`
1. Select `System Settings`
1. Select `SW Adversaries Importer`
1. Select the ZIP you downloaded in step 2
1. Click "Start Import"

**NOTE**

Because this adversaries data is not set up to use OggDude data, the adversaries imported will not have any items from those compendiums, so if there is a typo in the adversaries data, it will show up.

## What next?
Now that you've got gear, skills, NPCs, etc, you might be wondering what you should do next. Recommended next steps:
1. [Create the critical tables](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Creating-Critical-Tables)
1. Create custom items
1. Begin collecting [assets and artwork](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/assets)

It may be helpful to create custom items with +1 soak, +2 soak, etc to quickly correct NPCs which didn't import correctly (you can then drag these items onto the appropriate NPCs so they have the correct soak without having to search for an item which gives that amount of soak.)