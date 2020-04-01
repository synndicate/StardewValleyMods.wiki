sdv has many ways a player can "earn" money, as tracked by the stat total money earned

the goal for this mod is to account for 100% of that value

the hope is that we can hobble together unique combinations of attributes we can check in order to account for every possibility. this of course will need a final sanity-robustness check to future-proof other means of income. this is critical to the mod's viability


***


code scrape (for ```.Money =``` and .```.Money +=```)

total earnings is added to whenever the player.money field is set to a greater value than current

| Source | Means of income |
| --- | --- |
| ```Debric.cs:808``` | Code allows for finding coins when breaking a certain debris type |
| ```Game1.cs:5740``` | **Shipping bin income on new day** |
| ```Game1.cs:9858,10335,10964``` | Debug commands affect in-game stats, also affects CJB Cheats |
| ```Bus.cs:95,136``` | Looks like some unimplemented dialogue from talking to ppl on the bus can earn money |
| ```AnimalQueryMenu.cs:252``` | **Selling animals** |
| ```LetterViewerMenu.cs:188``` | **Money as mail attachment** |
| ```QuestLog.cs:249``` | **Accepting quest reward** |
| ```Utility.cs:7765``` | **Trashing in upgraded trash can** |

blanket not checking multiplayer

***

## Solutions

### Option 1
Use update tick to periodically check and update total money earned. removing an item from inventory and earning money from anything besides selling the item will be misattributed
* expensive 😕

### Option 2
Update total money earned on MenuChanged events

### Option 3
Update total money earned on Input events
* expensive 😕
* impractical?

### Moving Forward
* will ignore coin debris and bus dialogue
* ~will check update ticks and inventory change only when current location is a store (seed shop, fish shop, marnies)~
    * time/effort/resources not worth benefit until detect major discrepancies during testing
* will check on menu change for above menus


