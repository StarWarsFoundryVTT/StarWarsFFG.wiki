# Create Critical Injuries Items

To create critical injury items.
1. In Foundry, navigate to the item panel on the right side.
2. Click Create Folder, and name it Critical Injuries.
3. Click the Feather to the right of the folder name OR click Create Item.
4. In "name" enter the name of the critical injury (e.g. "Stunned")
5. Change "type" to criticalinjury.
6. Set "Folder" to Critical Injury.
7. Click "Create New Item".

![](https://i.imgur.com/Araalgp.png)

8. On the new item screen, under "D100 Roll" write the lower and upper threshold for the injury  (e.g. 31 and 35).
9. Select the severity of the injury from the drop down.
10. Add a description explaining the effects of the injury.

![](https://i.imgur.com/BXfyo6A.png)

Repeat steps 3-10 until you have created one item for each critical injury result.

# Create the Critical Injuries Table

Once you have created all of your critical injuries, you will use a macro to create the damage table.

To do this:

1. In the bottom left corner of the screen, next to the macro bar, click the folder icon.
2. This opens the **Macro Directory**, from here click Create Macro.
3. In the Create Macro Command window, name you macro "table gen" give it the type "script" and click "Create New Macro Command".

![](https://i.imgur.com/NDrWvPg.png)

4. Copy and paste the following into "Command"

```javascript
let critdamagevalues = game.items.filter(item => item.data.type === "criticalinjury");

let sorted = critdamagevalues.sort((a,b) => { return a.data.data.min < b.data.data.min ? -1 : a.data.data.min > b.data.data.min ? 1 : 0});

let rollresults = sorted.map(item => { return { type: 1, img: item.data.img, collection: "Item", weight: 1, range: [item.data.data.min, item.data.data.max], resultId: item.data._id, text: item.data.name }});

RollTable.create({ name: "Critical Injuries", results: rollresults, formula: "1d100" })
```
5. Click Execute 

Now, on your rollable tables panel, you will see a "Critical Injuries" table.

![](https://i.imgur.com/BPPcU1N.jpg)

At this point, you can safely delete the table gen macro. It will create a new table each time you run it. From the macro directory, just right click and select delete.

# Repeat for Critical Damage

Next, repeat the above step for Critical Ship Damage, with the following changes.

* Create a new Critical Damage folder
* New items use the type criticaldamage instead of criticalinjury 
* When creating the Critical Ship Damage table use the following macro:

```javascript
let critdamagevalues = game.items.filter(item => item.data.type === "criticaldamage");

let sorted = critdamagevalues.sort((a,b) => { return a.data.data.min < b.data.data.min ? -1 : a.data.data.min > b.data.data.min ? 1 : 0});

let rollresults = sorted.map(item => { return { type: 1, img: item.data.img, collection: "Item", weight: 1, range: [item.data.data.min, item.data.data.max], resultId: item.data._id, text: item.data.name }});

RollTable.create({ name: "Critical Damage", results: rollresults, formula: "1d100" })
```

# Add the Critical Roll Macro

1. After creating one or both tables, return to the **Macro Directory** and create a new Macro.
2. Name your macro Critical Roll, keep the type as script, and click "Create New Macro Command".
3. Enter the following into the Command section:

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