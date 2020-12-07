##### Table of Contents
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/helpful-macros#create-critical-injuries-tables>Create critical injuries table
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/helpful-macros#create-critical-hits-table>Create critical hits table
* <a href=https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/helpful-macros#roll-critical-injuries-from-a-table>roll-critical-injuries-from-a-table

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