There are three system settings in the Cypher System. You can reach them via Game Settings > Configure Settings > System Settings.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/system_settings.png" width=500px>

## Roll Macros Use Effective Difficulty

Usually, the steps eased or hindered on a roll macro don’t change what difficulty the roll beats. For example, if you attempt a task that is eased by 2 steps, and you roll a 6 (which beats difficulty 2), the roll macro tells you that the difficulty is eased by 2 steps and that you beat difficulty 6. The rationale is that in Cypher System games, the difficulty is determined *before* the roll is made. If the difficulty falls below 1 or raises above 6, no roll is made at all. That’s why the quick roll macro is usually sufficient. The eased roll & hindered roll macros are then used to remind the GM by how many steps the difficulty was eased or hindered. This is useful when the players don’t know the difficulty or when multiple PCs are rolling at the same time. The GM can then determine whether the difficulty was beaten or not.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/macro_roll_6_eased_2.png" width=500px>

There is a common house rule, however, which skips the step of determining the difficulty before the role. In this case, the steps eased or hindered are added or subtracted, respectively, from the beaten difficulty. This is what I call “effective difficulty.” For example, if you attempt a task that is eased by two steps, and you roll a 6 (which normally beats difficulty 2), the roll macro tells you that the difficulty is eased by 2 steps and that you beat difficulty *4 (2+2)*.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/macro_roll_6_eased_2_effective.png" width=500px>

If you turn this setting on, all roll macros will calculate the effective difficulty.

## Item Macros Use All-in-One Dialog

Normally, Item Macros (macros created by dragging items unto the macro bar) are Quick Roll macros (macros that roll immediately) with some additional information in the chat output. For example, a skill macro will take the skill level into account and tell you that a roll is eased by 1 or two steps when the skill is trained or specialized, respectively. Ability macros will tell you the cost (but will not automatically subtract the cost from the character; use the All-in-One template if you want that kind of automation) and roll.

If you turn this setting on, item macros are not Quick Roll macros, but All-in-One Roll macros. That means that the All-in-One Roll dialog opens when you use the Item Macros, where the information that is displayed normally is pre-set in the dialog. For example, a skill macro will pre-select the skill level of the skill, while an ability macro will pre-enter the cost into the cost field.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/all-in-one_dialog.png" width=500px>

## Show Welcome Message

By default, a welcome message, which includes links to this wiki and Github, is sent to the chat each time you open your world. By disabling this option, no message is getting sent.