![LoveLive! School Idol API Logo](http://i.imgur.com/iICRSYZ.png)

If you're a developer and you would like to get the cards of the game in a convenient format, we provide a public REST API to get the cards, events, idols, and more!

__We'd love to talk to you!__ If you're creating or you plan to create something that uses our API, __[contact us](http://schoolido.lu/#contactModal)__ so we can help you, give you feedback, ideas, and even promote it when you're ready.

If you would like to get more data that is not available in the current API, [contact us](http://schoolido.lu/#contactModal) and we will see what we can do for you ;)

If you would like to contribute, see [[the contribute page|Contribute]].

_Note that since we provide this service for free, unfortunately, we cannot 100% guarantee its uptime. However, we believe our architecture is reliable enough to be used in a production environment._

## Methods

###### School Idol Festival Game
1. [Get a __card__ by id](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-a-card-by-id)
2. [Get the list of __cards__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-the-list-of-cards)
3. [Get only card ids](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-only-card-ids)
4. [Get the list of __events__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-the-list-of-events)
5. [Get the __latest events__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-the-latest-events)
6. [Get an __event__ by Japanese name](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-an-event-by-japanese-name)
7. [Get the list of __idols__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-the-list-of-idols)
8. [Get an __idol__ by romaji name](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-an-idol-by-romaji-name)
9. [Get the list of __songs__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-the-list-of-songs)
10. [Get a __song__ by name](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-a-song-by-name)

###### School Idol Tomodachi Community
1. [Get a __user__ by username](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-a-user-by-username)
2. [Get the list of __users__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-the-list-of-users)
3. [Get an __account__ by id](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-an-account-by-id)
4. [Get the list of __accounts__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-the-list-of-accounts)
5. [Get the list of __cards in account__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-the-list-of-cards-in-accounts)
6. [Get a __card in account__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-a-card-in-account)
7. [Get the list of __event participations__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-the-list-of-event-participations)
8. [Get an __event participation__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-an-event-participation)
9. [Get __activities__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-activities)
10. [Get mobile apps information](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-mobile-apps-information)

###### School Idol Tomodachi Authenticated methods

1. [Get your access and authenticate](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-School-Idol-Tomodachi-Authenticated#get-your-access)
2. [Get the __authenticated user__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-School-Idol-Tomodachi-Authenticated#get-the-authenticated-user)
3. [Add a __card in account__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-School-Idol-Tomodachi-Authenticated#add-a-card-in-account)
4. [Edit a __card in account__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-School-Idol-Tomodachi-Authenticated#edit-a-card-in-account)
5. [Delete a __card in account__](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-School-Idol-Tomodachi-Authenticated#delete-a-card-in-account)

## Technical Notes

It returns __JSON objects__ that you can easily parse and use in your own tools or services, using any programming language or library. It enables CORS, so you can use it in Javascript as well.

You can pretty much consider that __any JSON field might be null__. The site is purposely very permissive in that matter, since we might not have all the information or users might not want to fill everything.

__Boolean values__ in JSON are represented using `true` and `false`, but boolean values given as parameters in your requests are expected to be `True` or `False`.

Paginated objects give you the total number of elements. If you want to know the total number of pages, you can just divide it by the page size, which is 10 by default and can be specified with the `page_size` parameter.

When you use the `ordering` parameter, you can specify multiple ordering fields using commas: `?ordering=rarity,attribute`, and you can reverse the order using `-`: `?ordering=-rarity`. Some endpoints also allow you to randomize the results with `?ordering=random`.