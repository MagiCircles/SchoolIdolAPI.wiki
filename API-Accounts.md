![School Idol API - Accounts endpoint](http://i.imgur.com/sb8qFLU.png)

### See also: _[Full API Documentation](http://schoolido.lu/api/)_

Objects
-------

| Name | Type | Example / Note |
|------|------|----------------|
| :white_check_mark: `id` | Int | 1 |
| :white_check_mark: `owner` | String | "db0" |
| `nickname` | String | "デビ" |
| `friend_id` | Int | 737445774 |
| :white_check_mark: `language` | [Languages choices](#choices) | "JP" |
| `center` | [Mini center object](#mini-center-object) | |
| `starter` | [Mini starter object](#mini-starter-object) | |
| `rank` | Int | 251 |
| `ranking` | String | 1 | Only for verified accounts. The position in the rankings depends on the language. |
| :white_check_mark: `os` | [OS choices](#choices) | "Android" |
| `device` | String | "Nexus 5" |
| `play_with` | [Play with choices](#choices) | "Other" |
| `accept_friend_requests` | Boolean | false |
| `verified` | [Verified choices](#choices) | 2 |
| :white_check_mark: `website_url` | URL | "http://schoolido.lu/user/db0/#1" |
| `creation` | Date `yyyy-MM-dd` | "2014-05-30" |
| `default_tab` | [Account tab choices](#choices) | "album" |
| `items` | [Items object](#items-object) | | |
| `fake` | Boolean | false | Accounts marked as fake have been reviews by a moderator who confirmed it was not real or invalid. |

###### Mini center object

| Name | Type | Example | Note |
|------|------|---------|------|
| `id` | Int | 199 | Owned card object id |
| `card` | String | 453 | Card of owned card id |
| `card_text` | String | "#453 Minami Kotori SR" |
| `attribute` | [Attribute choices](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Cards#choices) | "Smile" |
| `round_image` | URL | "http://i.schoolido.lu/cards/453RoundKotori.png" |

###### Mini starter object

| Name | Type | Example | Note |
|------|------|---------|------|
| `id` | Int | 35 |
| `card_text` | String | "#35 Koizumi Hanayo R" |
| `attribute` | [Attribute choices](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Cards#choices) | "Smile" |
| `round_image` | URL | "http://i.schoolido.lu/cards/35RoundHanayo.png"

###### Items object

| Name | Type | Example | Note |
|------|------|---------|------|
| `tickets` | Int | 12 | Scouting tickets |
| `g` | Int | 350 | G coins |
| `vouchers` | Int | 4 | Blue tickets |
| `loveca` | Int | 49 |
| `friend_points` | Int | 1200
| `bought_loveca` | Int | 200 | |
| `money_spent` | Int | 114 | Approximation of money spent in $ depending on the total number of bought loveca |

##### Choices

- __language__: `JP`, `EN`, `KR`, `CN`, `TW`
- __os__: `Android`, `iOs`
- __play with__: `Thumbs`, `Fingers`, `Index`, `Hand`, `Other`
- __verified__: 0 (not verified), 1 (silver verified), 2 (gold verified), 3 (bronze verified)
- __account tabs__: `deck`, `album`, `teams`, `events`, `wishlist`, `presentbox`

Methods
-------

### Get the list of accounts

```json
GET http://schoolido.lu/api/accounts/
```

###### Response

[Paginated](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/LoveLive!-School-Idol-API#paginated) array of [Account object](#objects)

###### Optional parameters for filtering

| Name | Value | Note |
|------|-------|------|
| `search` | Free search term, break terms with spaces. | Will search through owner `username`, `nickname` and `device` |
| `owner__username` | Exact value | |
| `nickname` | Exact value | |
| `language` | Exact value | |
| `center__card_id` | ID of the card of the center (not owned card ID) | |
| `friend_id` | Exact value | |
| `os` | Exact value | |
| `device` | Exact value | |
| `play_with` | Exact value | |
| `verified` | Exact value ([Verified choices](#verified)) | |
| `minimum_rank` | Int | |
| `maximum_rank` | Int | |
| `rank` | Exact value | |
| `owner_preferences__best_girl` | Exact value | |
| `owner__preferences__color` | Exact value | |
| `owner__preferences__status` | Exact value | |
| `center_card_attribute` | Exact value | |
| `center__card__rarity` | Exact value | |
| `accept_friend_requests` | `True` or `False` | |
| `has_friend_id` | `True` or `False` | |
| `owner__preferences__private` | `True` or `False` | |
| `is_verified` | `True` or `False` | Silver or gold |

###### Optional parameters to get more data

| Name | Note |
|------|------|
| `expand_owner` | Will return the full [User object](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Users#objects) in the `owner` field. Much slower. |

### Get an account by id

```json
GET http://schoolido.lu/api/accounts/{id}/
```

###### Response

[Account object](#objects)

###### Parameters

See [Get the list of accounts](#get-the-list-of-accounts).

Authenticated methods
-------

### See also: _[Authentication](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Authentication/)_

### Edit an account

```json
PATCH http://schoolido.lu/api/accounts/{account id}/
```

###### Response

[Account object](#objects)

###### POST parameters

| Name | Value | Note |
|------|-------|------|
| `nickname` | Exact value (string) | |
| `friend_id` | Exact value (int) | |
| `accept_friend_requests` | Exact value (`True` or `False`) | |
| `device` | Exact value (string) | |
| `play_with` | Exact value ([Play with choices](#choices)) | |
| `language` | Exact value ([Language choices](#choices)) | |
| `os` | Exact value ([OS choices](#choices)) | |
| `center` | Exact value | id of the owned card |
| `rank` | Exact value (int) | |
| `starter` | Exact value | id of the card, starter cards only |
| `loveca` | Exact value (int) | |
| `friend_points` | Exact value (int) | |
| `g` | Exact value (int) | |
| `tickets` | Exact value (int) | |
| `vouchers` | Exact value (int) | |
| `bought_loveca` | Exact value (int) | |

### Like an activity

```json
POST http://schoolido.lu/api/activities/{id}/like/
```

###### Response

```json
{"like": "liked"}
```

If the activity has already been liked, it will not do anything but still return the same response.

###### Parameters

No parameter.

### Unlike an activity

```json
DELETE http://schoolido.lu/api/activities/{id}/like/
```

###### Response

```json
{"like": "unliked"}
```

If the activity has not been liked, it will not do anything but still return the same response.

###### Parameters

No parameter.