_[Full API Documentation](http://schoolido.lu/api/)_

### Get a card by id

```json
GET http://schoolido.lu/api/cards/{id}/

{
    "id":136,
    "idol":{
        "school":"Otonokizaka Academy",
        "name":"Koizumi Hanayo",
        "note":"To get the full idol object, use the parameter \"expand_idol\"",
        "year":"First",
        "main_unit":"μ's",
        "japanese_name":"小泉 花陽",
        "sub_unit":"Printemps"
    },
    "japanese_collection":"動物編",
    "translated_collection":"Animal",
    "rarity":"SR",
    "attribute":"Pure",
    "japanese_attribute":"ピュア",
    "is_promo":false,
    "promo_item":null,
    "promo_link":null,
    "release_date":"2013-08-20",
    "japan_only":false,
    "event":{
        "note":"To get the full event object, use the parameter \"expand_event\"",
        "image":"http://i.schoolido.lu/events/初めましてのHappy_tune.jpg",
        "japanese_name":"初めましてのHappy tune",
        "english_name":"My First Happy Tune"
    },
    "is_special":false,
    "hp":3,
    "minimum_statistics_smile":2850,
    "minimum_statistics_pure":3450,
    "minimum_statistics_cool":2660,
    "non_idolized_maximum_statistics_smile":3680,
    "non_idolized_maximum_statistics_pure":4280,
    "non_idolized_maximum_statistics_cool":3490,
    "idolized_maximum_statistics_smile":3960,
    "idolized_maximum_statistics_pure":4560,
    "idolized_maximum_statistics_cool":3770,
    "skill":"Score Up",
    "japanese_skill":"不思議なシンパシー",
    "skill_details":null,
    "japanese_skill_details":"PERFECTを33回達成するごとに36%の確率でスコアが625増える",
    "center_skill":"Pure Heart",
    "center_skill_details":"Pure increases (+6%)",
    "japanese_center_skill":"Pure Heart",
    "japanese_center_skill_details":"ピュア increases (+6%)",
    "card_image":"http://i.schoolido.lu/cards/136Hanayo.png",
    "card_idolized_image":"http://i.schoolido.lu/cards/136idolizedHanayo.png",
    "round_card_image":"http://i.schoolido.lu/cards/136RoundHanayo.png",
    "round_card_idolized_image":"http://i.schoolido.lu/cards/136RoundIdolizedHanayo.png",
    "video_story":"http://www.youtube.com/watch?v=lfjXR2rfn-Q",
    "japanese_video_story":null,
    "website_url":"http://schoolido.lu/cards/136/SR-Koizumi-Hanayo-Animal-event-Pure/",
    "non_idolized_max_level":60,
    "idolized_max_level":80,
    "owned_cards":null,
    "transparent_image":"http://i.schoolido.lu/cards/transparent/136Transparent.png",
    "transparent_idolized_image":"http://i.schoolido.lu/cards/transparent/136idolizedTransparent.png",
    "clean_ur":null,
    "clean_ur_idolized":null
}
```

### Get the list of cards

```json
GET http://schoolido.lu/api/cards/

{
    "count": 533,
    "next": "http://schoolido.lu/api/cards/?page=2",
    "previous": null,
    "results": [
        {" See cards JSON content above "}
    ]
}

```

#### Navigate, Search, Filter & Order

* __Navigate__ through pages using the `page` parameter and the `page_size` parameter:
  * `GET http://schoolido.lu/api/cards/?page=6`

* __Search__ using `search`:
  * `GET http://schoolido.lu/api/cards/?search=Eli`
  * _Will search through `name`, `japanese_name`, `skill`, `japanese_skill`, `skill_details`, `japanese_skill_details`, `center_skill`, `japanese_center_skill`, `japanese_center_skill_details`, `japanese_collection`, `promo_item`, `event__english_name`, `event__japanese_name`_

* __Filter__ results using the exact values of `name`, `rarity`, `attribute`, `japanese_collection`, `hp`, `skill`, `center_skill`:
  * `GET http://schoolido.lu/api/cards/?rarity=UR&attribute=Smile`

* __Filter__ results using `True` or `False` for `is_promo`, `is_special` or `is_event`:
  * `GET http://schoolido.lu/api/cards/?is_event=True`

* __Sort__ results by any field using `ordering`:
  * `GET http://schoolido.lu/api/cards/?ordering=name`


#### Enum values

* __rarity__: N, R, SR, UR
* __attribute__: Smile, Pure, Cool, All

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
        {" See events JSON content above, inside the card "}
    ]
}
```

#### Navigate, Search

* __Navigate__ through pages using the `page` parameter and the `page_size` parameter:
  * `GET http://schoolido.lu/api/events/?page=2`

* __Search__ through English or Japanese names using the `search` parameter:
  * `GET http://schoolido.lu/api/events/?search=medley`

* __Filter__ events by idol of the cards you can get using `cards__idol__name`:
  * `GET http://schoolido.lu/api/events/?cards__idol__name=Koizumi Hanayo`

* __Sort__ results by any field using `ordering`:
  * `GET http://schoolido.lu/api/events/?ordering=english_name`

#### Get the latest events

- EN: `GET http://schoolido.lu/api/events/?ordering=-english_beginning&page_size=1`
- JP: `GET http://schoolido.lu/api/events/?ordering=-beginning&page_size=1`

#### Get an event by Japanese name

`GET http://schoolido.lu/api/events/のぞみんのスピリチュアルライフ。/`

### Get the list of idols

```json
GET http://schoolido.lu/api/idols/

{
    "count": 78,
    "next": "http://schoolido.lu/api/idols/?page=2",
    "previous": null,
    "results": [
        {" See idols JSON content above, inside the card "}
    ]
}
```

#### Navigate, Search

* __Navigate__ through pages using the `page` parameter and the `page_size` parameter:
  * `GET http://schoolido.lu/api/idols/?page=2`

* __Search__ using `search`:
  * `GET http://schoolido.lu/api/idols/?search=Eli`
  * _Will search through `name`, `japanese_name`, `birthday`, `measurements`, `favorite_food`, `least_favorite_food`, `hobbies`, `cv`, `cv_nickname`, `cv_twitter`, `cv_instagram`, `summary`_

* __Filter__ results using the exact values of `name`, `age`, `astrological_sign`, `blood`, `attribute`, `year`:
  * `GET http://schoolido.lu/api/idols/?year=First&astrological_sign=Gemini`

* __Filter__ main characters (from μ's) or not using `True` or `False` for the parameter `main`:
  * `GET http://schoolido.lu/api/idols/?main=True`

* __Sort__ results by any field using `ordering`:
  * `GET http://schoolido.lu/api/idols/?ordering=birthday`

#### Enum values

* __year__: First, Second, Third
* __attribute__: Smile, Pure, Cool, All

#### Get an idol by romaji name

`GET http://schoolido.lu/api/idols/Ayase%20Eli/`

### Get the list of songs

```json
GET http://schoolido.lu/api/songs/

{  
   "count":90,
   "next":"http://schoolido.lu/api/songs/?ordering=easy_difficulty&page=2",
   "previous":null,
   "results":[  
      {  
         "name":"僕らのLIVE 君とのLIFE",
         "romaji_name":"Bokura no LIVE Kimi to no LIFE",
         "translated_name":"Our Live, Life with You",
         "attribute":"Smile",
         "BPM":210,
         "time":125,
         "event":null,
         "rank":0,
         "daily_rotation":null,
         "daily_rotation_position":null,
         "image":"http://i.schoolido.lu/songs/僕らのLIVE_君とのLIFE.jpg",
         "easy_difficulty":1,
         "easy_notes":95,
         "normal_difficulty":4,
         "normal_notes":120,
         "hard_difficulty":6,
         "hard_notes":181,
         "expert_difficulty":9,
         "expert_random_difficulty":9,
         "expert_notes":348,
         "available":true,
         "itunes_id":395194013
      },
      ...
   ]
}
```

#### Navigate, Search

* __Navigate__ through pages using the `page` parameter and the `page_size` parameter:
  * `GET http://schoolido.lu/api/songs/?page=2`

* __Search__ through name, romaji name or translated name using the `search` parameter:
  * `GET http://schoolido.lu/api/songs/?search=life`

* __Filter__ results using the exact values of `attribute`, `event` (use Japanese name), `rank`, `daily_rotation`, `daily_rotation_position`:
  * `GET http://schoolido.lu/api/songs/?attribute=Smile&event=なりたい私に`
  * `GET http://schoolido.lu/api/songs/?daily_rotation=A&daily_rotation_position=2`

* __Filter__ results using `True` or `False` for `is_event`, `available`, `is_daily_rotation`:
  * `GET http://schoolido.lu/api/songs/?is_event=True`

* __Sort__ results by any field using `ordering`:
  * `GET http://schoolido.lu/api/songs/?ordering=time`

#### Get a song by name

`GET http://schoolido.lu/api/songs/乙女式れんあい塾/`
