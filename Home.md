# Earnings Tracker

## Overview
In Stardew Valley, money makes money. You buy seeds, grow them, and then sell the crops for a profit - which you then reinvest into other means of value generation. For players who are invested in optimizing their money-making strategies, it is useful to have a breakdown and visualization of their earnings over time.

Earnings Tracker is a mod that will keep track of all items that are either directly sold to a store or put in the shipping bin overnight. The mod will also organize the data by (custom) item categories and the day in which the item was sold. The tracked data will be displayed on a separate web interface with plans to move the display to an in-game menu in a later version. Pretty big data visualizations are also always nice to look at 😄 

## Current Solutions

### Stardew Valley
The game itself keeps track of a player's total earnings (an accumulation of the sell price of items shipped and directly sold to stores, displayed in the game's main menu) and also shows an end of day review of the items shipped that day.
* Total earnings only shows a single number, it would be useful to have a breakdown by category/day
* End of day review is limited to 5 categories (Farming, Foraging, Fishing, Mining, Other) when there are many more item categories in-game. The simplification is appropriate for more casual players but an additional detailed breakdown is, again, useful for efficiency-minded gameplay.
    * A few items seem miscategorized (ex. Sweet Gem Berry in Other, Joja Cola in Fishing)

### [Shipment Tracker (SMAPI Mod)](https://www.nexusmods.com/stardewvalley/mods/321?tab=description)
EarningsTracker is wholly inspired and is entirely written as an adjustment to this mod.
* Does not track items that are directly sold to stores
* Miscategorized items are untouched

## Project State
Started March 30, 2020, validated that most of what I want to do is possible, but nowhere near ready 😭 

## Future Improvements
* Move the web UI to an in-game menu, modify the UI to be in track with the SDV aesthetic
* Allow players to define their own custom categories
* Beyond earnings, keep track of a player's net worth, ie total value of current funds, inventory, items in chests, crops planted, buildings, animals, machines, etc.

## Notes
This is my first project working with SMAPI, C#, and JS 😅 