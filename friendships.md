# Friendship resources

"Friendships" are follower/following relationships between users.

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

## List of followers/followed users

GET `http://instagr.am/api/v1/friendships/<ID>/followers/`
    
GET `http://instagr.am/api/v1/friendships/<ID>/following/`

Response format:

    {
      "users": [<users>],
      "status": "ok"
    }
    

## Single friendship info

GET `http://instagr.am/api/v1/friendships/show/<ID>/`

Returns friendship status between the current user and another user specified by ID.

Example response:

    {
      "incoming_request": false,
      "outgoing_request": false,
      "followed_by": true,
      "following": true,
      "status": "ok"
    }

## Many friendships info

POST `http://instagr.am/api/v1/friendships/show_many/`

Similar to single friendship resource, this resource fetches friendship statuses between the current user and any number of other users specified by "user_id" values.

Params:

* **user_id**: user's ID; this param can be supplied multiple times

Example response for "user_id=312278&user_id=...":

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

## Start following a user

GET `http://instagr.am/api/v1/friendships/create/<ID>/`

Response format:

    {
      "status": "ok",
      "friendship_status": {
        "following": true,
        "outgoing_request": false
      }
    }


## Stop following a user

GET `http://instagr.am/api/v1/friendships/destroy/<ID>/`

Response format:


    {
      "status": "ok", 
      "friendship_status": {
        "incoming_request": false, 
        "followed_by": true,
        "outgoing_request": false, 
        "following": false,
        "blocking": false,
        "is_private": false
       }
    }
