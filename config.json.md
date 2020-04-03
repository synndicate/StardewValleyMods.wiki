Currently the config.json allows for customizing which items/object categories the mod will use when saving its data.
Default values are what vanilla SDV uses

example below uses the defaults but moves Coffee (395) to farming and the sellToFishShop (-23) categories to fishing

~~~
{
  "CustomCategories": {
    "Farming": {
      "itemIDs": [
        395
      ],
      "objectCategories": [
        -80,
        -79,
        -75,
        -26,
        -14,
        -6,
        -5
      ]
    },
    "Foraging": {
      "itemIDs": [
        296,
        396,
        402,
        406,
        410,
        414,
        418
      ],
      "objectCategories": [
        -81,
        -27
      ]
    },
    "Fishing": {
      "itemIDs": [],
      "objectCategories": [
        -23,
        -20,
        -4
      ]
    },
    "Mining": {
      "itemIDs": [],
      "objectCategories": [
        -15,
        -12,
        -2
      ]
    }
  }
}
~~~