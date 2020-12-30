##### Table of Contents
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/helpful-macros#create-critical-injuries-tables>Create critical injuries table
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/helpful-macros#create-critical-hits-table>Create critical hits table
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/helpful-macros#roll-critical-injuries-from-a-table>roll-critical-injuries-from-a-table
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/helpful-macros#generate-random-number-of-credits-for-players>Generate credit amount for players
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/helpful-macros#auto-rename-combat-slots>Auto-rename combat slots

# Create critical injuries table
**Note that this requires creating (or importing) *non-compendium* `Critical Injury` items manually, with valid min/max values**
Once you've created the critical injury items, you can create a rollable table using this Macro.
```javascript
let critdamagevalues = game.items.filter(item => item.data.type === "criticalinjury");

let sorted = critdamagevalues.sort((a,b) => { return a.data.data.min < b.data.data.min ? -1 : a.data.data.min > b.data.data.min ? 1 : 0});

let rollresults = sorted.map(item => { return { type: 1, img: item.data.img, collection: "Item", weight: 1, range: [item.data.data.min, item.data.data.max], resultId: item.data._id, text: item.data.name }});

RollTable.create({ name: "Critical Injuries", results: rollresults, formula: "1d100" })
```

# Create critical hits table

You can do the same as above, but for critical hits:
```javascript
let critdamagevalues = game.items.filter(item => item.data.type === "criticaldamage");

let sorted = critdamagevalues.sort((a,b) => { return a.data.data.min < b.data.data.min ? -1 : a.data.data.min > b.data.data.min ? 1 : 0});

let rollresults = sorted.map(item => { return { type: 1, img: item.data.img, collection: "Item", weight: 1, range: [item.data.data.min, item.data.data.max], resultId: item.data._id, text: item.data.name }});

RollTable.create({ name: "Critical Damage", results: rollresults, formula: "1d100" })
```

# Roll Critical Injuries From a Table
If you create a valid table with **non-compendium** critical injuries (described above), you can use this macro:
```javascript
const tables = game.tables.map(table => {
  return `<option value="${table.data._id}">${table.data.name}</option>`
})
let d = new Dialog({
  title: "Critical Roll",
  content: `<p>Select table and modifier</p>
    <div class="grid grid-2col">
      <div>Modifier: 
        <input name="modifier" class="modifier" style="width:50%" type="text" placeholder="0" data-dtype="String" />
      </div>
      <div>
        Table: <select class="crittable">${tables.join("")}</select>
      </div>
    </div>`,
  buttons: {
    one: {
      icon: '<i class="fas fa-check"></i>',
      label: "Roll Critical",
      callback: (html) => {
        let modifier;
        modifier = parseInt(html.find(".modifier").val(), 10);
        if(isNaN(modifier)) {
          modifier = 0;
        }
        const table = html.find(".crittable :selected").val();
        const critRoll = new Roll(`1d100 + ${modifier}`);
        const tableResult= game.tables.get(table).draw({roll: critRoll, displayChat: true});
      }
    },
    two: {
      icon: '<i class="fas fa-times"></i>',
      label: "Cancel",
      callback: () => console.log("Chose Two")
    }
  },
  default: "two",
  close: () => console.log("This always is logged no matter which option is chosen")
});
d.render(true);
```

If done correctly, the macro should present a dialog that looks like this:

![](https://i.imgur.com/3Khpffj.png)

And the result should look like this:

![](https://i.imgur.com/PBLkG3N.png)

The resulting injury can be dragged onto the character sheet to apply it:

![](https://i.imgur.com/dj9Rnsz.png)

# Generate random number of credits for players

Taken from https://github.com/saethone/SWFFGSMacros.

>This macro generates a random number of credits for your party. It will allow you to enter about how many credits you want to give each player and the number of players in your party (I set these at 25 and 4 by default, as I figure most mooks will have 100 credits or so on them), but of course you can change these values by editing line 3.
>
>I then randomized that number between about half to 1.25 of what you entered just to give it a little bit of randomness - but ensures it'll always end up as a whole number. It then multiplies that number by however many players you have, lets them know how many total credits they found, and how many credits that is per player in the chat.

```javascript
let d = new Dialog({
    title: "Random Credits",
    content:'<p>Enter a rough number of credits per player, and the total number of players</p><div>Credits: <input name="credits" class="credits" style="width:40%" type="text" value="25" data-dtype="String" /></div><div>Players: <input name="players" class="players" style="width:40%" type="text" value="4" data-dtype="String" /></div>',
    buttons: {
     one: {
      icon: '<i class="fas fa-check"></i>',
      label: "Roll Credits",
      callback: (html) => {
         let credits;
         credits =(parseInt(html.find(".credits").val(), 10));
         if (isNaN(credits)) {credits = 0;}
         let players;
         players = parseInt(html.find(".players").val(), 10);
         if (isNaN(players)) {players = 1;}
         let lowcredits;
         lowcredits = credits * .5;
         let highcredits;
         highcredits = credits * 1.25;
         credits = (Math.floor(Math.random() * (highcredits, lowcredits+1)) + lowcredits);
         credits = Math.ceil(credits/players)*players;
         let creditstotal;
         creditstotal = credits * players;
         let message;
         let chatData;
         message = '<div>The players found <span style="font-weight:bold; background:#FFFF99">' + creditstotal + '</span> Credits! Thats <span style="font-weight:bold; background:#FFFF99">' + credits + '</span> for each of the <span style="font-weight:bold; background:#FFFF99">' + players + '</span> players.</div>';
         chatData = { 
             user:game.user.id,
             speaker:game.user,
             content:message
         };
         ChatMessage.create(chatData, {});
       }
     },
 two: {
    icon: '<i class="fas fa-times"></i>',
    label: "Cancel",
    callback: () => console.log("Closed Credits")
     }   
   },
   default: "two",
   close: () => console.log("This always is logged no matter which option is chosen")
 });
 d.render(true);
```

# Auto-rename combat slots
1. Create the macro included below, *being careful to update the paths to your image files*
    * **BE SURE TO NAME THIS MACRO `COMBAT`**
1. Install the [VTT Hook Macros](https://foundryvtt.com/packages/launchmacro/) module if it isn't already installed
1. Create a journal entry called `Hook Macros` (this is case sensitive)
1. Set the contents of the journal entry to `@Hook[renderCombatTracker] @Macro[Combat]`
1. Your combat tracker will now auto-update names and icons

```
const cmbt = game.combat;
function hasPlayer(c){
    if(c.actor.token.data.disposition === 1)
        return {_id: c._id,img: "assets/shadowrun/portraits/shilouette/PC.png",name:"PC"}
    else
        return {_id: c._id,img: "assets/shadowrun/portraits/shilouette/NPC.png",name:"NPC"}
}
let updates = {};
updates= cmbt.data.combatants.map(c => { return hasPlayer(c)});
cmbt.updateEmbeddedEntity("Combatant", updates);
```
Note that you'll get a syntax error if you run the macro without an active combat.