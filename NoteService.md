## Create Note
Add a note for a video.

```
POST /notes
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`videoId`|number|yes|The id of a video to add a note to.|
|`content`|string|yes|Note content|

Example request body:
```json
{
    "videoId": 1,
    "content": "<p>โน้ตของฉัน</p><p>คลาวด์เนทีฟ คือ ก้อนเมฆบ่นิ</p>"
}
```

Example response:
```json
{
    "code": 200,
    "message": "Successfully added a note to video",
    "data": {
        "id": 52,
        "videoId": 1,
        "content": "<p>โน้ตของฉัน</p><p>คลาวด์เนทีฟ คือ ก้อนเมฆบ่นิ</p>"
    }
}
```

---