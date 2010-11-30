# Friendship resources

"Friendships" are simply follower/following relationships between users.

## Many friendships info

POST `http://instagr.am/api/v1/friendships/show_many/`

Params:

* **user_id**: user's ID; this param can be supplied multiple times

Example response:

    {
      "friendship_statuses": {
        "312278": {
          "outgoing_request": false,
          "following": false
        },
        ...
      },
      "status": "ok"
    }

## Single friendship info

GET `http://instagr.am/api/v1/friendships/show/<ID>/`

    {
      "incoming_request": false,
      "outgoing_request": false,
      "status": "ok",
      "followed_by": true,
      "following": true
    }

## My follower stats

GET `http://instagr.am/api/v1/friendships/stats/`

    {
      "is_private": false,
      "status": "ok",
      "counts": {
        "followers": 78,
        "following": 14
      }
    }
