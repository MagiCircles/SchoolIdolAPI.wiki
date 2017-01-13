![School Idol API - Users endpoint](http://i.imgur.com/AlkyQRu.png)

### See also: _[Full API Documentation](http://schoolido.lu/api/)_

Objects
-------

| Name | Type | Example / Note |
|------|------|----------------|
| :white_check_mark: `username` | String | "db0" |
| :white_check_mark: `date_joined` | Date `yyyy-MM-dd'T'HH:mm:ss.SSZ` | "2015-02-05T05:16:54.953324Z" |
| :white_check_mark: `website_url` | URL | "http://schoolido.lu/user/db0/" |
| `accounts` | null / [Account object](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Accounts#objects) |  To get the full accounts objects, use the parameter `expand_accounts` (much slower) |
| `preferences` | null / [Preferences objects](#preferences-object) | To get the full preferences object, use the parameter `expand_preferences` (much slower) |
| `links` | null / Array of [Link object](#link-object) | To get the full links objects, use the parameter `expand_links` (much slower) |
| `is_following` | null / Boolean | To know if the authenticated user follows this user or not, use the parameter `expand_is_following` (much slower) |

###### Preferences object

| Name | Type | Example |
|------|------|---------|
| `color` | [Attribute choices](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Cards#choices) | "Smile" |
| `description` | String | `"I own a website called [School Idol 友達](http://schoolido.lu/) and I love onigiris.` | Might be formatted with Markdown |
| `html_description` | String | `"<p>I own a website called <a href="http://schoolido.lu/">School Idol 友達</a> and I love onigiris.</p>"` | HTML |
| `best_girl` | String | "Kousaka Honoka" | `name` field of [Idol objects] |
| `location` | String | "San Francisco, CA" | User submitted value, so might not be a valid address. |
| `latitude` | Float | 37.7792768 | Geolocation coordinates |
| `longitude` | Float | -122.4192704 | Geolocation coordinates |
| :white_check_mark: `private` | Boolean | false | When a user decides to becomes private, it's not possible to get activities, owned cards or event participations of this user. |
| `status` | [Status choices](#choices) | "LOVER" | A special status users get when they donate to the project. A heart should be displayed near their usernames and/or avatars when they have this status. |
| `avatar` | URL | "http://www.gravatar.com/avatar/8e731f8661ed8a4549e5445ccffe388a?s=200&d=http%3A%2F%2Fschoolido.lu%2Favatar%2Ftwitter%2Fdbschoolidol" | From gravatar |
| `birthdate` | Date `yyyy-MM-dd` | "1991-05-30" | |
| :white_check_mark: `default_tab` | [Tab choices](#choices) | "all" | The kind of activities that should be displayed to the user by default. |

###### Link object

| Name | Type | Example |
|------|------|---------|
| :white_check_mark: `type` | [Link type choices](#choices) | "twitter" | |
| :white_check_mark: `value` | String | "dbschoolidol" | |
| `relevance` | [Link relevance choices](#choices) | 1 | |
| `icon` | URL | "http://i.schoolido.lu/static/twitter.png" | |
| :white_check_mark: `url` | URL | "http://twitter.com/dbschoolidol" | |

##### Choices

- __status__ (in preferences): `THANKS`, `SUPPORTER`, `LOVER`, `AMBASSADOR`, `PRODUCER`, `DEVOTEE`
- __default_tab__: `following`, `all`
- __links relevance__: null (unspecified), 0 (Never), 1 (Sometimes), 2 (Often), 3 (Every single day)

Methods
-------

### Get the list of users

```json
GET http://schoolido.lu/api/users/
```

###### Response

[Paginated](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/LoveLive!-School-Idol-API#paginated) array of [User object](#objects)

###### Optional parameters for filtering

| Name | Value | Note |
|------|-------|------|
| `search` | Free search term, break terms with spaces. | Will search through `usernames`, preferences `description`, preferences `location`, `links` and accounts `nickname` |
| `email` | Exact value | |
| `preferences__status` | Exact value | |
| `preferences__best_girl` | Exact value | |
| `preferences__color` | Exact value | |
| `preferences__location` | Exact value | |
| `preferences__private` | `True` or `False` | |
| `liked_activity` | Int | ID of an activity |
| `followed_by` | Username | |
| `following` | Username | |

- Ordering by any field is possible.
- Ordering by `random` is possible.
- [Learn more about ordering](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/LoveLive!-School-Idol-API#technical-notes)

###### Optional parameters to get more data

| Name | Note |
|------|------|
| `expand_accounts` | Will return the full [Account objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Accounts#objects) in the `accounts` field. Much slower. |
| `expand_preferences` | Will return the full [Preferences object](#preferences-object) in the `preferences` field. Much slower. |
| `expand_links` | Will return the full array of [Link objects](#link-object) in the `links` field. Much slower. |
| `expand_is_following` | Use this to know whether or not the authenticated user follows the user. |

### Get a user by username

```json
GET http://schoolido.lu/api/users/{username}/
```

###### Response

[User object](#objects)

###### Parameters

See [Get the list of users](#get-the-list-of-users).

Authenticated methods
-------

### See also: _[Authentication](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Authentication/)_

### Get the authenticated user

```json
GET http://schoolido.lu/api/users/me/
```

###### Response

[User object](#objects)

###### Parameters

See [Get the list of users](#get-the-list-of-users).

### Follow a user

```json
POST http://schoolido.lu/api/users/{username}/follow/
```

###### Response

```json
{"follow": "followed"}
```

###### Parameters

No parameter.

### Unfollow a user

```json
DELETE http://schoolido.lu/api/users/{username}/follow/
```

###### Response

```json
{"follow": "unfollowed"}
```

###### Parameters

No parameter.