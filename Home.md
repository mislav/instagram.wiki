# Unofficial Instagram API

This site documents Instagram's **unofficial** API used by their iPhone app. This is **not** what you want to use if you're creating Instagram apps. Instead, visit [their official API site][official].

## What you need to know

* All requests have to contain "Instagram" in the user-agent header
* Most requests need to contain session cookies after [[authentication]], with the exception of few resources listed below
* All responses are in JSON format

## Resources

* [[Users]] — user info, search, Addressbook/Twitter friends lookup
* [[Media]] — permalink, like, post comment, upload media
* [[Timelines]] — main timeline, popular items, single user's items
* [[Searching|search]] — search tags, tag info, find by tag
* [[Friendships]] — followers stats, list of following/followers
* [[Activity]] — personal updates
* [[Account]] — update personal info, privacy settings
* [[Authentication]]

**Note:** recurring representations of users and media items are truncated in sample responses; their format is documented in [[Users]] and [[Media]], respectively.

### Specific resources not requiring authentication:

* User info
* Popular timeline
* Single user's items
* Searching tags / search by tag

## Client libraries

* [Mislav's "instagram"][mislav] (Ruby) — in use at [instagram.heroku.com](http://instagram.heroku.com)
* [rays/python-instagram][rays] (Python) — work in progress
* [gruzilla/phpinstagram][gruzilla] (PHP) — work in progress


[instagram]: http://instagr.am/
[mislav]: https://github.com/mislav/instagram
[rays]: https://github.com/rays/python-instagram
[gruzilla]: https://github.com/gruzilla/phpinstagram
[official]: http://instagram.com/developer/ "Official Instagram API site and documentation"
