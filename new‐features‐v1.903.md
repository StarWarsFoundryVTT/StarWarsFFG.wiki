This page describes new functionality and workflow changes in v1.903.

# For Everyone
- Messages are now themed! Yay! Item cards include more information (like damage, for weapons.)
- The settings have been reorganized to be... well, organized

# For Players
- Nothing of note

# For GMs
- The Importers have been removed from the settings. They are still present in the `compendium` and `actor` tabs
- The custom (generic slot) combat tracker has undergone another overhaul to make common workflows easier to achieve (no more warnings when you try to do basic actions!)
- This means will no longer get the "you must claim a slot to remove a combatant (sorry)" message! Give it a shot and give @Wrycu feedback on Discord :)
    - The action taken when removing a combatant is now configurable
        - It defaults to `remove combatant only`, which removes a combatant and leaves their slot intact
        - You can also set it to `remove last slot`, which will remove the last slot in the combat (of the same disposition)
        - You can also set it to `prompt`, which will ask which action to take each time you remove a combatant
        - Note that using `remove last slot` has minor bugs, e.g. removing multiple combatants at once does not work
- The settings window looks a lot different. All of the same settings are present, they've just been rearranged to (hopefully) make more sense

You should still not re-run the importer multiple times without having cleared the `vehicle` and/or `actor` compendiums.
