# Favorites Services

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of favorites record|
|`userId`|integer|yes|The unique ID of user|
|`courseId`|integer|yes|The unique ID of course|


## Post Favorites
Add favorites class in this service.

```
POST /favorites
```

Example request body:
```json
{
    "id" : 1,
    "userId" : 1,
    "courseId" : 22
}
```
Example response:
```json
{
    "id" : 1,
    "userId" : 1,
    "courseId" : 22
}
```

## Get Favorites
Get all favorites class in this service.

```
GET /favorites
```

Example response:
```json
[
  {
    "id" : 1,
    "userId" : 1,
    "courseId" : 22
  },
  {
    "id" : 2,
    "userId" : 1,
    "courseId" : 33
  },
]
```

## Delete Favorites
Delete favorites class in this service.
```
DELETE /favorites/{favoriteId}
```
Example response:
```json
{
    "id" : 1,
    "userId" : 1,
    "courseId" : 22
}
```