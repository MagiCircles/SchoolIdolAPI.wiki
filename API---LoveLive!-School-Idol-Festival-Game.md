_[Full API Documentation](http://schoolido.lu/api/)_

### Get a card by id

```json
GET http://schoolido.lu/api/cards/{id}/

{
   "id":136,
   "name":"Koizumi Hanayo",
   "japanese_name":"小泉花陽",
   "idol":{
      "name":"Koizumi Hanayo",
      "japanese_name":"小泉花陽",
      "main":true,
      "age":15,
      "birthday":"01-17",
      "astrological_sign":"Capricorn",
      "blood":"B",
      "height":156,
      "measurements":"B82 / W60 / H83",
      "favorite_food":"White rice",
      "least_favorite_food":"None",
      "hobbies":null,
      "attribute":"Pure",
      "year":"First",
      "sub_unit":"Printemps",
      "cv":{
         "url":"http://myanimelist.net/people/17209/Yurika_Kubo",
         "twitter":"shi_ka_co",
         "nickname":"Shikaco",
         "name":"Kubo Yurika",
         "instagram":"shi_ka_co"
      },
      "summary":"A 15-year-old, first-year high school student. Shes a quiet girl who doesnt stand out much in class and loves white rice. She lacks self-esteem and is quick to give up on almost anything she does. Admiring µs, she joins the group along with Rin, her closest friend and the person shes always together with, and Maki.",
      "website_url":"http://schoolido.lu/cards/?name=Koizumi%20Hanayo",
      "wiki_url":"http://decaf.kouhi.me/lovelive/index.php?title=Koizumi%20Hanayo",
      "wikia_url": "http://love-live.wikia.com/wiki/Koizumi_Hanayo",
      "official_url":"http://www.lovelive-anime.jp/member/member08.html",
      "chibi":"http://schoolido.lu/static/idols/chibi/Koizumi_Hanayo.png",
      "chibi_small":"http://schoolido.lu/static/idols/chibi/small_Koizumi_Hanayo.png"
   },
   "japanese_collection":"動物編",
   "rarity":"SR",
   "attribute":"Pure",
   "japanese_attribute":"ピュア",
   "is_promo":false,
   "promo_item":null,
   "release_date":"2013-08-20",
   "japan_only":false,
   "event":{
      "japanese_name":"初めましてのHappy tune",
      "romaji_name":"Happy tune",
      "english_name":"My First Happy Tune",
      "image":"http://i.schoolido.lu/events/初めましてのHappy_tune.jpg",
      "beginning":"2013-08-20T16:00:00+09:00",
      "end":"2013-08-31T15:00:00+09:00",
      "english_beginning":"2014-08-20T11:00:00Z",
      "english_end":"2014-09-01T10:00:00Z",
      "japan_current":false,
      "world_current":false,
      "cards":[
         135,
         136
      ],
      "japanese_t1_points":41281,
      "japanese_t1_rank":1200,
      "japanese_t2_points":27461,
      "japanese_t2_rank":6000,
      "english_t1_points":36150,
      "english_t1_rank":200,
      "english_t2_points":26524,
      "english_t2_rank":1000,
      "note":"First event with EX/4X event song"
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
   "skill_details":"For every 33 perfects, there is a 36% chance of increasing players score by 625 points. (Level 1)",
   "japanese_skill_details":"PERFECTを33回達成するごとに36%の確率でスコアが625増える",
   "center_skill":"Pure Heart",
   "japanese_center_skill":"ピュアハート",
   "japanese_center_skill_details":"ピュアPがUPする(+6%)",
   "card_image":"http://i.schoolido.lu/cards/136Hanayo.png",
   "card_idolized_image":"http://i.schoolido.lu/cards/136idolizedHanayo.png",
   "round_card_image":"http://i.schoolido.lu/cards/136round.jpg",
   "video_story":"http://www.youtube.com/watch?v=lfjXR2rfn-Q",
   "japanese_video_story":null,
   "website_url":"http://schoolido.lu/cards/136/",
   "non_idolized_max_level":60,
   "idolized_max_level":80,
   "owned_cards":null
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

* To get __default images__ instead of empty fields, use `imagedefault` with `True` or `False`:
```json
GET http://schoolido.lu/api/cards/?ordering=name

...
	    "card_image": "http://schoolido.lu/static/default-Cool.png",
	    "card_idolized_image": "http://schoolido.lu/static/default-Cool.png",
	    "round_card_image": "http://schoolido.lu/static/circle-Cool.png",
...
```

* To fill information about the __cards owned by a user__, use `account` (otherwise the field is null):
```json
GET http://schoolido.lu/api/cards/?account=1

...
            owned_cards: [
                {
                    "id":294,
                    "idolized":true,
                    "stored":"Album",
                    "expiration":null,
                    "max_level":false,
                    "max_bond":true,
                    "skill":1
                }
            ]
...
```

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
