Items are the components with which you can create and equip actors in Foundry. They can be created in the Items Directory or directly on actor sheets, and they can be dragged between both locations for easy sharing.

The Delta Green system already includes some items (Weapons and Armor). More items are available in the [Delta Green Agent's Handbook for Foundry VTT](https://foundryvtt.com/packages/delta-green-agents-handbook).

## Creating Items

You can create items either in the Items Directory or directly on the character sheet.

### In the Items Directory

For Handlers, it is recommended to create items in the Items Directory before adding them to a character sheet. This offers several advantages:

* Items can be easily reused across multiple actors via drag and drop.  
* They can be organized efficiently using folders.

### On the Character Sheet

Players likely do not have the permissions needed to create items in the Items Directory. In that case, create items for an individual character directly on the sheet.

#### Reusing Character Items

You can save an item on a character’s sheet to the Items Directory in the sidebar simply by dragging and dropping it to the Items Directory. This makes a copy of the item which can then be dragged to other character sheets when needed.

***
## Action

Action items are currently not used by the system.

## Armor

Armor covers all items with an **Armor Rating**, such as protective armor and helmets.

- **Name**: The item's name.
- **Expense**: Select one of the following: `N/A or None`, `Incidental`, `Standard`, `Unusual`, `Major`, or `Extreme`.
- **Equipped**: Indicates whether the armor is equipped. Equipped items apply their Active Effects to the actor. See [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects).
- **Armor Rating**: The item's Armor Rating. Has no mechanical effect.
- **Description**: A description of the armor.
- **Effects**: Active Effects can be attached to an item. Equipped items apply their Active Effects to the actor. See [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects).

<img width="390" alt="Armor_01" src="https://github.com/user-attachments/assets/e89b2250-7f5e-4cd6-9286-553cd2e091ff" />


## Bond

A Bond consists of the following fields:

- **Name**: The name of the Bond.
- **Score**: Represents the strength of the relationship between the agent and the Bond. A higher score indicates a stronger relationship. The `Score` cannot exceed the `Max` value and is automatically reduced when `Max` decreases.
- **Max** (Read-only): The maximum value the `Score` can reach. It is set automatically to the Agent's Charisma and displayed only on the [Psychological tab](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Agent-Sheet#psychological) of the Agent Sheet.
- **Relationship**: The Agent's relationship with the Bond.
- **Description/Developments**: Additional details about the Bond.

> [!Important]
> Bonds have no mechanical effect. Do not add [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects) to them, as they will be applied directly to the Agent.

<img width="390" alt="Bond_01" src="https://github.com/user-attachments/assets/a955c7df-e4e8-4ed2-8594-9a2a2334812d" />

## Effect

See [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects).

## Gear

Gear covers all types of equipment other than Armor and Weapons.

- **Name**: The item's name.
- **Expense**: Select one of the following: `N/A or None`, `Incidental`, `Standard`, `Unusual`, `Major`, or `Extreme`.
- **Equipped**: Indicates whether the item is equipped. Equipped items apply their Active Effects to the actor. See [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects).
- **Description**: A description of the item.
- **Effects**: Active Effects can be attached to an item. Equipped items apply their Active Effects to the actor. See [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects).

<img width="390" alt="Gear_01" src="https://github.com/user-attachments/assets/f730f15a-d88a-4051-a590-aa7dac1a84d4" />

## Motivation

Motivation items are used to track an Agent's motivations and disorders.

- **Motivation**: The name of the Motivation.
- **Is Disorder**: Check when an Agent's SAN reaches the Breaking Point. The Motivation then becomes a new mental disorder. When checked, the fields `Disorder`, `Acute Episode`, and `Disorder has been "Cured"` appear on the item.
- **Disorder**: The name of the disorder.
- **Acute Episode**: Check if the Agent is having an acute episode.
- **Disorder has been "Cured"**: Check if the disorder has been cured.
- **Description/Notes**: Details about the Motivation or disorder.
- **Effects**: [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects) on Motivations have no effect. On Disorders, they activate automatically during an Acute Episode (toggled by the **Acute Episode** checkbox).

<img width="390" alt="Motivation_01" src="https://github.com/user-attachments/assets/65cf0bc7-fea0-49c3-9a62-6982a3e694fa" />

## Profession

Profession items are required for the [Agent Creation Wizard](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Agent-creation). A Profession includes the following fields:

- **Profession Name**: The name of the profession.  
- **Bonds**: The number of bond slots granted (1–5).  
- **Description**: Details about the profession; compendium entries within the system should reference the Agent’s Handbook (for example, “See page 21 of the Agent’s Handbook.”).  
- **Skills**: The profession’s fixed skills and selectable skill options.

<img width="390" alt="Profession_01" src="https://github.com/user-attachments/assets/02f78845-85e4-4017-9040-595416396aa0" />

## Ritual

Rituals cover all hypergeometric Rituals.

> [!NOTE]
> Ritual handling will be completely revised in an upcoming system update.

- **Name**: The Ritual's name. New Rituals show `???` to indicate an unknown name. The Handler can reveal it via the blind icon.
- **Study Time**: How long the Ritual takes to study. No mechanical effect.
- **Activation Time**: How long the Ritual takes to activate. No mechanical effect.
- **Activation Cost**: WP or POW the Actor must spend to activate the Ritual. No mechanical effect.
- **Description**: A description of the Ritual.

<img width="776" alt="Ritual_01" src="https://github.com/user-attachments/assets/27c764ee-c12d-42b3-aaa5-f2e44ef1260a" />


#### Ritual Handler-Only Panel
- **Unnatural Skill Increase**: Percentage the Unnatural skill increases when studying the Ritual (e.g. 3).
- **Learn SAN Damage**: Sanity damage the Agent takes when learning the Ritual (left: success, right: failure).
- **Activation SAN Damage**: Sanity damage the Agent takes when casting the Ritual (left: success, right: failure).
- **Handler Notes**: Notes for the Handler.

## Tome

Tomes cover all books containing Rituals.

> [!NOTE]
> Tome handling will be completely revised in an upcoming system update.

- **Name**: The Tome's name. New Tomes show `???` to indicate an unknown title. The Handler can reveal it via the blind icon.
- **Language**: The Tome's language. No mechanical effect.
- **Study Time**: How long the Tome takes to study. No mechanical effect.
- **Description**: A description of the Tome.

#### Tome Handler Only Panel
- **Unnatural Skill Increase**: Percentage the Unnatural skill increases when studying the Tome (e.g. 3).
- **Occult Skill Increase**: Percentage the Occult skill increases when studying the Tome (e.g. 5).
- **Study Sanity Damage**: Sanity damage the Agent takes when studying the Tome (left: success, right: failure).
- **Handler Notes**: Notes for the Handler.

<img width="775" alt="Tomes_01" src="https://github.com/user-attachments/assets/7f33bcca-f9be-42b6-9ccb-b901c33b57f3" />

## Weapon

Weapons cover all items that can be used to attack.

- **Name**: The weapon's name.
- **Expense**: Select one of the following: `N/A or None`, `Incidental`, `Standard`, `Unusual`, `Major`, or `Extreme`.
- **Equipped**: Indicates whether the weapon is equipped. Equipped items apply their Active Effects to the actor. See [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects).
- **Skill**: A drop-down menu for selecting the skill or statistic used with the weapon (e.g., `Firearms` or `Unarmed Combat`).
- **Armor Piercing**: The number of armor points the weapon ignores. This value appears on damage chat cards but is not applied automatically.
- **Skill Modifier**: A percentage bonus or penalty applied to the selected skill (e.g., `20` or `-20`).
- **Lethality %**: The weapon's lethality percentage. If a weapon has both damage and lethality (e.g., submachine guns), the system asks whether to roll damage or lethality.
- **Is Lethal**: Enable if the weapon is lethal. The weapon then checks for Lethality instead of rolling damage.
- **Range**: The weapon's range. Has no mechanical effect.
- **Kill Radius**: The kill radius in meters. Has no mechanical effect.
- **Damage**: The damage die, entered as a dice formula (e.g., `2d10` or `1d4+2`). If a weapon has both damage and lethality, the system asks whether to roll damage or lethality.
- **Ammo**: The amount of ammunition available. Has no mechanical effect.
- **Description**: A description of the weapon.
- **Effects**: Active Effects can be attached to an item. Equipped items apply their Active Effects to the actor. See [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects).

<img width="390" alt="Weapon_01" src="https://github.com/user-attachments/assets/dd1166e4-ce37-435a-a189-1ca8ae0c03b1" />