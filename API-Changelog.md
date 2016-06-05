**:warning: This page only contains big updates changelogs.**

*For small frequent updates, please [follow our Twitter or our mailing list](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/LoveLive!-School-Idol-API#api-updates).*

April 19th 2016
---

Summary:
- Fields remove to improve performance
- Fields only accessible when asking for it with `expand_***`

###### Cards endpoints

[`GET https://schoolido.lu/api/cards/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-the-list-of-cards)

[`GET https://schoolido.lu/api/cards/{id}/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-a-card-by-id)

- **Event** objects in Cards are now partial. They contain the following fields: `english_name`, `japanese_name`, `image`. To get the full Event object (slower), use the parameter `expand_event`.

- **Idol** objects in Cards are now partial. They contain the following fields: `name`, `japanese_name`, `year`, `main_unit`, `sub_unit`, `school`. To get the full Idol object (slower), use the parameter `expand_idol`.

- The `defaultimage` parameter doesn't work anymore. Just check if it's null and use your own image :)

- The `owned_cards` field doesn't work anymore. To get the owned cards of an account, use the [ownedcards endpoint](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-a-card-in-account)

###### Accounts endpoints

[`GET https://schoolido.lu/api/accounts/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-the-list-of-accounts)

[`GET https://schoolido.lu/api/accounts/{id}/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-an-account-by-id)

- `Center` field object is now partial. It contains the following fields: `id` (the id of the OwnedCard), `card` (the id of the Card in the OwnedCard), `round_image` (URL), `attribute`, `card_text` (#136 Koizumi Hanayo SR).

- A new field called `starter` has been added and contains the following fields: `id` (of the Card), `round_image`, `card_text` ("#29 Ayase Eli R" for example), `attribute`.

- The `owner` field contains the username of the owner. To get the full owner object (slower), use the parameter `expand_owner`.

###### Users endpoints

[`GET http://schoolido.lu/api/users/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-the-list-of-users)

[`GET http://schoolido.lu/api/users/{username}/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-a-user-by-username)

- Now only contains the following fields: `username`, `date_joined`, `website_url`.
- To get the accounts (slower), use the parameter `expand_accounts`.
- To get the preferences (slower), use the parameter `expand_preferences`.
- To get the links (slower), use the parameter `expand_links`.

###### Events endpoints

[`GET http://schoolido.lu/api/events/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-the-list-of-events)

[`GET http://schoolido.lu/api/events/{japanese name}/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-an-event-by-japanese-name)

- The fields `song` and `cards` are not in the Event object anymore.

###### Songs endpoints

[`GET http://schoolido.lu/api/songs/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-the-list-of-songs)

[`GET http://schoolido.lu/api/songs/{song name}/`](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-a-song-by-name)

- The field `event` is not in the Song object anymore, but you can get it using the parameter `expand_event`.

- If you want to use the `itunes_id` to allow your users to listen to a preview of the song, here's how: https://jsfiddle.net/vuw1z7o8/

###### No changes (except internal optimizations) in:

- [OwnedCards endpoints](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---School-Idol-Tomodachi#get-a-card-in-account)
- [Idols endpoints](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/API---LoveLive!-School-Idol-Festival-Game#get-the-list-of-idols)

Note however that if you use the `expand_card` or `expand_account` in the **OwnedCards** endpoint, the objects inside also get affected by the changes in their respective endpoints.
