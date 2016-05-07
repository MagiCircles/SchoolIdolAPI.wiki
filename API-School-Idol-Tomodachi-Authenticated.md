If you wish to go further with the API and modify the data in the database, you will need to be authenticated. We use [OAuth2](http://oauth.net/2/).

Authentication
===

[Contact us](http://schoolido.lu/about/) with the details of how you would like to use our API and we will send you a Cliend ID and a Client Secret, which are required to authenticate to the API.

Grant type is going to be `authorization-code`. Staff members may get a `password` grant type.

A sample web app will be published soon. Just keep in mind that implementing an OAuth scenario yourself is generally not a good idea, so you should search for nice OAuth client libraries that will do the job for you.

Notes
===

- Only supports basic key/value data formatting or multi-part when uploading images.
- To send a boolean, use `True` or `False`.
- Dates are formatted like this: `YYYY-MM-DDThh:mm[:ss[.uuuuuu]][+HH:MM|-HH:MM|Z]` example: `2015-02-15T08:00`
- Some fields are required to create, some are not. Some fields are editable, some are not. This document isn't going to exhaustively list these because it would be a pain to maintain, so just test all the fields \o/

Regular user
===

Methods are added when people ask for them, so if there's something that you can do on the site but not with the API, just [contact us](http://schoolido.lu/about/) and we'll add it.

`POST /api/ownedcards/` Add a card to your collection

`PATCH/DELETE /api/ownedcards/{id}/` Edit/Remove an existing card from your collection

Staff
===

###### Cards

`POST /api/cards/` Create a new card

`PATCH/DELETE /api/cards/{id}/` Edit/Remove an existing card

- You may upload images using a multi-part form-data.
- To set the idol, specify the English name of the idol: `idol=Kousaka Honoka`. Idol is not removable in a card object.
- To set the event, specify the Japanese name of the event: `event=Score Match Round 2`. To unset the event, specify `event=None`