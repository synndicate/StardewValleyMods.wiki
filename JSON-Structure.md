mod will create a json file at /path/to/mod/data/EarningsData+saveFolderName.js

this will contain all of the data captured by the mod

## Structure

snippet of full tree (just a day's shipping part)
~~~
{
    "sdv-earnings-tracker": {
        "total": 0,
        "shipped": {},
        "store": {},
        "animals": 0,
        "mail": 0,
        "quest": 0,
        "trash": 0,
        "unknown": 0,
        "years": [{
            "total": 0,
            "shipped": {},
            "store": {},
            "animals": 0,
            "mail": 0,
            "quest": 0,
            "trash": 0,
            "unknown": 0,
            "seasons": [{
                "total": 0,
                "shipped": {},
                "store": {},
                "animals": 0,
                "mail": 0,
                "quest": 0,
                "trash": 0,
                "unknown": 0,
                "weeks": [{
                    "total": 0,
                    "shipped": {},
                    "store": {},
                    "animals": 0,
                    "mail": 0,
                    "quest": 0,
                    "trash": 0,
                    "unknown": 0,
                    "days": [{
                        "total": 0,
                        "shipped": {
                            "total": 0,
                            "farming": {
                                "total": 0,
                                "items": [{
                                    "name": "",
                                    "qty": 0,
                                    "value": 0
                                }]
                            },
                            "foraging": {},
                            "fishing": {},
                            "mining": {},
                            "other": {}
                        },
                        "store": {},
                        "animals": 0,
                        "mail": 0,
                        "quest": 0,
                        "trash": 0,
                        "unknown": 0
                    }]
                }]
            }]
        }]
    }
}
~~~