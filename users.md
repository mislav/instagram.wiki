# User resources

Single user (recurring pattern):

    {
      "pk": 314790,
      "username": "yumeno_kanbai",
      "full_name": "Yumeno Kanbai",
      "profile_pic_url": "http://distillery.s3.amazonaws.com/profiles/-.jpg"
    }

## Extended user info (unauthenticated)

GET `http://instagr.am/api/v1/users/<ID>/info/`

    {
      "user": {
        "pk": 104694,
        "username": "ivana",
        "full_name": "Ivana Vasilj",
        "profile_pic_url": "http://distillery.s3.amazonaws.com/profiles/-.jpg",
        "follower_count": 8,
        "following_count": 9,
        "media_count": 22
      },
      "status": "ok"
    }

## User search

POST `http://instagr.am/api/v1/users/search/`

Params:

* **query**: search term (matched against both full name and username)

Example response:

    {
      "users": [<users>],
      "num_results": 27,
      "status": "ok"
    }

## Address book search

POST `http://instagr.am/api/v1/address_book/find/`

Params:

* **contacts**: a JSON payload

Contacts payload format:

    [
      {
        "first_name": "John",
        "last_name": "Doe",
        "email_addresses": ["johndoe@example.com", ...]
      },
      ...
    ]

Note: regardless of the fact that "contacts" value is in JSON format, the whole POST body still has to be encoded in the standard way for forms ("application/x-www-form-urlencoded").

Response format:

    {
      "users": [<users>],
      "status": "ok"
    }

## Twitter friends lookup

POST `http://instagr.am/api/v1/twitter/find/`

Params:

* **twitter_username**
* **twitter_access_token_key**
* **twitter_access_token_secret**
* **share_to_twitter**: unknown (the iPhone client sends "1")

Response format:

    {
      "users": [<users>],
      "status": "ok"
    }
