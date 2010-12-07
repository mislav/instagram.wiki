# Timeline resources

All timeline types share the same response format (shown in the end).

## Personal timeline

GET `http://instagr.am/api/v1/feed/timeline/`

## Popular timeline (unauthenticated)

GET `http://instagr.am/api/v1/feed/popular/`

## User's timeline (unauthenticated)

GET `http://instagr.am/api/v1/feed/user/<ID>/`

Params:

* **max_id**: fetch records until ID given

Example response:

    {
      "items": [
        <media>,
        ...
      ],
      "num_results": 32,
      "status": "ok"
    }

## User's timeline in JSONP for cross-site requests

If you need to fetch a user's timeline in your client-side JavaScript, your only option is [JSONP][] since Ajax is limited with the same-origin request policy.

Instagram API doesn't support JSONP, but you can use [instagram.heroku.com](http://instagram.heroku.com) which acts as a JSON proxy site:

GET `http://instagram.heroku.com/users/<ID>.json?_callback=<NAME>`

Example response if the callback was named "myInstagram":

    myInstagram({"items":[...]})

This is designed so can use the above resource in combination with the dynamic SCRIPT tag.

## Location-based timeline (unauthenticated)

GET `http://instagr.am/api/v1/feed/location/<ID>/`

Gets all medias taken at the location specified by ID. The location ID is the value of the "location.pk" key in a [[media]].

Response format:

    {
      "items": [<medias>],
      "num_results": 2,
      "status": "ok"
    }


[jsonp]: http://en.wikipedia.org/wiki/JSON#JSONP
