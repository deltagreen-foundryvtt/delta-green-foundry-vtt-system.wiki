This page explains the Agent sheet. Player characters should always use it, and it can also be used for complex NPCs instead of the NPC sheet.

> [!IMPORTANT]
> All Delta Green sheets are designed for use with the **Light application theme** ("Settings > Configure Settings > Core > User Interface > Applications > Light"). The Dark theme is not currently supported.

The Agent sheet is divided into several tabs. 
<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-221415.png">

## Front Panel
<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-221936.png">

The front panel is designed so that you can have important rolls always available and easily accessible while you flick through other tabs.

### Display Picture
<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-222427.png">

Click the Display picture to upload your own to replace it. 

### Name and Profession

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-222952.png">

This is the area where you can type and state your name and profession.

### Stat Array
<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-222613.png">

This is where you can view your statistics. The top description of the box will be how you roll your statistics. for example clicking on STR will roll STR score x5 (as per the rules). 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-223208.png">

the bottom number is where you can edit your statistics. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-223309.png">

if you hover over the stat area you will be able to see this button: 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-223357.png">

This button holds the menu were you can give your statistics their distinguishing features, i.e if a character has high int, maybe they study hard etc.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-223546.png">
 
### HP/WP/SAN

The system automates most of the calculations on the sheet such as maximum HP/WP/SAN. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-223710.png">

`HP` shows the Agent's current and total HP, and the number next to the shield icon shows the Agent's armor value. Damage is still calculated manually, so always check how much damage the Agent takes. For example, a Kevlar vest with 3 armor displays a 3, meaning you subtract 3 damage.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-225338.png">

`WP` shows the Agent's current and total WP Points:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-225500.png">

`SAN` shows the Agent's current and maximum SAN if impacted or not by the unnatural skill. To roll for SAN click `SAN`:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-225736.png">

### Luck Roll

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-225856.png">

Click `Roll Luck` will send to chat a d100 test and if you roll beneath a 50 your luck succeeds. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-230015.png">

***

## Sanity and Rest Panel

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-230257.png">

In this part of the front panel you'll find the sanity and rest part of the sheet both with their respective tabs.

### Sanity Panel

### Breaking Point 

In this area you will see the breaking point that is auto calculated based on your current San minus POW when you reach a breaking point you can click this button to reset to the new breaking point:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-230833.png">

it will reset to the new value based on your current stats to do with San and breaking points. Clicking resetting your breaking point will also clear your adaptions if you haven't reached three.

### Adaptions 

In this area, mark any `SAN` loss caused by violence or helplessness.

Once all three are marked, the Agnet is now adapted to that type of sanity checks.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-231154.png">

Note that this does not yet roll or update your statistics automatically, so you still need to do that manually.

### Rest Panel

The rest panel is where you will deal with exhaustion, rest and stimulant usage. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-232032.png">

### Trigger Exhaustion

Trigger Exhaustion applies the Agent’s exhaustion penalty when needed. Clicking it opens a dialog where you enter the amount of exhaustion and make the required Willpower loss roll.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-232415.png">

Once rolled, the penalty remains in effect until the Agent takes a full rest. An active effect also enforces the penalty until it is removed, either automatically or manually through the effects tab.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-232728.png">

### Penalty

If a penalty occurs it will display in the penalty box, this will be generated via active effect. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-232911.png">

### Exhaustion Suppressed

This box will be ticked if you roll on stimulants which will not remove the penalty but temporarily halt it more on that later see stimulants.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-233042.png">

### Rest

clicking rest will clear any exhaustion, roll your 1d6 will power recovery into the chat and automatically add that back into your wp score.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-235159.png">

### Stimulants

Clicking **Stimulants** opens a menu where you choose between regular stimulants and hard drugs. Regular stimulants suppress exhaustion for `1d6` hours; hard drugs suppress it for `2d6` hours.

Both options roll in chat, create an active effect to track the duration, and toggle exhaustion suppression for the rolled time.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-235824.png">

## Skills Tab

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-000958.png">

The Skills tab is where you will find and store your skill proficiencies. you can change how they are sorted via the settings menu. to roll a skill click on the skill name. it will roll a d100 test and try to match the number specified in the secondary column. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-001309.png">

The third column is for checking failure boxes. this is important for percentage progression from failing. the amount that a player will progress can be controlled via the system settings.  the bonus will only apply if the box is checked and ready for improvements.

<img width="241" height="409" alt="image" src="https://github.com/user-attachments/assets/ab3f6b5f-ed45-47f4-ac94-6c5b005863bf" />

### Add Typed/Custom Skill

Add Typed/Custom Skill is for adding skills that fall under the categories of art/craft/foreign language/military science/pilot/science and other where you can specify your own. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-001855.png">

when adding a a type/custom skill it will present itself under the category then in brackets as the type of art or sub category for example.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-002328.png">

### Special Training

when you click add a special training a box will present itself asking for the name for the type of special training whether that be for a particular stat or a sub training speciality for a skill and they can also be applied to existing custom skills.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-002956.png">

### Edit/Delete Typed Skills

Clicking this button will enable the custom typed skills for you to edit them accordingly.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-003159.png">

### Apply Skill Improvements

If any of the third column boxes are selected with the tickbox. depending on the settings you have set in your skill improvements settings. clicking apply skill improvements will apply the value set in that settings menu towards the skills selected. 

you can also enable the automatic skill marking in the automation menu. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-003424.png">

when clicking the apply skill improvements a box will appear asking if its correct as to what will happen when you apply it. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-003545.png">

then a chat card will appear confirming the result and the skills will now improve based on the roll. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-003714.png">

### Penalties 

If you have penalties such as exhaustion it will display the skills as red and you can see its calculation if you hover over with the tooltips on. this will look like so:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-010355.png">


***

## Combat Tab

The combat tab contains active weapons, armor and any injuries outstanding. The procedure for rolling weapons is to roll the relevant skill first, then roll the damage value if it succeeds. 

### Weapon Organisation Button

if you click this button in this mode it will organise by alphabetical:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-222416.png">

in this mode you cant move anything around as its automatically sorted into alphabetical order. 

if you click the button again it will be sorted into manual order. i.e you can move them around at your choosing via dragging each weapon.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-223139.png">

### Weapon Search Icon

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-223240.png">

clicking this button will open up a secondary menu that will pull two options from the compendium that contains the free options for melee weapons and firearms.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-223504.png">

this can be seen as a quicker way to import most popular weapons from the need to know free source compendium built into the system. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-231832.png">
 
### Weapons

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-181556.png">

any items with a listed damage dice will be automatically sorted into the weapons area in the combat tab. 

### Weapon Name

The name category will contain the name of the weapon with a display picture identifying the type of weapon. 
next to the weapon there is a dice roll button which will track automatically to the right skill needed to roll the d100 test to see if you succeed. for example a Medium pistol will roll firearms:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-182139.png">

but if you use a melee weapon it will roll unarmed combat:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-182405.png">

### Damage/Lethality

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-183411.png">

In this category you will see the damage values. click to roll the damage die and it will produce the result in the chat. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-184202.png">

If a damage roll includes a lethality rating as displayed here: 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-185505.png">

You will know if a weapon has a lethality rating by it containing a percentage next to the damage dice. 
when clicking on a weapon with a lethality rating a window will pop up asking if you want to choose between rolling just damage or go for the lethality roll. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-191904.png">

The reason this occurs is because we do not yet have fire modes in the system yet. that will change in a future update. some guns like submachine guns and other machine guns have a semi automatic (normal damage) and full auto mode which engages the lethality rating.  

once lethality rating is selected the result will look like this:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-193907.png">

The chat card will display the leathality roll which is always 2d10s added together, if they are below the lethality rating then the target dies, if over then they are added together to make the damage. 

### Armor Piercing

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-194518.png">

The Armor Piercing category indicates how much it can penetrate armor by the value given in this column. Currently it is not automated so you will have to manually account for it.

###  Add Weapon Button

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-194729.png">

Clicking this button will add a blank weapon like so :

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-194942.png">

### Editing a Weapon and Deleting a Weapon
If you click the edit icon it will open up the edit menu with fields you can fill in to customise the weapon and its parameters. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-195319.png">

you can delete a weapon by clicking the trashcan icon.


## Weapon Edit Panel

In This panel you'll find all the fields to customise your weapon.

### Weapon Display Picture

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-195525.png">

By Clicking this icon you can change your weapon image and upload your own image if you so wish.

### Weapon Name Edit Field

This is where you can name your weapons.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-224506.png">

### Expense Weapon Edit Field

Here is where you can select your weapons expense category:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-224635.png">

### Weapon Equipped Field

This selection is to indicate if the weapon is on the characters person at any given time. There are currently no mechanical impacts of this choice just a way to inform the player and gm of this choice.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-224743.png">

### Weapon Edit Skill Field

This field is a drop down menu where you can select which skill or statistic can be used for the weapon, initially it will default to firearms for gun based weapons from the compendium and unarmed combat for melee weapons from the compendium. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-224947.png">

### Weapon Edit Range Field

This field is used to define the range of a weapon. it currently has no mechanical affect on the system and is purely theatre of the mind.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-225336.png">

### Weapon Edit Armor Piercing Field

This field shows whether a weapon is Armor Piercing and how many points of armor it ignores. The Armor Piercing value appears on damage chat cards, but it is not yet applied automatically, so you still need to account for it manually.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260801-225720.png">

### Weapon Edit Kill Radius Field: 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260802-155602.png">

The kill radius is where you place the radius size in meters. currently there is no mechanical impact of this. 

### Weapon Edit Skill Modifier Feild:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260802-155838.png">

in this field it will either penalise or boon via percentage if you want to alter this it will add or subtract a skill bonus against the skill selected in the skill field.

### Weapon Edit Damage Field

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260802-160648.png">

Edit this field to change the damage die, with the correct die formula for example like in the image, "2d10" or "1d4" etc. 

### Weapon Edit Lethality Percentage Field

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260802-161251.png">

Add to this field a percentage of how lethal your weapon is. and it will show up on the sheet as an option which will trigger the selection box for lethality rolls.

### Weapon Edit Ammo Field

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260802-162425.png">

This field is to store how much ammo you have for the weapon. currently this is purely manual and has no impact on the sheet.

### Weapon Edit Description Field

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-222449.png">

This is where you add the description of the weapon in question, scroll over the top right hand corner to get the edit button.

### Weapon Edit Active Effects Field

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-222907.png">

this is where you can view your active effects on your weapon or add/remove any outstanding. to understand active effects please see [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects) 


## Armor

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-234141.png">

In This area of the sheet, it will display armor, the name, armor rating, and if the armor is equipped. if the armor is equipped it will show as such in chat cards.

### Armor Sort Button

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-234357.png">

Select this button to sort between alphabetical and manual sorting. Manual sorting means you can drag any item in the order you prefer.

### Armor Search Icon

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-234622.png">

This icon will help you add armor from the need to know compendium  as seen here: 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-234707.png">

### Armor +Add Button

the + Add button will add a new blank piece of armor  

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-234937.png">

### Armor Edit Panel

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-235046.png">

In This area this is where you can customise your armor, firstly with its display picture, then the name, what expense it has, if its equipped or not, its armor rating. the description. and if it has active effects on it. see [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects)

## Injuries

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-235424.png">

in this area of the sheet you can find where you place your injuries and describe your wounds. currently no mechanical implications. just descriptive.

## Equipment

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260804-235751.png">

This tab of the agent sheet is for all of the equipment an agent will have stored. its divided into three sections for the gm and depending on your settings will display just the other gear if the handler settings are limiting to see the rituals and tomes. 

Each section works very similarly. 

each has a sort button from alphabetical to manual sorting. (i.e drag sorting).  you have their name. if something is equipped in other gear or not. and add which will add a blank item. 

### New Gear Edit Panel

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260805-001702.png">

The Other Gear Add  edit button gives you the option to change your display picture, edit the name field., expense field if its equipped and the description aswell as active effects. see [Active Effects](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Active-Effects).

### New Tome Edit Panel

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260805-003112.png">

The Tome Edit button contains the name which has a hidden quality to it via its icon, when creating a new tome it will default to ??? to indicated unknown. and the gm can reveal via the name blind icon. 

The language field contains what the language would be on the time. 

The study time field contains the duration of how long it will take to study.

Click on the image to change the display picture if necessary.

The description area you can change via hovering over the top right corner and changing its description

### Equipment Tome Edit Handler Only Area

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260805-003449.png">

The handler only area contains an area only visible by the handler, it has fields for the unnatural skill increase, the occult skill increase. and the sanity damage taken from a success result and a failure result. as well as an area for handler notes which only will be visible for the handler.

### Equipment Ritual Edit Panel

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260805-004108.png">

The Rituals will default to being hidden with ??? unless the button next to the name is clicked to reveal or conceal the name. click the eye icon to change this status. 

Click on the display picture to change the look of the ritual. 

The name field is for the name of the ritual. 

Study time: is how long it takes to study

Activation time: is how long it takes to activate the ritual

Activation costs: is what it costs to activate the ritual. 

The description area needs to be hovered on in the top right hand corner to edit the description. 

### Equipment Ritual Edit Panel Handler Only Section

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260805-004410.png">

The handler only section of the ritual edit panel contains how much unnatural skill will increase. 

The cost to learn via San damage for succeeding and failure. 

The cost in San damage for activation for succeeding and failure. 

The handler notes which are only visible to the handler, you can edit this by hovering over the box and clicking the top right hand corner.

***

## Psychological

The Psychological tab displays the Agent's [Bonds](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Items#bond) as well as [Motivations and Disorders](https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/Items#motivation). These currently have no mechanical effect.

<img width="730" alt="Agent_Psychological" src="https://github.com/user-attachments/assets/2c8de229-ed63-42dd-87d2-11c92bdc311e" />

***

## Personal

The Personal tab displays personal information about the Agent. It has no mechanical effect.

<img width="730" alt="Agent_Personal" src="https://github.com/user-attachments/assets/7fc962ce-9f4a-4666-ac79-224a3ebfc807" />

***

## Effects

The Effects tab displays all Active Effects that influence the Agent, either temporarily or permanently. For more information, see [Active Effects](https://foundryvtt.com/article/active-effects/).

<img width="730" alt="Agent_Effects" src="https://github.com/user-attachments/assets/d528634e-d7a5-4a23-a23f-b5f1aa03bf2a" />
