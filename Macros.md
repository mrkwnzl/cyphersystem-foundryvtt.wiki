There are basically three types of macros in the Cypher system already prepared for use in your game: (1) roll macros, (2) utility macros, and (3) secret settings. The macros are found in a compendium each. There’s another type of macro, item macros, which are not found in the compendia, but are created by dragging items onto the hotbar.

## Roll Macros

Roll macros are there for various dice rolls. This includes:

- **Simple Dice:** Macros for simple d6, d10, d20, and d100 rolls. You can use these, for example, for rolling on tables, recovery rolls, or depletion rolls.

- **Quick Roll:** This is a quick stat roll without any modifiers. Just use the macro and see the stat roll result. There is also a quick roll template, which can be used to add some information, pool cost, and difficulty modifier to a quick roll.

- **Eased/Hindered Roll:** These macros are the same as quick roll macros, but with a dialog where you can enter by how many steps the roll is eased or hindered.

- **All-in-One Roll:** This is a macro that opens up the All-in-One roll dialog, where you can modify about any aspect of a stat roll, including Effort, pool point cost, and damage. Within the macro (by editing it), different defaults can be set for the macro.

- **Defense Rolls:** There are three defense rolls prepared for each stat. These are based on the All-in-One roll macro and serve as an example of a modified macro with different defaults.

- **Recovery Roll:** This is a quick recovery roll, using the roll formula defined on the character sheet. Note that this only rolls the die, you have to add the pool points to the pools yourself.

## Utility Macros

Utility macros are macros with which you can interact with the values of actors or the world. These include:

- **Archive/Unarchive Items with [Tag]:**

- **Count Quantity:** 

- **Propose an Intrusion:**

- **Quick Change Values:**

- **Spend Effort:**

- **Translate to [Recursion]:** 

## Secret Settings

These macros are for some minor settings and interacting with other modules. In order to keep the system and its options as slim as possible, these options have been moved to macros. Most of you won’t need these macros on a regular basis, but for people who really want something to work a little bit differently, these macros are handy. The names of the macros are prefixed with its scope in brackets. For example, [World] is used for world-wide settings, while [Actor] applies to single actors and [Module] is used for macros that interact with certain modules. They include:

- **[Actor] Toggle Armor in Inventory of non-PC Actors:**

- **[Actor] Toggle Attacks in Inventory of non-PC Actors:**

- **[Module: Bar Brawl] Reset All Token Settings:**

- **[Module: Drag Ruler] Reset All Token Settings:**

- **[Module: Drag Ruler] Toggle Drag Ruler for Token:**

- **[World] Change Symbol for Fractions:** 

## Item Macros

**Note:** This has changed in v1.21.0. See [Item Macros before v1.21.0](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/Item-Macros-Before-v1.21.0) for more information if you are using an earlier version or if you have item macros from earlier versions.

Item macros are created by dragging items from a character sheet onto the hotbar. The resulting macros are roll macros for these items, and as such can only be used by the actor the item belongs to. By default, these are quick roll macros, skipping the All-in-One roll dialog, unless this has been changed in the system settings.

Item macros work the same as the All-in-One roll macro or the optional roll buttons on the character sheets, meaning that pool point costs are calculated automatically using the same modifiers as the All-in-One roll macro. The values are used either from (1) the macro itself or (2) the roll button defaults (if the item has those) or the system default (if the item doesn’t). Only items that have a roll button have roll button defaults, so items that do not have a roll button on the character sheet either use the values specified in the macro or the system defaults. Specifically, this means:

- (Teen) skills, power shifts, (teen) attacks, and (teen) abilities use the values specified in the macros. If there are no values specified in the macros (which is the default when an item macro is created), the roll button defaults are used. The roll defaults can be changed on the item sheets.

- Ammo, (teen) armor, artifacts, cyphers, equipment, (teen) lasting damage, materials, and oddities use the values specified in the macros. If there are no values specified in the macros (which is the default when an item macro is created), the system defaults are used.

The system defaults are this:

| Key                        | Value      |
| -------------------------- | ---------- |
| Pool                       | Any Pool   |
| Skill                      | Practiced  |
| Assets                     | 0          |
| Effort to ease the task    | None       |
| Effort for other usees     | None       |
| Damage                     | 0          |
| Effort for extra damage    | None       |
| Damage per level of Effort | 3          |
| Difficulty                 | eased by 0 |
| Pool point cost            | 0          |

## Setting Up Macros

Go the the Compendium tab in the sidebar and select “Cypher System Macros.” There you find a number of macros, which are explained in more detail in the Macro section. If you right-click a macro and select “Import Entry,” the macro gets copied into the Macros Directory of the world. You can access that by clicking the small folder icon to the left of your Macro Bar. In order for your players to be able to use the macros in the Macros Directory you need to give your players the proper permission for each macro. You can do that by right-clicking the macro, select “Configure Permission,” and then give all players any permission (Limited works, if you don’t want that the players edit the macros). From there, you can drag & drop the macros onto the Macro Bar.

Alternatively, you can drag & drop the macros right from the compendium onto the macro bar. The players can do that as well, so there’s no need for giving any permissions. Note that all macros will be in the Macros Directory of the GM, so if all your players have the Quick Roll macro dragged from the compendium onto the Macro Bar, the GM will have one Quick Roll macro for each player in their Macros Directory.

## Customizing Macros

The [All-in-One Roll]() macro and [Item Roll]() macro can be customized so that different defaults can be used. The [Quick Roll (All-in-One Template)]() is designed so that you can create your own roll macro and automate most aspects of a roll, much like you do with the All-in-One Roll macro, but without the dialog. Refer to the specific macro sections for an explanation on how to customize the macros.