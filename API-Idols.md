![School Idol API - Idols endpoint](http://i.imgur.com/8yTO8Oj.png)

### See also: _[Full API Documentation](http://schoolido.lu/api/)_

Objects
-------

| Name | Type | Example | Note |
|------|------|---------|------|
| :white_check_mark: `name` | String | "Ayase Eli" | |
| `japanese_name` | String | "絢瀬 絵里" | |
| `main` | Boolean | true | |
| `age` | Int | 17 | |
| `school` | String | "Otonokizaka Academy" | |
| `birthday` | Date `MM-dd` | "10-21" | |
| `astrological_sign` | String | "Libra" | |
| `blood` | String | "B" | |
| `height` | Int | 162 | |
| `measurements` | String | "B88 / W60 / H84" | |
| `favorite_food` | Localized string | "Chocolate" | |
| `least_favorite_food` | Localized string | "Dried plums, seaweed" | |
| `hobbies` | Localized string | "Making Quilts and Accessories" | |
| `attribute` | [Attribute choices](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Cards#choices) | "Cool" | |
| `year` | Localized string | "Third" | |
| `main_unit` | String | "μ's" | |
| `sub_unit` | String | "Bibi" | |
| `cv` | [CV object](#cv-object) | | |
| `summary` | Localized string | "A 17-year-old, third-year high school student and the student council president. She is one-quarter Russian. With a sharp mind and superb athletic abilities, she does everything thrown at her flawlessly. Popular throughout the school and having a strong sense of responsibility, she performs her duties as the student council president well." | |
| :white_check_mark: `website_url` | URL | "http://schoolido.lu/idol/Ayase%20Eli/" | |
| `wiki_url` | URL | "http://decaf.kouhi.me/lovelive/index.php?title=Ayase%20Eli" | |
| `wikia_url` | URL | "http://love-live.wikia.com/wiki/Ayase_Eli" | |
| `official_url` | URL | "http://www.lovelive-anime.jp/otonokizaka/member/member02.html" | |
| `chibi` | URL | "http://i.schoolido.lu/chibi/Eli_Cheer.png" | Random. |
| `chibi_small` | URL | "http://i.schoolido.lu/chibi/small_Eli_Fruit.png" | Random. Might not be the same version than `chibi`. |

###### CV Object

| Name | Type | Example |
|------|------|---------|
| `name` | String | "Nanjou Yoshino" | |
| `nickname` | String | "Nanjolno" | |
| `url` | URL | "http://myanimelist.net/people/1592/Yoshino_Nanjo" | |
| `twitter` | String | "nanjolno" | |
| `instagram` | String | "nanjolno" | |


Methods
-------

### Get the list of idols

```json
GET http://schoolido.lu/api/idols/
```

###### Response

[Paginated](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/LoveLive!-School-Idol-API#paginated) array of [Idol object](#objects)

###### Optional parameters for filtering

| Name | Value | Note |
|------|-------|------|
| `search` | Free search term, break terms with spaces. | Will search through `name`, `japanese_name`, `birthday`, `measurements`, `favorite_food`, `least_favorite_food`, `hobbies`, `cv`, `cv_nickname`, `cv_twitter`, `cv_instagram`, `summary` |
| `japanese_name` | Exact value | |
| `age` | Exact value | |
| `school` | Exact value | |
| `astrological_sign` | Exact value | |
| `blood` | Exact value | |
| `attribute` | Exact value | |
| `year` | Exact value | |
| `main_unit` | Exact value | |
| `sub_unit` | Exact value | |
| `main` | `True` or `False` | |
| `card__is_special` | `True` or `False` | Whether or not all the cards of this idol are special |

- Ordering by any field is possible.
- Ordering by `random` is possible.
- [Learn more about ordering](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/LoveLive!-School-Idol-API#technical-notes)

#### Get an idol by name

```json
GET http://schoolido.lu/api/idols/{name}/
```

English name only. To get an idol by `japanese_name`, use the filter in [Get the list of idols](#get-the-list-of-idols).

###### Response

[Idol object](#objects)

###### Parameters

See [Get the list of idols](#get-the-list-of-idols).