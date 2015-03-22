![LoveLive! School Idol API Logo](http://i.imgur.com/iICRSYZ.png)

# Documentation

If you're a developer and you would like to get the cards of the game in a convenient format, we provide a public REST API to get the cards and events.

It returns __JSON objects__ that you can easily parse and use in your own tools or services.

_Note that since we provide this service for free, unfortunately, we cannot 100% guarantee its uptime. However, we believe our architecture is reliable enough to be used in a production environment._

### Get the list of cards

```json
GET http://schoolido.lu/api/cards/

{
    "count": 533,
    "next": "http://schoolido.lu/api/cards/?page=2",
    "previous": null,
    "results": [
        {
            "id": 509,
            "name": "Minami Kotori",
            "japanese_name": "南ことり",
            "japanese_collection": "おせち編",
            "rarity": "SR",
            "attribute": "Cool",
            "japanese_attribute": "クール",
            "is_promo": false,
            "promo_item": null,
            "release_date": "2015-01-05",
            "japan_only": true,
            "event": {
                "japanese_name": "Score Match Round 15",
                "english_name": "Score Match Round 15",
                "beginning": "2015-01-05",
                "end": "2015-01-15",
                "japan_current": false,
                "world_current": false,
                "cards": [
                    508,
                    509
                ]
            },
            "is_special": false,
            "hp": 3,
            "minimum_statistics_smile": 2760,
            "minimum_statistics_pure": 2420,
            "minimum_statistics_cool": 3610,
            "non_idolized_maximum_statistics_smile": 3590,
            "non_idolized_maximum_statistics_pure": 3250,
            "non_idolized_maximum_statistics_cool": 4440,
            "idolized_maximum_statistics_smile": 3870,
            "idolized_maximum_statistics_pure": 3530,
            "idolized_maximum_statistics_cool": 4720,
            "skill": "Perfect Lock",
            "japanese_skill": "幸せの香り",
            "skill_details": null,
            "japanese_skill_details": "",
            "center_skill": "Cool Heart",
            "japanese_center_skill": "クールハート",
            "japanese_center_skill_details": "",
            "card_image": "http://schoolido.lu/static/cards/509.jpg",
            "card_idolized_image": "http://schoolido.lu/static/cards/509idolized.jpg",
            "round_card_image": "http://schoolido.lu/static/cards/509round.jpg",
            "website_url": "http://schoolido.lu/cards/509/",
            "owned_cards": null
        },
        ...
    ]
}

```

#### Navigate, Search, Filter & Order

* Navigate through pages using the `page` parameter:
  * `GET http://schoolido.lu/api/cards/?page=6`
* Search using `search`:
  * `GET http://schoolido.lu/api/cards/?search=Eli`
  * _Will search through 'name', 'japanese_name', 'skill', 'japanese_skill', 'skill_details', 'japanese_skill_details', 'center_skill', 'japanese_center_skill','japanese_center_skill_details','japanese_collection','promo_item','event__english_name','event__japanese_name'_
* Filter results using the exact values of `name`, `rarity`, `attribute`, `japanese_collection`, `hp`, `skill`, `center_skill`:
  * `GET http://schoolido.lu/api/cards/?rarity=UR&attribute=Smile`
* Filter results using `True` or `False` for `is_promo`, `is_special` or `is_event`:
  * `GET http://schoolido.lu/api/cards/?is_event=True`
* Sort results by any field using `ordering`:
  * `GET http://schoolido.lu/api/cards/?ordering=name`
* To get default images instead of empty fields, use `imagedefault` with `True` or `False`:
```json
GET http://schoolido.lu/api/cards/?ordering=name

...
            "card_image": "http://localhost:9000/static/default-Cool.png",
	    "card_idolized_image": "http://localhost:9000/static/default-Cool.png",
	    "round_card_image": "http://localhost:9000/static/circle-Cool.png",
...
```
* To fill information about the cards owned by a user, use `account` (otherwise the field is null):
```json
GET http://schoolido.lu/api/cards/?account=1

...
            owned_cards: [
                {
                    "idolized": false,
                    "stored": "Deck",
                    "expiration": null,
                    "max_level": false,
                    "max_bond": false
                }
            ]
...
```

### Get a single card

```json
GET http://schoolido.lu/api/cards/{id}/

See output above.
```

### Get only card ids

```json
GET http://schoolido.lu/api/cardids/

[
    1,
    2,
    3,
    ...
]
```
This endpoint allows you to get only the card ids instead of the whole card objects
and is not paginated, so you get all the results at once.
All search, filter and order parameters of the regular card endpoint work here as well.

### Get the list of events

```json
GET http://schoolido.lu/api/events/

{
    "count": 43,
    "next": "http://schoolido.lu/api/events/?page=2",
    "previous": null,
    "results": [
        {
            "japanese_name": "みんな集まれ! Sweet Holiday ことりのおやつ",
            "english_name": "Sweet Holiday",
            "beginning": "2013-05-03",
            "end": "2013-05-16",
            "japan_current": false,
            "world_current": false,
            "cards": [
                74,
                75
            ]
        }, ...
    ]
}
```

#### Navigate, Search

* Navigate through pages using the `page` parameter:
  * `GET /api/events/?page=2`
* Search through english or Japanese names using the `search` parameter:
  * `GET /api/events/?search=medley`
* Sort results by any field using `ordering`:
  * `GET /api/events/?ordering=english_name`