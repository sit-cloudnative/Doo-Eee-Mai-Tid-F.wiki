## Table of Contents
* [GET /video_histories](#get*video_histories)
* [GET /video_histories/{id}](#get*video_historiesid)
* [POST /video_histories](#post*video_histories)
* [PUT /video_histories/{id}](#put*video_historiesid)
* [DELETE /video_histories/{id}](#delete*video_historiesid)
* [GET /videos_histories/users/{user_id}](#get*videos_historiesusersuser_id)
* [GET /videos_histories/videos/{video_id}](#get-videos_historiesvideosvideo_id)
___


## GET /video_histories

List all video history.

===
### Example response

* Status: 200
* Content-Type: "application/json"

```json
[
  {
    "id": 1,
    "user_id": 1,
    "video_id": 2,
    "timestamp": 120
  }
]
```

## GET /video_histories/{id}

Get video history by id

===
### Example response

* Status: 200
* Content-Type: "application/json"

```json
{
  "id": 1,
  "user_id": 1,
  "video_id": 2,
  "timestamp": 120
}
```

## POST /video_histories

Create a new video history.

* Content-Type: "application/json"
* Accept: "application/json"

```json
{
  "user_id": 1,
  "video_id": 2,
  "timestamp": 120
}
```
===
### Example response

* Status: 201
* Content-Type: "application/json"
```json
{
  "id": 1,
  "user_id": 1,
  "video_id": 2,
  "timestamp": 120
}
```

## PUT /video_histories/{id}

Update video history data by id

* Content-Type: "application/json"
* Accept: "application/json"

```json
{
  "user_id": 1,
  "video_id": 2,
  "timestamp": 300
}
```
===
### Example response

* Status: 200
* Content-Type: "application/json"

```json
{
  "id": 1,
  "user_id": 1,
  "video_id": 2,
  "timestamp": 300
}
```

## DELETE /video_histories/{id}

Delete video history by using id

===
### Example response

* Status: 200
* Content-Type: "application/json"

```json
{}
```

## GET /videos_histories/users/{user_id}

Retrieved video history by using user's id

===
### Example response

* Status: 200
* Content-Type: "application/json"

```json
{
  "id": 1,
  "user_id": 1,
  "video_id": 2,
  "timestamp": 300
}
```

## GET /videos_histories/videos/{video_id}

Retrieved video history by using video's id

===
### Example response

* Status: 200
* Content-Type: "application/json"

```json
{
  "id": 1,
  "user_id": 1,
  "video_id": 2,
  "timestamp": 300
}
```