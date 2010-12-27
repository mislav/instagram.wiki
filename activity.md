# Activity stream

Shown in the "news" tab on the iPhone, activity is information about new followers and likes of your items since it was last fetched. It also includes @-mentions of your username in other people's uploads.

## Recent activity

GET `http://instagr.am/api/v1/activity/recent/`

    {
      "items": [
        {
          "updates": [
            {
              "content_type": "like",
              "media_id": 4677956,
              "created_at": 1290888710.0,
              "media": <media>,
              "user": <user>
            },
            {
              "content_type": "friendship",
              "target_user": <user>,
              "source_user": <user>,
              "created_at": 1290871615.0,
              "updated_at": 1290871615.0,
              "status": 1
            },
            {
              "content_type": "comment",
              "media_id": 12029967,
              "text": "Yesterday's Belgrade walk with @norbertc and @mislav",
              "created_at": 1293368364.0,
              "user": <user>,
              "media": <media>,
              "type": 1
            },
            ...
          ],
          "update_type": "media_and_follow_updates"
        }
      ],
      "status": "ok"
    }
