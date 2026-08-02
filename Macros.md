This page explains the built-in macros in Delta Green. General information on macros in Foundry VTT can be found in [Macro Commands](https://foundryvtt.com/article/macros/).

## Weapon Macros

There is currently a built-in item macro that lets you roll a weapon’s attack and damage.

Dragging a weapon from an Actor to the macro bar creates a macro like this, which rolls both attack and damage:

```javascript
game.deltagreen.rollSkillTestAndDamageForOwnedItem("Actor.UUID.Item.UUID", true);
```

<img width="653" height="460" alt="Macro_Weapon_01" src="https://github.com/user-attachments/assets/023342c6-119d-4d4b-a10e-58cd39d14a00" />

If you do not want damage to roll automatically on a successful attack, change the last argument from `true` to `false`:

```javascript
game.deltagreen.rollSkillTestAndDamageForOwnedItem("Actor.UUID.Item.UUID", false);
```

If you only want to roll to attack, use the following, replacing `Combat Dagger` with the weapon’s name:

```javascript
game.deltagreen.rollItemSkillCheckMacro("Combat Dagger");
```

> [!IMPORTANT]
> The macro searches **_the currently selected token_** for the first Item that matches the name passed to the function.

If you only want to roll damage, use the following, replacing `Combat Dagger` with the weapon’s name:

```javascript
game.deltagreen.rollItemMacro("Combat Dagger");
```

> [!IMPORTANT]
> The macro searches **_the currently selected token_** for the first Item that matches the name passed to the function.