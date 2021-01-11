##### Table of Contents
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#why-cant-i-set-species-specialization-or-career>Why can't I set species, specialization, or career?
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#how-do-i-use-the-dev-branch>How do I use the dev branch?
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#how-do-i-manually-roll-dice>How do I manually roll dice?
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#how-do-i-include-dice-symbols-in-journals>How do I include dice symbols in journals?
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#how-does-initiative-work>How does Initiative work?  It's supposed to say PC or NPC slot!
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#how-do-i-import-a-new-skill>How do I import a new skill?
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#how-do-i-change-the-default-skill-list>How do I change the default skill list?
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#how-do-i-manage-minion-groups-as-vehicles-eg-a-group-of-tie-fighters>How do I manage minion groups as vehicles, e.g. a group of TIE fighters?
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/FAQ#help-items-dont-have-special-qualities-linked-anymore>Help! Items don't have special qualities linked anymore

# Why can't I set species, specialization, or career?
These are drag-and drop fields - you don't type anything. Instead, you must drag e.g. a species which has already been created onto the character sheet.

# How do I use the dev branch?
The Dev Branch requires 0.7.x version of Foundry (currently in Alpha Release as on 9/28/2020)

WARNING!! This Foundry release is/can be unstable, most if not all modules may not be supported, you're on your own essentially.  You use it at your own risk!

1.  BACKUP any worlds you want to be able to still use on the stable version of Foundry
2.  If you have not updated Foundry to 0.7.x, do so now.
3.  Go to the git hub page and switch the branch from `master` to `dev`
4.  Click the green `Code` button and select `Download zip`
5.  Unzip the zip file and copy the contents from the `StarWarsFFG-dev` into the Foundry user data folder `/Data/systems/starwarsffg`

You are now ready to embark on the dangerous journey of living on the edge with the latest development code.

NOTE!  This WILL break, it is NOT recommended to use this version in your regular gaming sessions.  

There are usually fixes every 1-3 days, so to get the updated dev branch code follow the same steps.

If you need additional help install the dev branch, see this video [https://www.youtube.com/watch?v=1zVldcdQAF4](https://www.youtube.com/watch?v=1zVldcdQAF4) or ask in the Foundry Discord, starwars-ffg channel.


# How do I manually roll dice?

To roll Narrative Dice use the command:

`/roll #d<narrative die type>`

Narrative Die Types

|Type|Die Color|Code|
|-|-|-|
|Ability|green|a|
|Boost|blue|b|
|Challenge|red|c|
|Difficulty|purple|d|
|Force|white|f|
|Proficiency|yellow|p|
|Setback|black|s|

These can be strung together to create complex dice pools.

`/roll 1da + 1dp + 3dd`

Rolls 1 Ability 1 Proficiency and 3 difficult dice.

# How do I include dice symbols in journals?
To add the dice and symbols to text within the system, we use the same codes and OggDude's character generator.  They are:

|Description|Code|
|-|-|
|Ability Die|[ABILITY] or [AB]  |
|Advantage Symbol|[ADVANTAGE] or [AD] |
|Boost Die|[BOOST] or [BO] |
|Challenge Die|[CHALLENGE] or [CH]  |
|Dark Side Pip Symbol|[DARK] or [DA]  |
|Despair Symbol|[DESPAIR] or [DE]|  
|Difficulty Die|[DIFFICULTY] or [DI]  |
|Force Point Symbol|[FORCEPOINT] or [FP]  |
|Failure Symbol|[FAILURE] or [FA]|
|Force Die|[FORCE] or [FO] |
|Light Side Pip Symbol|[LIGHT] or [LI]  |
|Proficiency Die|[PROFICIENCY] or [PR]  |
|Remove Setback Die Symbol|[REMSETBACK] or [RS]  |
|Restricted Symbol|[RESTRICTED] or [RE]  |
|Setback Die|[SETBACK] or [SE]  |
|Success Symbol|[SUCCESS] or [SU]  |
|Threat Symbol|[THREAT] or [TH]  |
|Triumph Symbol|[TRIUMPH] or [TR]  |
|Add Difficulty Symbol|[ADDDIFFICULTY] or [DD]  |
|Upgrade Difficulty Symbol|[UPDIFFICULTY] or [UD]  |
|Cancel Threat Symbol|[CANTHREAT] or [CT]  |

# How does Initiative work?

The current core Foundry (v0.7.x) does not support generic initiative slots.  There is a macro that was provided by a community user that will rename the slots to PC or NPC.  NOTE!  This does not change the token attached to each slot, but it does change the name of the slot.
```
const cmbt = game.combat;
function hasPlayer(c){
    if(c.actor.hasPlayerOwner)
    return {_id: c._id,img: "icons/svg/mystery-man.svg",name:"PC"}
    else
    return {_id: c._id,img: "icons/svg/mystery-man-black.svg",name:"NPC"}
}
let updates = {};
updates= cmbt.data.combatants.map(c => { return hasPlayer(c)});
cmbt.updateEmbeddedEntity("Combatant", updates);
```

# How do I import a new skill?
1. Open the configuration settings window.
1. Select System Settings
1. Locate the Skill List Importer and click the button.
1. You will be prompted to select a `*.json` file for upload.
1. See [this page](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Creating-custom-skill-lists) for file schema
1. Click `Start Import`
1. The file will upload and the page will refresh to load the new skill set, it is not selected by default so please follow the directions above to select the new skill set.

# How do I change the default skill list?
1. Open the configuration settings window.
1. Select System Settings
1. Locate the `Change Skill` Theme option drop down.
1. Select a new Skill Set theme and then click save. (There are two default ones `starwars` and `genesys`)
1. Creating a new character should now display the new skills set.

# How do I manage minion groups as vehicles, e.g. a group of TIE fighters?
General consensus is currently to use a TIE token per fighter in the minion group and then have a minion group of pilots defined in Foundry for actually rolling. If one of the TIEs is destroyed, you update the pilot group to reflect 1 fewer pilots being alive.

# Help! Items don't have special qualities linked anymore
You need to import item qualities at the same time as weapons, gear, and armor (even if you already have item qualities imported).

# Is there an Oggdude Dataset with all the information filled in that I can import?
Detailed information about Items, Careers, Species, etc. is the IP of Asmodee (parent company of Fantasy Flight Games and Edge Studios), and there exist no license or permission to distribute this content. As such, distribution of any full dataset such as that would be illegal and against the Foundry TOS. Please do not ask for, provide, or discuss such information on the Foundry discord or on this Github.
