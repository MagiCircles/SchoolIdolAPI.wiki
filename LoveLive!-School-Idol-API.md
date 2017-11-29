![LoveLive! School Idol API Logo](http://i.imgur.com/iICRSYZ.png)

If you're a developer and you would like to get the cards of the game in a convenient format, we provide a public REST API to get the cards, events, idols, and more!

__We'd love to talk to you!__ If you're creating or you plan to create something that uses our API, __[contact us](http://schoolido.lu/#contactModal)__ so we can help you, give you feedback, ideas, and even promote it when you're ready.

If you would like to get more data that is not available in the current API, [contact us](http://schoolido.lu/#contactModal) and we will see what we can do for you ;)

If you would like to contribute, see [[the contribute page|Contribute]].

_Note that since we provide this service for free, unfortunately, we cannot 100% guarantee its uptime. However, we believe our architecture is reliable enough to be used in a production environment._

## Technical Notes

It returns __JSON objects__ that you can easily parse and use in your own tools or services, using any programming language or library. It enables CORS, so you can use it in Javascript as well.

###### Missing or null fields

The guaranteed JSON fields are marked with :white_check_mark:. You can consider that __any other field might be null__. The site is purposely very permissive in that matter, since we might not have all the information or users might not want to fill everything. We recommend you to make sure that your service works no matter what's missing.

###### Pagination

<a name="paginated"></a>Paginated endpoints give you the total number of elements in `count`. If you want to know the total number of pages, you can just divide it by the page size, which is 10 by default and can be specified with the `page_size` parameter.

###### Ordering

When you use the `ordering` parameter, you can specify multiple ordering fields using commas: `?ordering=rarity,attribute`, and you can reverse the order using `-`: `?ordering=-rarity`. Most endpoints allow to order by any field. Some endpoints also allow you to randomize the results with `?ordering=random`.

###### Fields and Parameters types

- `String` may contain unicode characters, such as Japanese characters but not only.
- `URL` are strings that always start with `http://`
- `Date` may be formatted differently, see each field and parameter individually.
- __Boolean values__ in JSON are represented using `true` and `false`, but boolean values given as parameters in your requests are expected to be `True` or `False`.
- `Localized string` will return different strings depending on the HTTP header `Accept-Language`. The list of accepted languages is [here](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/blob/master/schoolidolapi/settings.py#L111). Default language is `en`.

## Endpoints & Methods

###### School Idol Festival Game

1. **[[Cards|API Cards]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Cards#objects)
    1. [Get the list of cards](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Cards#get-the-list-of-cards)
    1. [Get a card by id](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Cards#get-a-card-by-id)
    1. [Get only card ids](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Cards#get-only-card-ids)
    1. [Handling combined events in English version](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Cards#handling-combined-events-in-english-version)
1. **[[Idols|API Idols]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Idols#objects)
    1. [Get the list of idols](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Idols#get-the-list-of-idols)
    1. [Get an idol by name](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Idols#get-an-idol-by-name)
1. **[[Events|API Events]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Events#objects)
    1. [Get the list of events](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Events#get-the-list-of-events)
    1. [Get an event by Japanese name](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Events#get-an-event-by-japanese-name)
1. **[[Songs|API Songs]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Songs#objects)
    1. [Get the list of songs](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Songs#get-the-list-of-songs)
    1. [Get a song by name](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Songs#get-a-song-by-name)
    1. [Use itunes ID to play a preview of the songs](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Songs#use-itunes-id-to-play-a-preview-of-the-songs)
1. **[[Cached data|API Cached data]]**

###### School Idol Tomodachi Community
1. **[[Users|API Users]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Users#objects)
    1. [Get the list of users](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Users#get-the-list-of-users)
    1. [Get a user by username](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Users#get-a-user-by-username)
    1. [Get the authenticated user](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Users/#get-the-authenticated-user)
    1. [Follow a user](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Users/#follow-a-user)
    1. [Unfollow a user](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Users/#unfollow-a-user)
1. **[[Accounts|API Accounts]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Accounts#objects)
    1. [Get the list of accounts](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Accounts#get-the-list-of-accounts)
    1. [Get an account by id](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Accounts#get-an-account-by-id)
    1. [Edit an account](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Accounts#edit-an-account)
1. **[[Owned Cards|API Owned Cards]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards#objects)
    1. [Get the list of owned cards](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards#get-the-list-of-owned-cards)
    1. [Get an owned card by id](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards#get-an-owned-card-by-id)
    1. [Add an owned card](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards/#add-an-owned-card)
    1. [Edit an owned card](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards/#edit-an-owned-card)
    1. [Note regarding adding/editing owned cards](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards/#note-regarding-adding-editing-owned-cards)
    1. [Delete an owned card](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Owned-Cards/#delete-an-owned-card)
1. **[[Teams|API Teams]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Teams#objects)
    1. [Get the list of teams](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Teams#get-the-list-of-teams)
    1. [Get a team by id](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Teams#get-a-team-by-id)
    1. [Add a team](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Teams/#add-a-team)
    1. [Edit a team](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Teams/#edit-a-team)
    1. [Delete a team](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Teams/#delete-a-team)
1. **[[Activities|API Activities]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Activities#objects)
    1. [Note regarding likes](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Activities#note-regarding-likes)
    1. [Get the list of activities](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Activities#get-the-list-of-activities)
    1. [Get an activity by id](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Activities#get-an-activity-by-id)
    1. [Post an activity](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Activities#post-an-activity)
    1. [Edit an activity](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Activities#edit-an-activity)
    1. [Delete an activity](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Activities#delete-an-activity)
    1. [Like an activity](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Activities#like-an-activity)
    1. [Unlike an activity](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Activities#unlike-an-activity)
1. **[[Mobile Apps|API Mobile Applications]]**
    1. [Objects](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Mobile-Applications#objects)
    1. [Get Android app information](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Mobile-Applications#get-android-app-information)

###### Authentication

1. [[Get your access|API Authentication]]
1. [Learn more about authentication](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Authentication)
1. [List of methods that require authentication](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API-Authentication#methods)

## API Updates

- On Twitter: [@schoolidolapi](https://twitter.com/schoolidolapi)
- Mailing list: [schoolidolapi@googlegroups.com](https://groups.google.com/forum/#!forum/schoolidolapi/join)

Both get the exact same updates every time something changes on the API. I reply to replies/DMs/emails on both.

_If you use the API, please follow one of them to make sure your service doesn't break when we change something._

If you want to follow every single thing about the development behind the API and [School Idol Tomodachi](http://schoolido.lu/), you can also follow [the GitHub repository](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/) to see all the commits. I also keep [the bug tracker](https://waffle.io/schoolidoltomodachi/schoolidolapi) updated with the upcoming features and bugs.

See also: [[API Changelog]]

## General advice when using the API

- Add slashes `/` at the end of all your API calls to avoid a redirection every time

- Don't ask to expand data if you don't need it, it makes everything much slower

- Don't ask for a big `page_size` hoping you'll get all you need. Big pages take a lot of time to generate and the server just kinds of stops to generate your page which makes the site very slow for everybody else. Instead, get pages one at a time and try to find a number of elements per page that suits your needs. In general, a good number of elements is 1.5 x what you can see in one view of your application. For instance, if most users see 10 cards when they load the list, ask for 15 every time.

- If you have to get a very long long list of elements and then manually search through it in your code, you're doing it wrong. We provide lots of filters, so use them! If you need to filter/search through something very specific and can't find how to do it, contact me, I might update the API for you.

- In general, if you have to do a `for` or a `while` in which you get data from the API (except for pagination), you're doing it wrong. There's probably a way to get the data you need without spamming with queries (and you'll just get kicked out at some point). Example:
  - If you do something like:
    1. get all the owned cards in the API
    2. for each owned card, get the card in the API
  - You should do something like: get all the owned cards with the parameter `expand_card`

- If there's anything you're not sure about, or if you just want to know if everything is fine before publishing your code, talk to me! I'll always take the time to help.

## Apps that use this API

| App | Author |
|-----|--------|
| [School Idol Tomodachi Team Builder](https://www.reddit.com/r/SchoolIdolFestival/comments/47vdzx/school_idol_tomodachi_team_builder/) | [765PRO](http://schoolido.lu/user/765PRO/) |
| [Sukutomo Android app](http://schoolido.lu/android/) | [Arukantara](http://schoolido.lu/user/Arukantara/) |
| [Sukutomo iOs app](https://github.com/SchoolIdolTomodachi/Sukutomo-iOs) _coming soon_ | [db0](http://schoolido.lu/user/db0/) |
| [SIF Cards Tier List](http://sif.artonico.com/) | [artonico](http://schoolido.lu/user/artonico/) |
| [LoveLive+ Android app](https://github.com/Kevin170113664/lovelive_rock) | [Kevin170113664](https://twitter.com/Kevin170113664/) |
| [Waifu Simulator](https://llsif-waifu-sim.github.io/) | [vanstorm9](https://www.reddit.com/user/vanstorm9/submitted/) |
| [SIF Card Tiers](https://dreamsicl.github.io/sif-card-tiers/) | [dreamsicl](http://schoolido.lu/user/dreamsicl/) |