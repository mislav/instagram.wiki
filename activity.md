# Activity stream

Shown in the "news" tab on the iPhone, activity is information about comments and likes on your items since it was last fetched.

## Recent activity

GET `http://instagr.am/api/v1/activity/recent/`

    {
      "items": [
        {
          "updates": [
            {
              "created_at": 1290888710.0,
              "content_type": "like",
              "media_id": 4677956,
              "media": <media>,
              "user": <user>
            },
            {
              "created_at": 1290871615.0,
              "content_type": "friendship",
              "updated_at": 1290871615.0,
              "target_user": <user>,
              "source_user": <user>,
              "status": 1
            },
            ...
          ],
          "update_type": "media_and_follow_updates"
        }
      ],
      "status": "ok"
    }