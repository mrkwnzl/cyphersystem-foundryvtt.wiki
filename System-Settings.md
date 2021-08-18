There are three system settings in the Cypher System. You can reach them via Game Settings > Configure Settings > System Settings.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/develop/screenshots/system_settings.png" width=500px>

## Roll Macros Use Effective Difficulty

Usually, the steps eased or hindered on a roll macro don’t change what difficulty the roll beats. For example, if you attempt a task that is eased by 2 steps, and you roll a 6 (which beats difficulty 2), the roll macro tells you that the difficulty is eased by 2 steps and that you beat difficulty 6. The rationale is that in Cypher System games, the difficulty is determined *before* the roll is made. If the difficulty falls below 1 or raises above 6, no roll is made at all. That’s why the quick roll macro is usually sufficient. The eased roll & hindered roll macros are then used to remind the GM by how many steps the difficulty was eased or hindered. This is useful when the players don’t know the difficulty or when multiple PCs are rolling at the same time. The GM can then determine whether the difficulty was beaten or not.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/develop/screenshots/macro_roll_6_eased_2.png" width=500px>

There is a common house rule, however, which skips the step of determining the difficulty before the role. In this case, the steps eased or hindered are added or subtracted, respectively, from the beaten difficulty. This is what I call “effective difficulty.” For example, if you attempt a task that is eased by two steps, and you roll a 6 (which normally beats difficulty 2), the roll macro tells you that the difficulty is eased by 2 steps and that you beat difficulty *4 (2+2)*.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/develop/screenshots/macro_roll_6_eased_2_effective.png" width=500px>

If you turn this setting on, all roll macros and roll buttons will calculate the effective difficulty.

## Roll Buttons on Character Sheets

This setting will enable roll buttons on PC character sheets. These roll buttons have the same functionality as item macros. The defaults for these rolls can be set for each item using the item settings on the item sheets.

## Use All-in-One Dialog as Default

Normally, roll buttons and item macros (macros created by dragging items onto the macro bar) are quick rolls (macros that roll immediately) with some additional information in the chat output. For example, a skill roll will take the skill level into account and tell you that a roll is eased by 1 or two steps when the skill is trained or specialized, respectively. 

You can open up the All-in-One dialog by holding alt while using a roll button or item macro. This setting reverts that behavior so that clicking the roll button or item macro brings up the All-in-One dialog while alt-clicking quick rolls.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/develop/screenshots/all-in-one_dialog.png" width=500px>

## Show Welcome Message

By default, a welcome message, which includes links to this wiki and Github, is sent to the chat each time you open your world. By disabling this option, no message is getting sent.