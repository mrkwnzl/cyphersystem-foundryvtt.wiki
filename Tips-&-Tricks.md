## Archiving List Items

You can find an explanation about archiving list items [here](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/PC-Sheet#tabs-item-macros-descriptions-and-the-archive).

## Dragging & Dropping Items Between Actors

You can find an explanation of how to drag & drop items between actors [here](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/Actors#dragging--dropping-items-between-actors).

## Copy & Pasting from a PDF

[to do]

## Macros and Roll Buttons on Character Sheets (in the Description of Items)

You can create your own macros and roll buttons on the character sheet by creating clickable HTML links that appear in the description of list items.

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/roll_buttons_in_description.png" width=500px>

### Creating Roll Buttons in the Description

1. Open the sheet of the item and open the editor in HTML mode with the `<>` button.
2. Write this HTML: `<a class="inline-roll roll" title="" data-mode="roll" data-flavor="" data-formula="[FORMULA]">[TEXT]</a>`
3. Replace `[FORMULA]` and `[TEXT]` with the roll formula and the text the buttons should read.
4. Optional: You can add a flavor text within the quotation marks of `flavor=""`. This will appear in the chat log.

This is what the HTML-Editor looks like:

<img src="https://raw.githubusercontent.com/mrkwnzl/cyphersystem-foundryvtt/main/screenshots/HTML_editor_roll_buttons.png" width=500px>

### Creating Macros in the Description

1. Create a macro by dragging the item in question onto the macro bar.
2. Open the sheet of the item.
3. Open the editor of the item and drag the macro onto the editor. The automatic link has been created.
4. Open the HTML mode of the editor with the `<>` button.
5. Write this HTML: `<a class="entity-link" data-entity="Macro" data-id="[MACRO ID]">[TITLE]</a>`
6. Replace `[MACRO ID]` and `[TITLE]` with the macro id from the automatically created link and whatever title you like. Note: Keep the quotation marks around the macro id!
7. Optional: Remove the automatically created link.
8. Optional: Remove the macro from the macro bar, but do not delete the macro from the macro directory!

This is what the HTML editor looks like:

<img width="500" src="https://user-images.githubusercontent.com/40534855/106351875-43d20b00-62df-11eb-9405-a302f5b52eeb.png">

The first line is the automatically created link, second one is the HTML link. With that, you can create your own macros for all kinds of stuff and put the buttons onto the sheet. Create a macro to spend Pool points and put the button into the description of an ability. Create a skill roll macro which also includes easements from power shifts and create one button for the skill alone and one for its use including the power shift. Use the All-in-One template to create multiple defaults for different situations and put multiple of those into abilities, skills, attacks, or equipment.

This is what it will look like on the character sheet:

<img width=500px src="https://user-images.githubusercontent.com/40534855/106351776-8ba46280-62de-11eb-813b-bb47e8856a71.png">

You can remove the first line (the automatically created link) safely and replace it with whatever you like.

## Sending the Description of Skills, Abilities, and Equipment to the Chat

When you ctrl/cmd-click the name of an item, the description will be sent to the chat instead of showing the description on the character sheet.

## Sorting & Categorizing Skills, Abilities, and Equipment

[to do]

## Templates for Actors & Items

[to do]