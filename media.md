Single media (recurring pattern):

    {
      "pk": 6844295,
      "media_type": 1,
      "filter_type": "1",
      "device_timestamp": 1291067716.0,
      "user": <user>,
      "taken_at": 1291067762.0,
      "code": "aG-H",
      "likers": [<users>],
      "comments": [
        {
          "created_at": 1291067788.0,
          "content_type": "comment",
          "media_id": 6844295,
          "text": "Nisshin City",
          "type": 1,
          "user": <user>
        },
        ...
      ],
      "image_versions": [
        {
          "url": "http://distillery.s3.amazonaws.com/media/-.jpg",
          "type": 5,
          "height": 150,
          "width": 150
        },
        {
          "url": "http://distillery.s3.amazonaws.com/media/-.jpg",
          "type": 6,
          "height": 306,
          "width": 306
        },
        {
          "url": "http://distillery.s3.amazonaws.com/media/-.jpg",
          "type": 7,
          "height": 612,
          "width": 612
        }
      ]
    }

Get permalink
-------------

GET `http://instagr.am/api/v1/media/<ID>/permalink/`

    {
      "permalink": "http://instagr.am/p/R2FE/",
      "status": "ok"
    }
