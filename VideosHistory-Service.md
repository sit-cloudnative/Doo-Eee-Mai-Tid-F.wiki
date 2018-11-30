## Table of Contents
* [GET /users/video-history](#get*video_histories)
* [POST /users/video-history](#post*video_histories)
* [DELETE /users/video-history](#delete*video_historiesid)
___


## GET /users/video-history

List all user video history.

### Example response

* Status: 200
* Content-Type: "application/json"

```json
[
  {
    "user_id": 1,
    "video_id": 2
  },
  {
    "user_id": 1,
    "video_id": 3
  }
]
```

## POST /users/video-history

Create a user video history.

* Content-Type: "application/json"
* Accept: "application/json"

```json
{
  "user_id": 1,
  "video_id": 2,
}
```

### Example response

* Status: 201
* Content-Type: "application/json"
```json
{
  "user_id": 1,
  "video_id": 2,
}
```

## DELETE /users/video-history

Delete video history by using id

### Example response

* Status: 204
* Content-Type: "application/json"

```json
{
  "user_id": 1,
  "video_id": 2,
}
```