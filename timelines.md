# Timeline resources

All timeline types share the same response format (shown in the end).

## Personal timeline

GET `http://instagr.am/api/v1/feed/timeline/`

## Popular timeline (unauthenticated)

GET `http://instagr.am/api/v1/feed/popular/`

## User's timeline  (unauthenticated)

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
    