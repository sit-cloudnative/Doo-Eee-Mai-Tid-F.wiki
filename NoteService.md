## Create Note
Add a note for a video.

```
POST /notes
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`userId`|number|yes|Id of a user.|
|`videoId`|number|yes|The id of a video to add a note to.|
|`content`|string|yes|Note content|

Example request body:
```json
{
    "userId": 1,
    "videoId": 8380,
    "content": "Oh hi! Here is a short note you typed."
}
```

Example response:
```json
{
    "createdAt": "2018-11-09T16:12:33.721+0000",
    "updatedAt": "2018-11-09T16:12:33.721+0000",
    "id": 9,
    "userId": 1,
    "videoId": 8286,
    "content": "Oh hi! Here is a short note you typed."
}
```

---