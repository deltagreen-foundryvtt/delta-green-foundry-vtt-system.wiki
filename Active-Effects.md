[Active Effects (AEs)](https://foundryvtt.com/article/active-effects/) provide a mechanism for modifying **Agents** and **Items**, either on a temporary or permanent basis.

An Active Effect can be applied directly to an actor, where it may have a limited duration (e.g., stimulants that suppress exhaustion) or function as a permanent modifier (such as a house rule that grants additional HP). Alternatively, an Active Effect can be attached to an item, in which case the effect is applied to any actor while the item is equipped.

> [!IMPORTANT]
> Active Effects are not currently supported for NPCs, Unnaturals, and vehicles.

***

## Active Effects on Actors

To add an AE to an Actor, navigate to the `Effects` tab and click `+ Add Active Effect`. Open the `Changes` tab, click `+` and select the desired `Attribute Key`, the `Type` of modification and enter the corresponding `Value`.

### Attribute Keys

<img width="917" height="716" alt="Active_Effect_Actor_01" src="https://github.com/user-attachments/assets/e73f0f14-5e58-4daf-9e78-0f91b9cebc92" />

### Change Modes & Value

Foundry Virtual Tabletop provides five core change modes, which the Savage Worlds system does not change, but an explanation is still provided here for your convenience.

1. `Add`: Add a number.
2. `Subtract`: Subtract a number.
3. `Override`: Completely replaces the value.

<img width="917" height="408" alt="Active_Effect_Actor_02" src="https://github.com/user-attachments/assets/7b250ac0-1b82-4e8c-a00e-5d596fd08ffb" />

### Priority

Foundry processes AEs by priority, where higher numbers apply later and take precedence. AEs are executed from lowest to highest priority (e.g., 10 before 20). If no priority is set, a default based on the application mode is used (e.g., 20 for `Add`).

* `Add` / `Subtract` (Default: 20): Effects stack in order, with higher priorities building on earlier changes.
* `Override` (Default: 50): Effects fully replace values on the set priority. When multiple overrides target the same attribute key, the highest priority is applied last and determines the final result.

<img width="917" height="472" alt="Active_Effect_Actor_03" src="https://github.com/user-attachments/assets/3d1ce4ee-6713-43a8-a35d-cbd03e3ff238" />

***

## Active Effects on Items

AEs can be attached to [Armor](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Items#armor) and [Weapons](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Items#weapon), in which case the effect is applied to any actor while the item is equipped. AEs on [Disorders](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Items#motivation) activate automatically during an Acute Episode (toggled by the **Acute Episode** checkbox on the Disorder).

> [!NOTE]
> See above for the `Attribute Key`, modification `Type`, and the corresponding `Value` and `Priority`.

> [!IMPORTANT]
> Currently, items cannot transfer their AEs to NPCs, Unnaturals, and vehicles.

<img width="513" height="592" alt="Active_Effect_Item_01" src="https://github.com/user-attachments/assets/b21a6560-e68a-4e8b-9beb-d2e10c270ab6" />