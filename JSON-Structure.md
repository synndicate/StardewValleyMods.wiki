mod will create a json file at /path/to/mod/data/EarningsData+<saveFolderName>.js

this will contain all of the data captured by the mod

## Structure

snippet of full tree (just a day's shipping part)
~~~
{
  "Total": 2165,
  "Categories": {
    "Farming": {
      "Total": 530,
      "Items": [
        {
          "Name": "Apple",
          "Qty": 1,
          "Price": 100
        },
        {
          "Name": "Cactus Fruit Jelly",
          "Qty": 1,
          "Price": 200
        },
        {
          "Name": "Cheese",
          "Qty": 1,
          "Price": 230
        }
      ]
    },
    "Foraging": {
      "Total": 160,
      "Items": [
        {
          "Name": "Chanterelle",
          "Qty": 1,
          "Price": 160
        }
      ]
    },
    "Fishing": {
      "Total": 900,
      "Items": [
        {
          "Name": "Angler",
          "Qty": 1,
          "Price": 900
        },
        {
          "Name": "Broken CD",
          "Qty": 1,
          "Price": 0
        }
      ]
    },
    "Mining": {
      "Total": 225,
      "Items": [
        {
          "Name": "Basalt",
          "Qty": 1,
          "Price": 175
        },
        {
          "Name": "Baryte",
          "Qty": 1,
          "Price": 50
        }
      ]
    },
    "Other": {
      "Total": 350,
      "Items": [
        {
          "Name": "Acorn",
          "Qty": 1,
          "Price": 20
        },
        {
          "Name": "Bean Starter",
          "Qty": 1,
          "Price": 30
        },
        {
          "Name": "Cheese Cauliflower",
          "Qty": 1,
          "Price": 300
        }
      ]
    }
  }
}
~~~