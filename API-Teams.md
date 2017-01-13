![School Idol API - Idols endpoint](http://i.imgur.com/HcgQ1Wh.png)

### See also: _[Full API Documentation](http://schoolido.lu/api/)_

A team is composed of 9 unique [owned cards](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards#objects) with a fixed position.

Objects
-------

| Name | Type | Example | Note |
|------|------|---------|------|
| `id` | Int | 1 | |
| `name` | String | "Hanayo <3" | |
| `owner_account` | Int | 1 | id of the account |
| `members` | Array of [Owned card](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards#objects) or null | | Will always contain exactly 9 items |

Methods
-------

### Get the list of teams

```json
GET http://schoolido.lu/api/teams/
```

###### Response

[Paginated](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/LoveLive!-School-Idol-API#paginated) array of [Team object](#objects)

###### Optional parameters for filtering

| Name | Value | Note |
|------|-------|------|
| `search` | Free search term, break terms with spaces. | Will search through `name` |
| `owner_account` | Exact value (id) | |

- Allowed ordering fields are: `name`, `id`, `owner_account`
- Ordering by `random` is NOT possible.
- [Learn more about ordering](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/LoveLive!-School-Idol-API#technical-notes)

#### Get a team by id

```json
GET http://schoolido.lu/api/teams/{id}/
```

###### Response

[Team object](#objects)

Authenticated methods
-------

### See also: _[Authentication](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Authentication/)_

### Add a team

```json
POST http://schoolido.lu/api/teams/
```

###### Response

[Team object](#objects)

###### POST parameters

| Name | Value | Note | Default value |
|------|-------|------|---------------|
| `name` | Exact value | name of the team | *Required* |
| `owner_account` | Exact value | id of the account | *Required* |
| `memberN` where N is a number between 1 and 9 | id of the [Owned card](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards#objects) | N corresponds to the position in the team | null |

### Edit a team

```json
PATCH http://schoolido.lu/api/teams/{team id}/
```

###### Response

[Team object](#objects)

###### POST parameters

| Name | Value | Note |
|------|-------|------|
| `name` | Exact value | name of the team |
| `memberN` where N is a number between 1 and 9 | id of the [Owned card](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards#objects) | N corresponds to the position in the team |

### Delete a team

```json
DELETE http://schoolido.lu/api/teams/{team id}/
```

###### Response

`204 NO CONTENT` with an empty body.

###### Parameters

No parameter.