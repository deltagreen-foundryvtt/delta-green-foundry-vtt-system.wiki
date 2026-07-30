# Agent creation

to be done

## Agent Sheet

The Agent sheet is divided into several tabs. For more information on the Agent sheet and examples of each tab, [see here](./agent_sheet_sample.md).

The system automates most of the calculations on the sheet such as maximum HP/WP/SAN. Recalculating break points can be done by clicking a button.

<img width="701" height="796" alt="IMG_1783" src="https://github.com/user-attachments/assets/3fe633a0-5de4-4d42-a56d-301fc03dec38" />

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