### Get a __user__ by username

```json
GET http://schoolido.lu/api/users/{username}/

{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "username": "db0",
      "date_joined": "2015-02-05T05:16:54.953324Z",
      "accounts": [
        {
          "pk": 1,
          "owner": "db0",
          "nickname": "\u30c7\u30d3",
          "friend_id": 737445774,
          "language": "JP",
          "os": "Android",
          "center": 206,
          "rank": 132
        },
        {
          "pk": 2,
          "owner": "db0",
          "nickname": "db0",
          "friend_id": 571873126,
          "language": "EN",
          "os": "Android",
          "center": 85,
          "rank": 115
        },
        {
          "pk": 6734,
          "owner": "db0",
          "nickname": "dbtest",
          "friend_id": null,
          "language": "TW",
          "os": "iOs",
          "center": null,
          "rank": null
        }
      ],
      "preferences": {
        "color": "Pure",
        "description": "I started playing LLSIF (EN+JP) last summer because I like rhythm games and anime idols, but I started watching the anime after playing the game. As a result, I changed my favorite character from Eli (because I liked the design) to Hanayo (because she loves food).\r\nI'm a relatively casual gamer, since I don't pay for lovecas and I never got a 2nd or 3rd SR in any event.\r\n\r\nI like collecting cards and getting rewards, so I created this website [School Idol \u53cb\u9054](http://schoolido.lu/) with [@lamagicien](http://schoolido.lu/user/Lamagicien) that lets you track the cards you own/idolized/max leveled/max bonded. It got a bit of attraction and people started using it just to show their cards to others, so we keep updating it. We're very happy to see that it's useful!\r\n\r\nIn real life, I'm the founder and CEO of a startup that publishes [an iPhone app](http://about.life.tl/) to make your life more exciting.\r\n\r\nAbout animes and stuff,  I founded [a fansub group](http://zerofansub.net/) about 8 years ago and it's still running today but I don't manage it anymore. I also used to do [cosplay](http://www.cosplay.com/member/125690/costumes/) but I stopped since my travelling habits don't allow me to do that anymore.\r\n\r\n- Chat with the staff on Twitter @schoolidolu\r\n- Use [this site](https://waffle.io/schoolidoltomodachi/schoolidolapi) to give us suggestions or report bugs\r\n- Browse my other projects on [my personal website](http://db0.fr/)",
        "best_girl": "Koizumi Hanayo",
        "location": "San Francisco, CA",
        "latitude": 37.7792768,
        "longitude": -122.4192704,
        "private": true,
        "status": "THANKS",
        "avatar": "http://www.gravatar.com/avatar/8e731f8661ed8a4549e5445ccffe388a?s=200&d=http%3A%2F%2Fschoolido.lu%2Favatar%2Ftwitter%2Fdbschoolidol"
      },
      "links": [
        {
          "url": "http://twitter.com/dbschoolidol",
          "relevance": null,
          "type": "twitter"
        },
        {
          "url": "https://www.facebook.com/db0company",
          "relevance": null,
          "type": "facebook"
        }
      ]
    }
  ]
}
```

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

* __Navigate__ through pages using the `page` parameter:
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

### Get an __account__ by id

### Get the list of __accounts__

### Get a __user__
### Get the list of __accounts__
### Get an __account__
### Get the list of __cards in account__
### Get a __card in account__
### Get the list of __event participations__
### Get an __event participation__