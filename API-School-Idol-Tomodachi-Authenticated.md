_[Full API Documentation](http://schoolido.lu/api/)_

Get your access
===

If you wish to go further with the API and modify the data in the database, you will need to allow your user to authenticate.

To do that, you will need a registered application on our website. [[Contact us]] with the following info:

```
Username on School Idol Tomodachi: 
Twitter handle: 
Best way to contact you: 
Name of your app: 
App description: 
Why do you need authentication?: 
Redirect URIs: 
App technologies: 
Is the authentication client side or server side?: 
```

Example:
```
Username on School Idol Tomodachi: db0
Twitter handle: @dbschoolidol
Best way to contact you: Twitter DMs
Name of your app: MySuperApp
App description: A website that shows one different random card from LLSIF everyday
Why do you need authentication?: I want to add a button to add the cards to wish list on School Idol Tomodachi
Redirect URIs: http://mysuperapp.com/oauthredirect/
App technologies: RoR for backend + Angular JS for frontend
Client side / Server side?: Everything is going to be done server side in Ruby on Rails
```

_Notes:_ 
- _You can provide multiple URIs if needed._
- _Your app name may contain spaces and special ASCII characters (no emojis or other weird characters)_

We will take the time to talk to you and send you your access information. We will also help you get started and reply to any question you might have. We will also help you optimize your requests to the API to make sure you get what you want the most efficient way.

Authentication
===

We use [OAuth2](http://oauth.net/2/).

OAuth2 allows you to GET / POST / PATCH / DELETE data on the behalf of a user using tokens. The scenario to get tokens is not as simple as just a username and password, but it allows us to provide this service without allowing third parties to have access to users' passwords, which would be a big security issue.

- By default, the grant type is going to be an **authorization code**: [Follow the scenario](#authorization-code)

- If your application runs client-side (javascript, native software or mobile apps), the grant type is going to be a **token**: [Follow the scenario](#token)

#### Authorization code

- Link to `https://schoolido.lu/o/authorize/?response_type=code&client_id=YOUR_CLIENT_ID&redirect_uri=YOUR_REDIRECT_URI`

- The user will have to login or create an account (if not logged in), then authorize your application: ![screenshot of the authorization page](http://i.imgur.com/JbYdQbw.png)

- The user will then be redirected to your redirect URI with a GET parameter `code`. Example `http://mysuperapp.com/oauthredirect/?code=1234`

- Perform a `POST` request to `https://schoolido.lu/o/token/` with the following POST data:
```
grant_type=authorization_code
&code=CODE_YOU_JUST_GOT_IN_GET_PARAMETERS
&redirect_uri=YOUR_REDIRECT_URI
&client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
```

- The response will be a JSON object that contains the following data:
```json
{
  "access_token": "x1V38GSike9MA3vZSpzCrV63D0fAud",
  "token_type": "Bearer",
  "expires_in": 36000,
  "refresh_token": "yaCa9QgoQOlzN09pRRp2i8S8hTrBBi",
  "scope": "read write"
}
```

- To make authenticated requests to the API, add the following HTTP header: `Authorization: Bearer ACCESS_TOKEN`

#### Token

- Link to `https://schoolido.lu/o/authorize/?response_type=token&client_id=YOUR_CLIENT_ID&redirect_uri=YOUR_REDIRECT_URI`

- The user will have to login or create an account (if not logged in), then authorize your application: ![screenshot of the authorization page](http://i.imgur.com/JbYdQbw.png)

- The user will then be redirected to your redirect URI with a fragment (also known as "named anchor", corresponds to the part of the URL after a "#") that contains the following data:
```
access_token=Hg5rpgUumzoWAJhaFUkEtdl4YqgcoQ
&token_type=Bearer
&state=
&expires_in=36000
&scope=read+write
```

- To make authenticated requests to the API, add the following HTTP header: `Authorization: Bearer ACCESS_TOKEN`

### Token expiration & refresh token

After the number of seconds in `expires_in` passed, your access token will not be valid anymore. To get a new token without asking the user to accept again, you can use the refresh token.

to do i have no idea how  this works

### Sample apps

- [Python (simple Django website)](https://github.com/SchoolIdolTomodachi/SchoolIdolAPIOAuthExample/tree/master/Python)
- [PHP](https://github.com/SchoolIdolTomodachi/SchoolIdolAPIOAuthExample/tree/master/PHP)

Keep in mind that implementing an OAuth scenario yourself is generally not a good idea, so you should search for nice OAuth client libraries that will do the job for you.

Notes
===

- Only supports basic key/value data formatting or multi-part when uploading images.
- To send a boolean, use `True` or `False`.
- Dates are formatted like this: `YYYY-MM-DDThh:mm[:ss[.uuuuuu]][+HH:MM|-HH:MM|Z]` example: `2015-02-15T08:00`

Methods
===

Methods are added when people ask for them, so if there's something that you can do on the site but not with the API, just [[Contact us]] and we'll add it.

### Get the authenticated user

```json
GET http://schoolido.lu/api/users/me/
```

Parameters and response similar to [Get a user by username](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-a-user-by-username).

### Add a __card in account__

```json
POST http://schoolido.lu/api/ownedcards/
```

###### POST parameters

| Name | Value | Default value |
|------|-------|---------------|
| `owner_account` | id of the account | *Required* |
| `card` | id of the card | *Required* |
| `stored` | [stored enum](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#enum-values-2) | Deck |
| `idolized` | bool | False |
| `max_level` | bool | False |
| `max_bond` | bool | False | 
| `skill` | skill level between 1 and 8 | 1 |
| `expiration` | date time when a card in the present box expires | null |

**Response:** Owned card object. See [Get a card in account](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-a-card-in-account)

### Edit a __card in account__

```json
PATCH http://schoolido.lu/api/ownedcards/{owned card id}/
```

See POST parameters in [Add a card in account](#add-a-card-in-account), except `owner_account` and `card` that are not editable.

**Response:** Owned card object. See [Get a card in account](#get-a-card-in-account)

### Delete a __card in account__

```json
DELETE http://schoolido.lu/api/ownedcards/{owned card id}/
```

**Response:** `204 NO CONTENT` with an empty body.

### __Follow__ a user

```json
POST http://schoolido.lu/api/users/{username}/follow/
```

**Response:** 

```json
{"follow": "followed"}
```

### Delete a __card in account__

```json
DELETE http://schoolido.lu/api/users/{username}/follow/
```

**Response:** 

```json
{"follow": "unfollowed"}
```

#### Note regarding cards in accounts

- A promo card will always be idolized
- A special card will never be idolized
- Non idolized cards will never be max bonded or max leveled
- Cards in album will always have a skill level 1

The owned card objects will always respect these rules. Attempting to change one of these behaviors will not work, but you will not receive an error. Therefore, it's recommended to update your full objects when you receive a response (and not just what you edited) to make sure it really corresponds to what's in database.

Staff only methods
===

###### Cards

`POST /api/cards/` Create a new card

`PATCH/DELETE /api/cards/{id}/` Edit/Remove an existing card

- You may upload images using a multi-part form-data.
- To set the idol, specify the English name of the idol: `idol=Kousaka Honoka`. Idol is not removable in a card object.
- To set the event, specify the Japanese name of the event: `event=Score Match Round 2`. To unset the event, specify `event=None`