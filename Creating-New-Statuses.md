The system currently supports two duration options: forever, which remains until manually removed, and "once", which is removed after the next skill check.

# Forever
To add a forever status, simply add a status. It can look like this:
```js
CONFIG.statusEffects.push({
  id: "starwarsffg-boost-once",
  img: "systems/starwarsffg/images/dice/starwars/blue.png",
  name: "SWFFG.Status.Boost.Next",
  changes: [{
    key: "system.skills.Astrogation.boost",
    mode: CONST.ACTIVE_EFFECT_MODES.ADD,
    value: 1,
  }],
});
```
# Once
To add a one-time boost (or determent), you can use this:
```js
CONFIG.statusEffects.push({
  id: "starwarsffg-boost-once",
  img: "systems/starwarsffg/images/dice/starwars/blue.png",
  name: "SWFFG.Status.Boost.Next",
  changes: [{
    key: "system.skills.Astrogation.boost",
    mode: CONST.ACTIVE_EFFECT_MODES.ADD,
    value: 1,
  }],
  system: {
    duration: "once",
  },
});
```