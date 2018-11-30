
# Important
For all endpoints, you '**must**' request with '**Authorization**' header so the middleware can get userId if necessary. 
Or else, you will get **'400 Bad Request**' response.

Example request header:
```json
{
    "Authorization": "Bearer ________token________",
}
```

---

## Create Note
Add a note for a video.

```
POST /notes
```
Request Body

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

## Edit Note
Edit a note.

```
PUT /notes/{noteId}
```

Request Query

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`userId`|number|yes|Id of a user.|

Request Body

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`content`|string|yes|Note content|

Example request body:
```json
{
    "content": "{{content}}"
}
```

Example response:
```json
{
    "createdAt": "2018-11-03T15:28:01.000+0000",
    "updatedAt": "2018-11-03T17:55:22.000+0000",
    "id": 1,
    "userId": 1,
    "videoId": 8380,
    "content": "Oh hi! Here is a short note you typed."
}
```

---

## Get All Notes
Get all notes from the system.

```
GET /notes
```

Example response:
```json
[
    {
        "createdAt": "2018-11-03T15:28:01.000+0000",
        "updatedAt": "2018-11-03T17:55:22.000+0000",
        "id": 1,
        "userId": 1,
        "videoId": 8380,
        "content": "Oh hi! Here is a short note you typed."
    },
    {
        "createdAt": "2018-11-03T15:30:18.000+0000",
        "updatedAt": "2018-11-03T15:30:19.000+0000",
        "id": 2,
        "userId": 1,
        "videoId": 8381,
        "content": "เรียนไรวะเนี่ย"
    },
    {
        "createdAt": "2018-11-03T16:32:37.000+0000",
        "updatedAt": "2018-11-03T16:32:37.000+0000",
        "id": 3,
        "userId": 1,
        "videoId": 8083,
        "content": "Oh ha yo arigato gosaimasu"
    },
    {
        "createdAt": "2018-11-03T16:38:53.000+0000",
        "updatedAt": "2018-11-03T16:38:53.000+0000",
        "id": 4,
        "userId": 1,
        "videoId": 8286,
        "content": "Oh hi! Here is a short note you typed."
    },
    {
        "createdAt": "2018-11-03T16:39:03.000+0000",
        "updatedAt": "2018-11-03T16:39:03.000+0000",
        "id": 5,
        "userId": 1,
        "videoId": 8286,
        "content": "Oh hi! Here is a short note you typed."
    },
    {
        "createdAt": "2018-11-03T16:43:40.000+0000",
        "updatedAt": "2018-11-03T16:43:40.000+0000",
        "id": 6,
        "userId": 1,
        "videoId": 8286,
        "content": "Oh hi! Here is a short note you typed."
    },
    {
        "createdAt": "2018-11-03T17:51:29.000+0000",
        "updatedAt": "2018-11-03T17:51:29.000+0000",
        "id": 7,
        "userId": 1,
        "videoId": 8286,
        "content": "Oh hi! Here is a short note you typed."
    }
]
```

---

## Get Note by Note ID
Get a note by its ID.

```
GET /notes/{noteId}
```

Request Query

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`noteId`|number|yes|Id of a note.|

Example response:
```json
{
    "createdAt": "2018-11-03T15:28:01.000+0000",
    "updatedAt": "2018-11-03T17:55:22.000+0000",
    "id": 1,
    "userId": 1,
    "videoId": 8380,
    "content": "Oh hi! Here is a short note you typed."
}
```

---

## Get Note by User ID
Get a note by using user ID.

```
GET /notes/user
```

Example response:
```json
{
    "createdAt": "2018-11-03T15:28:01.000+0000",
    "updatedAt": "2018-11-03T17:55:22.000+0000",
    "id": 1,
    "userId": 1,
    "videoId": 8380,
    "content": "Oh hi! Here is a short note you typed."
}
```

---

## Get Note by Video ID and User ID

```
GET /notes/user/video/{videoId}
```

Request Query

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`videoId`|number|yes|Id of a video.|

Example response:
```json
{
    "createdAt": "2018-11-30T15:13:18.000+0000",
    "updatedAt": "2018-11-30T15:13:18.000+0000",
    "id": 11,
    "userId": 58130500009,
    "videoId": 8081,
    "content": "Oh hi! Here is a short note you typed."
}
```

---