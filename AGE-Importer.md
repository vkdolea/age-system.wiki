_**Disclaimer**: this function is only available when running FoundryVTT in English._

When hovering the AGE Roller you can select **AGE Importer** to copy and paste NPC statistics blocks from AGE book and import it as a full Character with Items on `AGE System (unofficial)`.

Currently, only **Modern AGE** standard stats blocks are supported in this tool. When pasting the stat block on text area, please ensure the following requirements are fulfilled, otherwise character generation will not work:

1. Copy and paste the whole stat block, from NPC name until NPC Threat level.
2. Ensure the stat block remain with the same line configuration as the PDF after pasting on text area.
3. Name, Ability (Focus) description, headers and values for Speed/Health/Defense/Armor and Attack Summary must have one line specific for each.
4. Speed field supports data like "15 (fly 30)". In this case, the first number will be used in character statistics and the suplement data will be posted at character Biography.

If character generation is returning an error, please ensure the stat block in use the same structure of the following example. Devitions will return an error.

> Nameless NPC  
> **Abilities (Focuses)**  
> 5 Accuracy  
> 3 Communication  
> 1 Constitution (Focus One)  
> 5 Dexterity (Focus Two, Focus Three, Focus Four)  
> 3 Fighting (Focus Five)  
> 1 Intelligence (Focus Six, Focus Seven)  
> 5 Perception (Focus Eight)  
> 5 Strength (Focus Nine)  
> 5 Willpower  
> **Speed Health Defense AR + Toughness**  
> 13 15 25 40 13 13 14 0I/0B+2 +3 +3  
> **Weapon Attack Roll Damage***  
> Attack One +4 1d6  
> Attack Two +2 1d6+2  
> Attack Three +2 2d6+2  
> *+2 to damage in Pulpy and Cinematic Modes.  
> **Special Qualities**  
> **Favored Stunts:** Vicious Blow, Skirmish, The Upper  
> Hand  
> **My Generic Quality 1:** Lorem ipsum dolor sit amet,  
> consectetur adipiscing elit, sed do eiusmod tempor  
> incididunt ut labore et dolore magna aliqua. In fermentum  
> et sollicitudin ac orci phasellus egestas. Elit at  
> imperdiet dui accumsan sit amet nulla  
> facilisi morbi. Sed blandit libero volutpat sed.  
> **My Generic Quality 2:** Lorem ipsum dolor sit  
> amet, consectetur adipiscing elit, sed   
> do eiusmod tempor incididunt ut labore et  
> dolore magna aliqua. Nunc lobortis mattis  
> aliquam faucibus purus in. Elit duis tristique sollicitudin  
> nibh sit amet commodo. Pellentesque habitant morbi tristique senectus et netus et.  
> **Talents:** Freerunning (Novice), Maker (Master)  
> **Equipment:** Light Chain, SA Handgun, Stun Baton, Workshop  
> **Threat:** Moderate  