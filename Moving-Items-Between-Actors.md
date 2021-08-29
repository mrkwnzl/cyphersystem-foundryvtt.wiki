You can drag & drop all items between actors and from the item sidebar onto an actor to duplicate that item on the receiving character. How exactly this works depends on the type of item, but generally the original stays on the original actor and if the receiving character already has an item of that name and type, it can’t be duplicated. Items that have a quantity value (equipment, crafting material, and ammo) will get their quantity increased by the quantity of the origin item.

If you hold alt while dropping the item you can move the item, that is, it gets removed from the original actor. What it means to have an item removed depends on the item being dragged:

* When holding alt while dropping items that don’t have a quantity value (e. g. skills, abilities, cyphers, artifacts), you’ll get asked what you want to do with the original item. You can archive or delete it.

* When holding alt while dropping items that do have a quantity value (equipment, crafting material, and ammo), you’ll get asked how many of them you want to move to the other actor. The amount is then subtracted from the original actor. Note that you can’t move more items than the original actors has. The item never gets archived or deleted this way, even when the quantity of the original hits 0.

* When holding alt while dropping items that do have an empty quantity value (equipment, crafting material, and ammo), meaning that the quantity field on the sheet is empty and does not contain a number (not even “0”), you can simply specify how many of the item gets added to the receiving character. This is especially useful when you want to have items in the sidebar that can be added to characters unrestricted.

## Trading Between Players

Players can only drag & drop items between actors they own. That means that players can’t trade their items easily unless all players own all characters. A workaround would be a trading actor which is owned by all players. A Token actor (Trade) for that purpose can be found in the marker compendium. Example: If player A wants to give an item to player B, A would give it to the Trade actor first, and B would then take that item from the Trade actor. 

There are two reasons why you can’t directly drag & drop items between actors owned by different players. The first is so that not all players need ownership permission for the other characters. The second and more important reason is autonomy over your own character sheet. I don’t like the idea that someone can just drag and drop items to or from my character sheet. A trading actor is a simpler solution than a series of pop-up dialogs in which you need to confirm the trade for all parties, I believe.

[Nice(TSY) Cypher System Add-ons [↗︎]](https://foundryvtt.com/packages/nice-cypher-add-ons) adds a trade button to character sheets, whith which you can trade directly between characters.