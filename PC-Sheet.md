The PC sheet consists of the basic information in the sheet header and tabs for Skills, Combat, Abilities, Equipment, Notes, and Settings. All list items can be clicked to reveal the description of the item. If you ctrl-click, the description will be send to the chat instead.

Below, you find info about the [Unmasked mode](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/PC-Sheet#general-settings) and [creating macros from list items](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/PC-Sheet#creating-macros-from-list-items).

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_sheet.png" width=500px>

## Basic Info

In the upper half of the character sheet, you’ll find all the PC’s basic info. Character sentence at the top, advancements, and game stats and Pools. 

Some values need frequent and quick changes, such as the pools and the XP (**1**). These values have up and down buttons, which will increase or decrease the Pools by one. When you hold ctrl/cmd while clicking, the values are increased/decreased by ten instead. The pools Might, Speed, and Intellect can be reset by clicking the labels, which will set the current value to the maximum pool value.

You can customize the basic info in the settings. You can activate an **additional Pool**, for example when using the Lucky descriptor (**2**).
You can also activate an **additional sentence field** (**3**). This can be used for the Dominion of the PC in Gods of the Fallen, a race descriptor, or to specify the PC’s type’s flavor.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_header_options.png" width=500px>

## Tabs, Item Macros, Descriptions, and the Archive

Below the basic info is the tab area, with various tabs for further info. See below for specific explanations. Mostly, the content of the tabs are lists for skills, attacks, abilities, and equipment. You can drag & drop all list items unto the Macro Bar (skills, attacks, abilities, equipment) to create Quick Roll macros. With the system setting “Item Macros Use All-in-One Dialog,” the All-in-One dialog is used instead, where the relevant fields are populated automatically. See [Item Macros]() for more information.

All list items can have a description, which can be shown in the list by clicking on the item name. When you ctrl/cmd-click the name of an item, the description will be sent to the chat instead.

List items can be archived, which will send the item to the bottom of the list and grey it out. If you want to delete an item permanently, hold ctrl/cmd while archiving or unarchiving the item. Archiving can be used to show which items the PC does not have current access to. Equipment, weapons, and armor might be temporarily left in the quarters. When playing The Strange, different Recursions give access to different abilities, which can temporarily be archived to signify that an ability is not available in the current Recursion. You can hide archived items in the settings tab.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/archived_items.png" width=500px>

## Skills Tab

In the Skills tab, all the PC’s skills are listed. This list is sorted alphabetically by default, but you can set it to sort by skill rating first, and alphabetically second.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_skill_tab.png" width=500px>

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_skill_tab_sorted.png" width=500px>

## Combat Tab

In the Combat tab, all the combat relevant information is listed. By default, these are Damage Track & Recovery Rolls, Attacks, and Armor sections.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_combat_tab.png" width=500px>

In the **Damage Track**, you can set the PC to being *hale*, *impaired*, *debilitated, and, for completeness’ sake, *dead*. If the PC is **impaired**, the Speed Effort penalty is taken into accounts in the [All-in-One macros](). If the PC is **debilitated**, you can’t use the All-in-One macros since the PC cannot take any actions. If you need to make a roll while being debilitated, use a [Quick Roll macro]() instead. 

The **Recovery Roll formula** is used in the [Recovery Roll macro](). In the settings, you can activate **up to four additional 1 Action recoveries**. 

When entering **Attacks**, include the skill rating in the number of steps the attack is eased or hindered. This is not calculated automatically. 

When you deactivate **Armor**, its values are not included in the totals. The armor total values are used in the [All-in-One macros]() and [Spend Effort macro]().

In the settings, you can add two more sections to the Combat tab. In the **Lasting Damage** section, you can enter lasting damage effects (most prominently used by Vurt; see Cypher System Rulebook Revised, p. 436). In the **Ammo** section, you can tally all our ammo.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_combat_tab_options.png" width=500px>

## Abilities Tab

In the Abilities tab, all the PC’s abilities are listed.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_abilities_tab_show_description.png" width=500px>

## Equipment Tab

In this tab, all your equipment, gear, and other possessions are listed. In the settings, you can add sections for **currency**, **Cyphers**, **Artifacts**, **Oddities**, and **crafting material**.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_equipment_tab.png" width=500px>

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_equipment_tab_cyphers_artifacts.png" width=500px>

## Notes Tab

In the Notes tab, you find a text field for any notes you might want to add to the PC.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/pc_notes_tab.png" width=500px>

## Settings Tab

### General Settings

* **Game Mode:** Here you can choose between the default Cypher System and Unmasked. If you choose Unmasked, The Mask and Teen Sheet gets activated. Your character defaults to the mask form, but you’ll find a switch next to your character name where you can switch to the teen form. Your pools, skills, Combat Sheet, and abilities get replaced with the ones from the teen. You still only have shared recovery rolls, though, as per the rules.
* **Bonus to Initiative Rolls:** Here you can add a bonus or malus to the initiative roll in the combat tracker. This is to support the optional rule in Cypher to act in order of the initiative roll result. Add -3/3/6 for inability/trained/specialized in initiative rolls.
* **Additional Sentence Field:** This add another text field next to your focus. Use this for your domain in Gods of the Fall, your race in Shotguns & Sorcery, or the flavor of your type. You can rename this field.
* **Additional Pool:** This adds a fourth pool to your stat pools. This one doesn’t have an Edge, though. Use this for Luck, Determination, or the Datasphere. You can rename this pool.
* **Hide Archive:** List items (skills, attacks, armor, abilities, equipment, etc.) can be archived. In that case, the item is moved to the end of the list and greyed out. With this setting, archived items are hidden instead.

### Skills Tab

* **Sort Skills by Rating:** This sorts the skills by rating first (from Specialized to Inability) and alphabetically second.
* **Power Shifts:** This adds a list of Power Shifts to the Skill Tab. You can rename those, for example to “Divine Shifts” (Gods of the Fall) or “Blood Shifts” (Stay Alive!).

### Combat Tab

* **Additional Recovery Rolls:** This adds additional checkboxes to the 1 Action recovery rolls. If you play in Unmasked Mode, those get only added to your Mask Form, as they most likely come from Power Shifts.
* **Lasting/Permanent Damage:** This adds a list for lastinf and permanent damage to your Combat Tab. Use this when you use the optional rule for lasting damage (Cypher System, 436; Numenera Discovery, 344) or when playing Vurt.
* **Amoo List:** This adds an ammo list to the Combat tab.

### Equipment Tab

* **Currency:** This adds a currency field in the Equipment Tab. Select how many units of currency you need. You can rename the currency for your game.
* **Hide Currency Names (Tooltip-only Mode):** This hides the names of the currency units, but will show up in a tooltip if you hover over the field. Activate this if you want to have more space in the tab available.
* **Cyphers, Artifacts, Oddities, and Crafting Material:** This adds lists for cyphers, artifacts, oddities, and crafting material in the Equipment Tab. Use this if your game has these. You can rename the crafting material to something fitting for your game.

## Creating Macros from List Items

You can drag & drop all list items unto the Macro Bar (skills, attacks, abilities, equipment) to create Quick Roll macros. With the system setting “Item Macros Use All-in-One Dialog,” the All-in-One dialog is used instead, where the relevant fields are populated automatically. See [Item Macros]() for more information.