# Instagram API

This documents Instagram's unofficial API used by their iPhone app. The API is *not publicized* by Instagram and therefore is to be considered **unstable**.

On the other hand, the API seems well-designed (for the most part) and easy to use. All responses are in JSON format. Some resources are available without authentication; such are indicated explicitly here in the docs.

## Resources

* [[Users]] — user info, search
* [[Media]] — permalink, like, post comment, upload media
* [[Timelines]] — main timeline, popular items, single user's items
* [[Friendships]] — followers stats
* [[Activity]] — personal updates
* [[Authentication]]

**Note:** recurring representations of users and media items are truncated in sample responses; their format is documented in [[Users]] and [[Media]], respectively.

### Specific resources not requiring authentication:

* User info
* Popular timeline
* Single user's items

### To be documented:

* Friend finder APIs
* Profile updating

## Client libraries

* [Mislav's "instagram"](https://github.com/mislav/instagram) (Ruby)
* [rays/python-instagram](https://github.com/rays/python-instagram) (Python) — work in progress
