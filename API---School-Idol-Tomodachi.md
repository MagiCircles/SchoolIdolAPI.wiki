_[Full API Documentation](http://schoolido.lu/api/)_

### Get a __user__ by username

```json
GET http://schoolido.lu/api/users/{username}/

{  
    "username":"db0",
    "date_joined":"2015-02-05T05:16:54Z",
    "accounts":null,
    "preferences":null,
    "links":null,
    "website_url":"http://schoolido.lu/user/db0/"
    "is_following": null,
}
```

`expand_*` parameters described below will also work here.

### Get the list of __users__
```json
GET http://schoolido.lu/api/users/

{
    "count": 20922,
    "next": "http://schoolido.lu/api/users/?page=2",
    "previous": null,
    "results": [
        {" See user JSON content above "}
    ]
}
```

#### Navigate, Search, Filter & Order

* __Navigate__ through pages using the `page` parameter and the `page_size` parameter:
  * `GET http://schoolido.lu/api/users/?page=6`

* __Search__ using `search`:
  * `GET http://schoolido.lu/api/users/?search=hell`
  * _Will search through usernames, descriptions, locations, links and accounts nicknames._

* __Filter__ results using the exact values of `email`, `preferences__status`, `preferences__color`, `preferences__best_girl` and `preferences__location`:
  * `GET http://schoolido.lu/api/users/?preferences__color=Pure&preferences__best_girl=Koizumi%20Hanayo`

* __Filter__ results using `True` or `False` for `preferences__private`:
  * `GET http://schoolido.lu/api/users/?preferences__private=True`

* __Filter__ results using a username for `followed_by` or `following`:
  * `GET http://schoolido.lu/api/users/?following=db0`

* __Sort__ results by `username` or `date_joined` using `ordering`:
  * `GET http://schoolido.lu/api/users/?ordering=-date_joined`

* To get the accounts (slower), use the parameter `expand_accounts`:
  * `GET http://schoolido.lu/api/users/?expand_accounts` ([see account object in account endpoint](#get-an-account-by-id))

* To get the preferences (slower), use the parameter `expand_preferences`:
  * `GET http://schoolido.lu/api/users/?expand_preferences`

```json
    ...
    "preferences":{  
        "color":"Pure",
        "description":"Hi there! Check out [my personal website](http://db0.company/)~",
        "best_girl":"Koizumi Hanayo",
        "location":"San Francisco, CA",
        "latitude":37.7792768,
        "longitude":-122.4192704,
        "private":false,
        "status":null,
        "avatar":"http://www.gravatar.com/avatar/8e731f8661ed8a4549e5445ccffe388a?s=200&d=http%3A%2F%2Fschoolido.lu%2Favatar%2Ftwitter%2Fdbschoolidol"
    },
   ...
```

* To get the links (slower), use the parameter `expand_links`:
  * `GET http://schoolido.lu/api/users/?expand_links`

```json
    ...
    "links":[
        {  
            "type":"twitter",
            "value":"dbschoolidol",
            "relevance":null,
            "url":"http://twitter.com/dbschoolidol"
        },
        ...
    ],
    ...
```

* To know whether or not the authenticated user follows the user, use the parameter `expand_is_following`:
  * `GET http://schoolido.lu/api/users/?expand_is_following`

```json
    ...
    "is_following":true,
    ...
```


#### Enum values

* **preferences__status**: THANKS, SUPPORTER, LOVER, AMBASSADOR, PRODUCER, DEVOTEE
* **preferences__color**: Smile, Pure, Cool, All
* __links relevance__: null (unspecified), 0 (Never), 1 (Sometimes), 2 (Often), 3 (Every single day)
* [Enums in account](#enum-values-1)

### Get an __account__ by id

```json
GET http://schoolido.lu/api/accounts/{id}/

{  
    "id":1,
    "owner":"db0",
    "nickname":"デビ",
    "friend_id":737445774,
    "language":"JP",
    "center":{  
        "card_text":"#449 Koizumi Hanayo SR",
        "attribute":"Smile",
        "id":206,
        "card":449,
        "round_image":"http://i.schoolido.lu/cards/449RoundIdolizedHanayo.png"
    },
    "starter":{  
        "card_text":"#35 Koizumi Hanayo R",
        "attribute":"Smile",
        "id":35,
        "round_image":"http://i.schoolido.lu/cards/35RoundHanayo.png"
    },
    "rank":165,
    "os":"Android",
    "device":"Nexus 6P",
    "play_with":"Thumbs",
    "accept_friend_requests":false,
    "verified":2,
    "website_url":"http://schoolido.lu/user/db0/#1"
}
```

`expand_*` parameters described below will also work here.

### Get the list of __accounts__

```json
GET http://schoolido.lu/api/accounts/

{
    "count": 25197,
    "next": "http://schoolido.lu/api/accounts/?page=2",
    "previous": null,
    "results": [
        {" See account JSON content above "}
    ]
}
```

#### Navigate, Search, Filter & Order

* __Navigate__ through pages using the `page` parameter and the `page_size` parameter:
  * `GET http://schoolido.lu/api/accounts/?page=6`

* __Search__ using `search`:
  * `GET http://schoolido.lu/api/accounts/?search=db0`
  * _Will search through owners' usernames, accounts nicknames and devices._

* __Filter__ results using the exact values of `owner__username`, `nickname`, `language`, `center`,  `friend_id`, `language`, `os`, `center`, `device`, `play_with`, `accept_friend_requests`, `verified`, `minimum_rank`, `maximum_rank` or `rank`:
  * `GET http://schoolido.lu/api/accounts/?os=iOs&minimum_rank=150&language=EN`

* __Filter__ results with `True` or `False` for `is_verified` (silver or gold) or `accept_friend_requests`:
  * `GET http://schoolido.lu/api/accounts/?is_verified=True&accept_friend_requests=True`
 
* __Sort__ results by any field using `ordering`:
  * `GET http://schoolido.lu/api/accounts/?ordering=-rank`

* To get the owners (slower), use the parameter `expand_owner`:
  * `GET http://schoolido.lu/api/accounts/?expand_owner` ([see user object in user endpoint](#get-a-user-by-username))

#### Enum values

* __language__: JP, EN, KR, CN, TW
* __os__: Android, iOs
* __play_with__: Thumbs, Fingers, Index, Hand, Other
* __verified__: 0 (not verified), 1 (silver verified), 2 (gold verified), 3 (bronze verified)

### Get a __card in account__

```json
GET http://schoolido.lu/api/ownedcards/{id}/

{
  "id": 4,
  "owner_account": 2,
  "card": 1,
  "stored": "Album",
  "idolized": true,
  "max_level": true,
  "max_bond": true,
  "expiration": null,
  "skill": 1
}
```

`expand_*` parameters described below will also work here.

### Get the list of __cards in account__

```json
GET http://schoolido.lu/api/ownedcards/

{
    "count": 25197,
    "next": "http://schoolido.lu/api/ownedcards/?page=2",
    "previous": null,
    "results": [
        {" See ownedcards JSON content above "}
    ]
}
```

#### Navigate, Search, Filter & Order

* __Navigate__ through pages using the `page` parameter and the `page_size` parameter:
  * `GET http://schoolido.lu/api/ownedcards/?page=6`

* __Filter__ results using the exact values of `owner_account` (id), `card` (id), , `stored`, `skill`, `card__name`, `card__japanese_collection`, `card__rarity`, `card__attribute`, `card__hp`, `card__skill`, `card__center_skill`, `minimum_skill`, `maximum_skill`:
  * `GET http://schoolido.lu/api/ownedcards/?owner_account=1&card__rarity=UR&stored=Deck`

* __Filter__ results with `True` or `False` for `idolized`, `max_level`, `max_bond`, `card__is_event`, `card__japan_only`, `card__is_promo`, `card__is_special`,:
  * `GET http://schoolido.lu/api/ownedcards/?idolized=True&card__is_event=True`
 
* __Sort__ results using `ordering` with the same field name than the ones to filter:
  * `GET http://schoolido.lu/api/ownedcards/?ordering=card`

* If you need the full content of the card or the full content of the owner_account, you can ask for it with `expand_card` or `expand_owner`:
  * `GET http://schoolido.lu/api/ownedcards/?expand_owner&expand_card`

#### Enum values

* **stored**: Deck, Album, Box, Favorite

### Get the list of __event participations__
### Get an __event participation__
### Get __activities__

Coming soon.

### Get Mobile Apps information

```json
GET http://schoolido.lu/api/app/android/

{
    "author": {
        "username": "Arukantara",
        "contact": "arukantara@schoolido.lu",
        "website_url": "http://schoolido.lu/user/Arukantara/"
    },
    "sources": "https://github.com/SchoolIdolTomodachi/Sukutomo-Android",
    "version": "1.0",
    "download_link": "http://i.schoolido.lu/android/sukutomo1_0.apk",
    "website_url": "http://schoolido.lu/android/",
    "icon": "http://i.schoolido.lu/android/icon.png"
}
```