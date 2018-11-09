|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of favorites record|
|`userId`|integer|yes|The unique ID of user|
|`courseId`|integer|yes|The unique ID of course|


## Post Favorite
Add a favorite subject class in this service.

```
POST /subject_favorites/{subject_id}/user/{user_id}
```

Example request body:
```json
{
    "id" : 1,
    "userId" : 1,
    "subjectId" : 22
}
```
Example response:
```json
{
    "id" : 1,
    "userId" : 1,
    "subjectId" : 22
}
```

## Get Favorites
Get all favorite subject class in this service.

```
GET /subject_favorites/user/{user_id}
```

Example response:
```json
[
  {
    "id" : 1,
    "userId" : 1,
    "subjectId" : 22
  },
  {
    "id" : 2,
    "userId" : 1,
    "subjectId" : 33
  },
]
```
