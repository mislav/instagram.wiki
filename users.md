Single user (recurring pattern):

    {
      "username": "yumeno_kanbai",
      "pk": 314790,
      "profile_pic_url": "http://distillery.s3.amazonaws.com/profiles/-.jpg",
      "full_name": "Yumeno Kanbai"
    }

User info
---------

*No authentication*

GET `http://instagr.am/api/v1/users/<ID>/info/`

    {
      "user": {
        "following_count": 9,
        "username": "ivana",
        "pk": 104694,
        "follower_count": 8,
        "profile_pic_url": "http://distillery.s3.amazonaws.com/profiles/-.jpg",
        "full_name": "Ivana Vasilj",
        "media_count": 22
      },
      "status": "ok"
    }

User search
-----------

POST `http://instagr.am/api/v1/users/search/`

Params:

* **query**: search term (matched against both full name and username)

Example response:

    {
      "users": [<users>],
      "num_results": 27,
      "status": "ok"
    }
