# Instagram API

This site documents Instagram's unofficial API as used by their iPhone app. The API is *not publicized* by [Instagram][] and therefore is to be considered **unstable**.

On the other hand, the API seems well-designed (for the most part) and easy to use. All responses are in JSON format. Some resources are available without authentication; such are explicitly marked in the documentation.

## Resources

* [[Users]] — user info, search, Addressbook/Twitter friends lookup
* [[Media]] — permalink, like, post comment, upload media
* [[Timelines]] — main timeline, popular items, single user's items
* [[Friendships]] — followers stats, list of following/followers
* [[Activity]] — personal updates
* [[Account]] — update personal info, privacy settings
* [[Authentication]]

**Note:** recurring representations of users and media items are truncated in sample responses; their format is documented in [[Users]] and [[Media]], respectively.

### Specific resources not requiring authentication:

* User info
* Popular timeline
* Single user's items

## Client libraries

* [Mislav's "instagram"][mislav] (Ruby) — in use at [instagram.heroku.com](http://instagram.heroku.com)
* [rays/python-instagram][rays] (Python) — work in progress
* [gruzilla/phpinstagram][gruzilla] (PHP) — work in progress


[instagram]: http://instagr.am/
[mislav]: https://github.com/mislav/instagram
[rays]: https://github.com/rays/python-instagram
[gruzilla]: https://github.com/gruzilla/phpinstagram