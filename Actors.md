In Foundry, an [actor [↗︎]](https://foundryvtt.com/article/actors/) is anything that (1) can be represented by a token on the map, and (2) hold [items [↗︎]](https://foundryvtt.com/article/items/).

In the Cypher System game system, there are five different types of actors. Each actor type has its own wiki page with screenshots and further information. Below, you also find an explanation for [dragging & dropping items](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/Actors#dragging--dropping-items-between-actors) onto and between actors.

## PC

The PC actor type is meant for player characters. Double-clicking the actor in the Actors tab in the sidebar or the actor’s token on a scene opens up the [PC sheet](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/PC-Sheet). The token data is automatically linked to the actor.

## NPC

The NPC actor type is for all NPCs and creatures. Double-clicking the actor in the Actors tab in the sidebar or the actor’s token on a scene opens up the [NPC sheet](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/NPC-Sheet). NPCs come with a highly reduced data set. Only the level, the current and maximum Health values, Damage, and Armor are stored as numerical values in the data of the actor. All the other stats are stored as text in the Notes. NPCs can hold equipment items for loot.

NPC tokens are not linked to the actor data. The health bar and the level are automatically assigned to the resource bars of the tokens, but by default only visible to the GM.

### NPCs, Combat, and Initiative

If you add an NPC to the Combat Tracker, its initiative is not rolled, but based on its level instead (level × 3). Note that if you roll for initiative, 0.5 will be subtracted from the result. This is because on a tie, PCs go first. This will only show up in the chat, the result in the Combat Tracker will round up to the actual value. Since NPCs all act on the same initiative, an NPC stand-in token can be found in the [Actors Compendium]().

## Companion (Predation)

The Companion actor type is for Companions from Predation. Double-clicking the actor in the Actors tab in the sidebar or the actor’s token on a scene opens up the [Companion sheet](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/Companion-Sheet). The token data is linked to the actor data by default. As with NPCs, health and level are assigned to the resource bars of the token. Companions can hold equipment items.

The player of the Companion should have ownership of the actor. Depending on how you play, the owner of the companion (in-game) should have observer permission. This way, the player of the companion can fully play them, while the owner can still open the character sheet. Use limited permission for the companion if you use token vision and don’t want the owner to see what the companion sees.

## Community (Numenera Destiny)

The Community actor type is for Communities that use the community rules from Numenera Destiny. Double-clicking the actor in the Actors tab in the sidebar or the actor’s token on a scene opens up the [Community sheet](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/Community-Sheet). The token data is linked to the actor data by default.

I have made good experiences to just give all players ownership permission to communities, but you might want to limit that to limited or observer permission. Note that then the players can’t edit the community sheet.

## Marker

The Marker actor type is special, as it’s not meant to represent anything from the game, but it’s meant as a marker on the scene. I use them for XP, to count ammo, and Cyphers. You can see a screenshot of that in use in the [Design Principles](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/Design-Principles) section. Double-clicking the actor in the Actors tab in the sidebar or the actor’s token on a scene opens up the [Marker sheet](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/Marker-Sheet) Marker have a level and a quantity. The quantity can be used to have a counter in the [Combat Tracker](https://foundryvtt.com/article/combat/) (see blow).

### Marker as Counters and Effect Trackers

By default, Marker that have been added to the Combat Tracker decrease their quantity by one when they receive initiative. This can be deactivated and set to increase the quantity on initiative in the [Marker Sheet](https://github.com/mrkwnzl/cyphersystem-foundryvtt/wiki/Marker-Sheet). In the Combat Tracker Settings, you can set the tracked resource to “quantity.value” to have the quantity displayed directly in the combatants list.

This can be used to either have a timer, for example to see when an effect ends or when an event takes place (“the bomb explodes in 5 rounds”), or to count rounds after an event.

## Dragging & Dropping Items Between Actors

You can drag & drop all items between actors and from the item sidebar onto an actor to duplicate that item on the receiving character. How exactly this works depends on the type of item, but generally the original stays on the original actor and if the receiving character already has an item of that name and type, it can’t be duplicated. Items that have a quantity value (equipment, crafting material, and ammo) will get their quantity increased by the quantity of the origin item.

If you hold alt while dropping the item you can move the item, that is, it gets removed from the original actor. What it means to have an item removed depends on the item being dragged:

* When holding alt while dropping items that don’t have a quantity value (e. g. skills, abilities, cyphers, artifacts), you’ll get asked what you want to do with the original item. You can archive or delete it.

* When holding alt while dropping items that do have a quantity value (equipment, crafting material, and ammo), you’ll get asked how many of them you want to move to the other actor. The amount is then subtracted from the original actor. Note that you can’t move more items than the original actors has. The item never gets archived or deleted this way, even when the quantity of the original hits 0.

* When holding alt while dropping items that do have an empty quantity value (equipment, crafting material, and ammo), meaning that the quantity field on the sheet is empty and does not contain a number (not even “0”), you can simply specify how many of the item gets added to the receiving character. This is especially useful when you want to have items in the sidebar that can be added to characters unrestricted.

### Trading Between Players

Players can only drag & drop items between actors they own. That means that players can’t trade their items easily unless all players own all characters. A workaround would be a trading actor which is owned by all players. A Token actor (Trade) for that purpose can be found in the marker compendium. Example: If player A wants to give an item to player B, A would give it to the Trade actor first, and B would then take that item from the Trade actor. 

There are two reasons why you can’t directly drag & drop items between actors owned by different players. The first is so that not all players need ownership permission for the other characters. The second and more important reason is autonomy over your own character sheet. I don’t like the idea that someone can just drag and drop items to or from my character sheet. A trading actor is a simpler solution than a series of pop-up dialogs in which you need to confirm the trade for all parties, I believe.