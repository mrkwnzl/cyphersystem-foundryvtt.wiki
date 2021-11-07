You can drag & drop all items between actors and from the item sidebar onto an actor to duplicate that item on the receiving character. How exactly this works depends on the type of item:

* **(Teen) Skills, Power Shifts, Lasting Damage, (Teen) Attacks, (Teen) Armor, Abilities, Cyphers, Artifacts, and Oddities:** You’ll get asked what you want to do with the original item. You can archive or delete it. If the receiving actor already has an item with that name, it will get duplicated. Holding alt while dragging & dropping will keep the original item on the original actor unchanged.

* **Equipment, Crafting Material, and Ammo:** You’ll get asked how many of them you want to move to the other actor. The amount is then subtracted from the original actor. Note that you can’t move more items than the original actors has. The item never gets archived or deleted this way, even when the quantity of the original hits 0. Holding alt while dragging & dropping will add the full amount of items on the receiving character and keep the original item on the original actor unchanged.

    If these items have an empty quantity value, meaning that the quantity field on the sheet is empty and does not contain a number (not even “0”), you can simply specify how many of the item gets added to the receiving character. This is especially useful when you want to have items in the sidebar that can be added to characters unrestricted.

## Trading Between Players

Players can only drag & drop items between actors they own. That means that players can’t trade their items easily unless all players own all characters. A workaround would be a trading actor which is owned by all players. A Token actor (Trade) for that purpose can be found in the marker compendium. Example: If player A wants to give an item to player B, A would give it to the Trade actor first, and B would then take that item from the Trade actor. 

There are two reasons why you can’t directly drag & drop items between actors owned by different players. The first is so that not all players need ownership permission for the other characters. The second and more important reason is autonomy over your own character sheet. I don’t like the idea that someone can just drag and drop items to or from my character sheet. A trading actor is a simpler solution than a series of pop-up dialogs in which you need to confirm the trade for all parties, I believe.

[Nice(TSY) Cypher System Add-ons [↗︎]](https://foundryvtt.com/packages/nice-cypher-add-ons) adds a trade button to character sheets, whith which you can trade directly between characters.