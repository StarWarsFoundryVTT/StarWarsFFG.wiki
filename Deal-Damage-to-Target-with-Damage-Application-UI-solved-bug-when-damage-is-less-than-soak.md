Hi, I was trying your macro and I found a small bug when applying damage to a target. If the damage did not exceed the target's Soak value, the script would incorrectly apply a negative damage value instead of preventing the damage from being applied at all.

I asked ChatGPT to fix it, and it seems to have worked. I have no experience with coding, which is why I turned to GPT for help. Here's the updated macro. I hope it's useful.

```
/*`
    `Description: Auto calculates damage from the last successful attack`
    `and applies it to the selected target, accounting for soak/armor`
    `and avoiding negative damage (no healing).`
    `System: Star Wars FFG (Foundry VTT)`
    `Author: Based on Rysarian, modified by Malven31`
`*/`

`let messageIterationLimit = 15;`

`async function main() {`
    `if (canvas.tokens.controlled.length !== 1) {`
        `ui.notifications.info("Please select a single token.");`
        `return;`
    `}`

    `let attacker = token.actor;`
    `let messageSize = game.messages.size;`
    `let currentIndex = messageSize - 1;`
    `let minIndex = Math.max(0, messageSize - messageIterationLimit);`
    `let messageIndex = -1;`
    `let attackerType = "";`

    `while (currentIndex >= minIndex) {`
        `const message = game.messages.contents[currentIndex];`

        `if (message.rolls?.[0]) {`
            `if (message.speaker.actor === attacker.id) {`
                `messageIndex = currentIndex;`
                `attackerType = "ground";`
                `break;`
            `} else if (`
                `message.rolls.length &&`
                `message.rolls[0].data?.parent?._id === attacker.id`
            `) {`
                `messageIndex = currentIndex;`
                `attackerType = "vehicle";`
                `break;`
            `}`
        `}`
        `currentIndex--;`
    `}`

    `if (messageIndex === -1) {`
        `ui.notifications.info("No Valid Damage Message Found.");`
        `return;`
    `}`

    `let message = game.messages.contents[messageIndex];`
    `let weapon = message.rolls[0].data;`

    `if (message.rolls[0].ffg.success <= 0) {`
        `ui.notifications.info("Attacker missed.");`
        `return;`
    `}`

    `let targets = message.user.targets;`
    `if (targets.size === 0) {`
        `ui.notifications.info("No tokens targeted.");`
        `return;`
    `}`

    `let targetToken = canvas.tokens.get(targets.ids[0]);`
    `let targetType = targetToken.actor.system.stats["soak"] !== undefined ? "ground" : "vehicle";`

    `let damage = 0;`
    `let strain = "";`
    `let woundOrTrauma = "";`
    `let isStun = false;`
    `let leftoverSoak = 0;`
    `let totalDamage = 0;`
    `let oldWounds = 0;`
    `let oldStrain = 0;`

    `if (targetType === "ground") {`
        `let soak = parseInt(targetToken.actor.system.stats.soak.value);`
        `oldWounds = parseInt(targetToken.actor.system.stats.wounds.value) || 0;`
        `oldStrain = parseInt(targetToken.actor.system.stats.strain.value) || 0;`

        `let pierce = 0, breach = 0;`
        `let pierceList = weapon.system.itemmodifier.filter(w => w.name.toLowerCase().startsWith("pierce"));`
        `let breachList = weapon.system.itemmodifier.filter(w => w.name.toLowerCase().startsWith("breach"));`
        `let isStrainMods = weapon.system.itemmodifier.filter(w =>`
            `w.name.toLowerCase().startsWith("stun damage") ||`
            `w.name.toLowerCase().startsWith("stun quality")`
        `);`

        `if (pierceList.length > 0) pierce = pierceList[0].system.rank;`
        `if (breachList.length > 0) breach = breachList[0].system.rank * 10;`
        `if (isStrainMods.length > 0) isStun = true;`

        `leftoverSoak = Math.max(0, soak - (pierce + breach));`
        `let baseDamage = weapon.system.damage?.adjusted ?? weapon.system.damage.value;`
        `let extraDamage = parseInt(message.rolls[0].ffg.success);`
        `totalDamage = parseInt(baseDamage + extraDamage);`
        `strain = "system.stats.strain.value";`
        `woundOrTrauma = "system.stats.wounds.value";`
        `damage = Math.max(0, parseInt(totalDamage));`
    `} else {`
        `let armour = parseInt(targetToken.actor.system.stats.armour.value);`
        `oldWounds = parseInt(targetToken.actor.system.stats.hullTrauma.value) || 0;`
        `oldStrain = parseInt(targetToken.actor.system.stats.systemStrain.value) || 0;`
        `leftoverSoak = Math.max(0, armour);`
        `let baseDamage = weapon.system.damage?.adjusted ?? weapon.system.damage.value;`
        `let extraDamage = parseInt(message.rolls[0].ffg.success);`
        `totalDamage = parseInt(baseDamage + extraDamage);`
        `strain = "system.stats.systemStrain.value";`
        `woundOrTrauma = "system.stats.hullTrauma.value";`
        `damage = Math.max(0, parseInt(totalDamage));`
    `}`

    `const myDialogOptions = { width: 440 };`

    `let d = new Dialog({`
        `title: "Damage Application",`
        `content: ``
            `<h3>Damage Details</h3>`
            `<p><b>Attacker:</b> ${attacker.name}</p>`
            `<p><b>Target:</b> ${targetToken.actor.name}</p>`
            `<p><b>Damage Done:</b> <input type="number" class="damage" value="${damage}" /></p>`
            `<p><b>Damage Reduction (Soak/Armor):</b> <input type="number" class="soak" value="${leftoverSoak}" /></p>`
            `<p><b>Damage Type:</b>`
                `<select id="woundsOrStrain">`
                    `<option value="wounds" ${!isStun ? "selected" : ""}>Wounds / Hull Trauma</option>`
                    `<option value="strain" ${isStun ? "selected" : ""}>Strain / System Strain</option>`
                `</select>`
            `</p>`
        ``,`
        `buttons: {`
            `one: {`
                `icon: '<i class="fas fa-check"></i>',`
                `label: "Apply Damage",`
                `callback: (html) => {`
                    `let damageChosen = parseInt(html.find(".damage").val()) || 0;`
                    `let soakChosen = parseInt(html.find(".soak").val()) || 0;`
                    `let netDamage = Math.max(0, damageChosen - soakChosen);`
                    `let selection = document.getElementById("woundsOrStrain").value;`
                    `let damageType = "";`
                    `let newValue = 0;`

                    `if (selection === "wounds") {`
                        `damageType = woundOrTrauma;`
                        `newValue = oldWounds + netDamage;`
                    `} else {`
                        `if (`
                            `targetType === "ground" &&`
                            `targetToken.actor.system.stats["strain"] === undefined`
                        `) {`
                            `damageType = woundOrTrauma;`
                            `newValue = oldWounds + netDamage;`
                        `} else {`
                            `damageType = strain;`
                            `newValue = oldStrain + netDamage;`
                        `}`
                    `}`

                    `targetToken.actor.update({`
                        `[damageType]: newValue`
                    `});`
                `}`
            `},`
            `two: {`
                `icon: '<i class="fas fa-times"></i>',`
                `label: "Cancel"`
            `}`
        `},`
        `default: "two"`
    `}, myDialogOptions);`

    `d.render(true);`
`}`

`main();
```
