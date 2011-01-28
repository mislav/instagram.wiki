# Searching

## Search tags (unauthenticated)

GET `http://instagr.am/api/v1/tags/search/`

Params:

* **q**: query string

Example response:

    {
      "results": [
        {
          "name": "cats",
          "media_count": 60
        },
        ...
      ],
      "status": "ok"
    }

## Get tag info (unauthenticated)

GET `http://instagr.am/api/v1/tags/<TAG>/info/`

    {
      "profile": null,
      "media_count": 200,
      "status": "ok"
    }

## Search by tag (unauthenticated)

GET `http://instagr.am/api/v1/feed/tag/<TAG>/`

Params:

* **max_id**: fetch records until ID given

Response format:

    {
      "num_results": 32,
      "items": [<medias>],
      "more_available": true,
      "next_max_id": 56759,
      "status": "ok"
    }
