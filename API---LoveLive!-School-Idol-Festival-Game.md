_[Full API Documentation](http://schoolido.lu/api/)_

### Get a card by id

```json
GET http://schoolido.lu/api/cards/{id}/

{  
    "id":136,
    "idol":{  
        "school":"Otonokizaka Academy",
        "name":"Koizumi Hanayo",
        "note":null,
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
        "note":null,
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
    "skill_details":"For every 33 perfects, there is a 36% chance of increasing players score by 625 points. (Level 1)",
    "japanese_skill_details":"PERFECTを33回達成するごとに36%の確率でスコアが625増える",
    "center_skill":"Pure Heart",
    "center_skill_details":"Pure increases (+6%)",
    "japanese_center_skill":"Pure Heart",
    "japanese_center_skill_details":"ピュアPがUPする(+6%)",
    "card_image":"http://i.schoolido.lu/cards/136Hanayo.png",
    "card_idolized_image":"http://i.schoolido.lu/cards/136idolizedHanayo.png",
    "round_card_image":"http://i.schoolido.lu/cards/136RoundHanayo.png",
    "round_card_idolized_image":"http://i.schoolido.lu/cards/136RoundIdolizedHanayo.png",
    "video_story":"http://www.youtube.com/watch?v=lfjXR2rfn-Q",
    "japanese_video_story":null,
    "website_url":"http://schoolido.lu/cards/136/SR-Koizumi-Hanayo-Animal-event-Pure/",
    "non_idolized_max_level":60,
    "idolized_max_level":80,
    "transparent_image":"http://i.schoolido.lu/cards/transparent/136Transparent.png",
    "transparent_idolized_image":"http://i.schoolido.lu/cards/transparent/136idolizedTransparent.png",
    "clean_ur":null,
    "clean_ur_idolized":null
}
```

`expand_*` parameters described below will also work here.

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

* If you need the full content of the idol or the full content of the event, you can ask for it with `expand_idol` or `expand_event`:
 * `GET http://schoolido.lu/api/cards/?expand_idol`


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
    "count":72,
    "next":"http://schoolido.lu/api/events/?page=2",
    "previous":null,
    "results":[
        {  
            "japanese_name":"なりたい私に",
            "romaji_name":"Naritai Watashi ni",
            "english_name":"The Best Version of Me",
            "image":"http://i.schoolido.lu/events/なりたい私に.jpg",
            "english_image":"http://i.schoolido.lu/events/EN/TheBestVersionOfMe_EventBanner_1.png",
            "beginning":"2013-06-12T16:00:00+09:00",
            "end":"2013-06-24T15:00:00+09:00",
            "english_beginning":"2014-07-04T11:00:00Z",
            "english_end":"2014-07-15T10:00:00Z",
            "japan_current":false,
            "world_current":false,
            "japanese_t1_points":47472,
            "japanese_t1_rank":1000,
            "japanese_t2_points":31330,
            "japanese_t2_rank":5000,
            "english_t1_points":35212,
            "english_t1_rank":200,
            "english_t2_points":25793,
            "english_t2_rank":1000,
            "note":null
        },
        ...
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
    "count":90,
    "next":"http://schoolido.lu/api/idols/?page=2",
    "previous":null,
    "results":[  
        {  
            "name":"Ayase Eli",
            "japanese_name":"絢瀬 絵里",
            "main":true,
            "age":17,
            "birthday":"10-21",
            "astrological_sign":"Libra",
            "blood":"B",
            "height":162,
            "measurements":"B88 / W60 / H84",
            "favorite_food":"Chocolate",
            "least_favorite_food":"Dried plums, seaweed",
            "hobbies":"Making Quilts and Accessories",
            "attribute":"Cool",
            "year":"Third",
            "sub_unit":"Bibi",
            "cv":{  
                "url":"http://myanimelist.net/people/1592/Yoshino_Nanjo",
                "twitter":"nanjolno",
                "nickname":"Nanjolno",
                "name":"Nanjou Yoshino",
                "instagram":"nanjolno"
            },
            "summary":"A 17-year-old, third-year high school student and the student council president. She is one-quarter Russian. With a sharp mind and superb athletic abilities, she does everything thrown at her flawlessly. Popular throughout the school and having a strong sense of responsibility, she performs her duties as the student council president well.",
            "website_url":"http://schoolido.lu/idol/Ayase%20Eli/",
            "wiki_url":"http://decaf.kouhi.me/lovelive/index.php?title=Ayase%20Eli",
            "wikia_url":"http://love-live.wikia.com/wiki/Ayase_Eli",
            "official_url":"http://www.lovelive-anime.jp/otonokizaka/member/member02.html",
            "chibi":"http://schoolido.lu/static/idols/chibi/Ayase_Eli.png",
            "chibi_small":"http://schoolido.lu/static/idols/chibi/small_Ayase_Eli.png"
        },
        ...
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

* Event is `null` when it's not an event song, and will contain a string if it is. To get the full event object, use `expand_event`:
 * `GET http://schoolido.lu/api/songs/?is_event=True&expand_event`

* If you want to use the `itunes_id` to allow your users to listen to a preview of the song, you can use [the iTunes API](https://affiliate.itunes.apple.com/resources/documentation/itunes-store-web-service-search-api/). Here's a simple example using jQuery:

```html
<audio controls="">
  <source src="" type="audio/mp4">
    Your browser does not support the audio element.
</audio>
<br>
<img src="">
<a href="" target="_blank">
  <img src="http://i.schoolido.lu/static/get_itunes.svg" alt="Get it on iTunes">
</a>
```

```javascript
var itunes_id = 395194013;
$.ajax({
    "url": 'https://itunes.apple.com/lookup',
    "dataType": "jsonp",
    "data": {
        "id": itunes_id,
       	"country": "JP",
    },
    "error": function (jqXHR, textStatus, message) {
        alert('Oops!');
    },
    "success": function (data, textStatus, jqXHR) {
        if (data['results'].length == 0) {
            alert('Oops!');
        } else {
            song = data['results'][0];
            $('img').first().prop('src', song['artworkUrl60']);
            $('a').prop('href', song['trackViewUrl'] + '&at=1001l8e6');
            $('audio source').prop('src', song['previewUrl'])
            $('audio')[0].load();
            $('audio')[0].play();
        }
    }
});
```

[Try it on JSFiddle](https://jsfiddle.net/vuw1z7o8/)

#### Get a song by name

`GET http://schoolido.lu/api/songs/乙女式れんあい塾/`

`expand_*` parameters described above will also work here.