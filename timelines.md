Personal timeline
-----------------

GET `http://instagr.am/api/v1/feed/timeline/`

Popular timeline
----------------

*No authentication*

GET `http://instagr.am/api/v1/feed/popular/`

User's timeline
---------------

*No authentication*

GET `http://instagr.am/api/v1/feed/user/<ID>/`

Params:

* **max_id**: fetch records until ID given

All timelines example response
------------------------------

    {
      "items": [
        <media>,
        ...
      ],
      "num_results": 32,
      "status": "ok"
    }
    