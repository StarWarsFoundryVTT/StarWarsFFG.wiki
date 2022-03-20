This page will describe how to use this system with Genesys.

##### Table of Contents
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-Started-with-Genesys#how-to-install>How to install
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-Started-with-Genesys#importing-data>Importing data
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-Started-with-Genesys#what-next>What next?

# How to install 
See the [Getting Started Page](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started) and follow the instructions in [Running Foundry](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started#running-foundry), [Installing Star Wars FFG](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started#installing-star-wars-ffg) and finally [Creating a World](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Getting-started#creating-a-world)

# Customizing your World for Genesys
After launching your world, go to `Game Setting`-->`Configure Game Settings`-->`System Setting`<br/>
Change the `Choose Dice Theme` to `genesys`<br/>
To set the Skill list follow the steps [here](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#how-do-i-change-the-default-skill-list)<br/>

![](https://i.imgur.com/9yz8P2A.png)

# Importing Data
Using Genesys allows you to create your own system and you may not have the list of Skills, Talents and adversaries.

For your setting, you may want to create your own list of skills, follow [this Wiki entry](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Creating-custom-skill-lists).

## Importing Genesys Adversaries data
You can import all of the NPCs listed on [Genesys Adversaries](http://genesysadversaries.dylanpetrusma.com/) as well. To do so:
1. Navigate to the [Github page](https://github.com/DPetrusma/genesys-adversaries/tree/GenesysVersion/main) (NOTE: the current version is in a `GenesysVersion/Develop` Branch and not in the Master Branch)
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