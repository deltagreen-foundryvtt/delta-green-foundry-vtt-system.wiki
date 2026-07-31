to be done

## Agent Sheet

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
<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-223710.png">

The HP Box contains your current and total HP and next to it there is an icon: 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-224831.png">

this indicates if the player has armor or not. Damage is still a manual calculation, so please always check how much damage a player takes for now. If a player has armor equipped it will show with this indicator by how much. for example if a person has a kevlar vest which is 3 armor, a 3 will appear when equipped indicating to take off 3 points of damage from the total. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-225338.png">

The WP Box contains your current and total WP Points:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-225500.png">

The SAN Box contains your current san and your maximum san if impacted or not by the unnatural skill. to roll for SAN click the san lettering to do a d100 test for your san result appearing in the chat:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-225736.png">

The system automates most of the calculations on the sheet such as maximum HP/WP/SAN. 

### Luck Roll

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-225856.png">

clicking roll Luck will send to chat a d100 test and if you roll beneath a 50 your luck succeeds. 

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-230015.png">

***

## Sanity and Rest Panel

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-230257.png">

In this part of the front panel youll find the sanity and rest part of the sheet both with their respective tabs.

### Sanity Panel

Breaking Point: in this area you will see the breaking point thats auto calculated based on your current san minus POW when you reach a breaking point you can click this button to reset to the new breaking point:

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-230833.png">

it will reset to the new value based on your current stats to do with san and breaking points. Clicking resetting your breaking point will also clear your adaptions if you havnt reached three.

Adaptions: In this area you will mark whenever a san loss has occured that has been specified to be violence or helplessness. if all three get clicked youll see a new message telling you, your character is now adapted to that type of adaption.

<img src="https://github.com/deltagreen-foundryvtt/delta-green-foundry-vtt-system/wiki/images/20260731-231154.png">

Please bare in mind this doesn't roll or change your statistics as expected yet. you will have to do that manually.

### Rest Panel

The rest panel is where you will deal with exhaustion, rest and stimulant usage. 



### Sheet Themes

There is a system setting that controls the styling of the sheets. The current default is "Program" which gives a more modern look. To look more like the way the system looked prior to v1.3.0, choose the 'Cowboys' option.

![Config Screenshot](./images/system-settings.webp)

## Compendia

There is a compendium with numerous sample agents (parsed from the work of _jets_or_chasm_ and _morlock_) of all the professions. These can be used to get players started quickly if they do not wish to build an Agent themselves, or quickly need a replacement:

![Pregenerated Agent Compendium](./images/pregen-compendium.webp)

There are also compendia which contain some of the more commonly used Items. These Items can be dragged directly onto a character sheet (and then be modified as necessary).

![Available Compendium Items](./images/compendiums.webp)

## Where are the Specialized Skills Like 'Science' and 'Pilot'?
Only one 'Typed' skill is shown for an Agent by default, that being Art (Painting), and it is below all the other skills. It can be removed by clicking the trash icon inside the box for the skill. Likewise, new typed skills can be added by clicking the + button just above the section.

This allows adding any number of skills as needed, without having dead space for unused skills.

## Where is an Agent's Breaking Point Shown?
It is under the Mental tab, as are the boxes to tick for Incidents of Sanity Loss Without Going Insane and an Agents Motivations and Disorders. Clicking the Reset button will automatically change it to current SAN - POW.

## What is the Shield Icon by Health?
This represents the total protection value of all equipped armor (click on the x or checkmark to toggle if armor is equipped or not). This is how much damage should be subtracted from incoming attacks, assuming the incoming damage has no armor penetration.

Note there are a few limitations of this calculation. For instance the system is unaware of certain pieces that should not stack, such as wearing multiple helmets. Or wearing a kevlar helmet with armor that includes a helmet already (such as a bomb suit).

In the example below, the vest is equipped but the helmet is not. As such total armor is only 4 rather than 5. Note that currently only 'Armor' type items can increase the calculated protection value.