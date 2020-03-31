Each item has an in-game category (ex. Strawberry is a **Fruit**, Pickles are an **Artisan Good**) that we want to leverage to structure the data. See [how the game stores and parses object data](https://stardewvalleywiki.com/Modding:Object_data). There are over 30 categories but some of these categories are not useful for understanding where our earnings are coming from (ex. sellAtPierresAndMarnies).

EarningsTracker, while trying to change as little as possible, provides its own set of categories that subjectively seem more practical and defines a mapping between the in-game item categories to the custom ones. (Category mapping will be fully customizable by players in future versions)

## Current Categories for EarningsTracker
1. Artisan Goods
1. Animal Products
1. Cooking
1. Crops
1. Foraging
1. Fishing
1. Minerals/Gems
1. Monster Loot
1. Equipment
1. Resources
1. Trash
1. Other
1. Decor*

\* Decor items are implemented as unsellable in vanilla SDV, but some mods change this

See [how the game stores and parses object data](https://stardewvalleywiki.com/Modding:Object_data) for SDV's categories.

## Current Mapping
Most categories are mapped as a whole

| EarningsTracker | SDV |
|----------|-------------|
| Artisan Goods | Artisan Goods, Syrup |
| Animal Products | Egg, Meat, Milk, SellAtPierresAndMarnies |
| Cooking | Cooking |
| Crops | Flowers, Fruits, Seeds, Vegetables |
| Foraging | Greens, SellAtFishShop |
| Fishing | Fish |
| Minerals/Gems | Gems, Minerals |
| Monster Loot | MonsterLoot |
| Equipment | Boots, Rings, Weapons |
| Resources | BuildingResource, MetalResource |
| Trash | Trash |
| Other | Artifact, Bait, Crafts, Fertilizers, Tackles |

### Exceptions
The items below do not follow the mapping above and instead are specifically placed in a different (more appropriate) category

| Item | EarningsTracker | SDV | Notes |
|----------|-------------|-------------| ----- |
| Coffee | Artisan Goods | Craft | Mod could also potentially change coffee to receive Artisan bonuses |
| Foraging Fruits | Foraging | Fruits | Vanilla SDV makes the same exception in its end of day review |
| Foraging Flowers | Foraging | Flower | Vanilla SDV makes the same exception in its end of day review |
| Mixed Seeds | Crops | Other | |
| Sweet Gem Berry | Crops | Other | |
| Truffle | Animal Goods | Foraging | |
| Wild Seeds | Foraging | Seeds | All other seeds are in Crops in EarningsTracker |
