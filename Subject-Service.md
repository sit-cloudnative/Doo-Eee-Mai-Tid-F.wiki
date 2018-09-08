## Create Subject

Create new subjects to the service.

```
POST v1/subjects
```
|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`name`|string|yes|The name of the subject|

Example response:
```json
{
  "code": 200,
  "message": "create successful",
  "subject": {
      "id" : 1,
      "name" : "INT XXX - Cloud Native",
      "created_at": "2014-05-07T16:22:48-04:00",
      "updated_at": "2014-05-07T16:22:48-04:00"
   }
}

```

## Get Subjects

Get all subjects in this service.

```
GET v1/subjects
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of user|
|`name`|string|yes|The user first and last name|

Example response:
```json
{
  "subjects": [
    {
      "id" : 1,
      "name" : "INT XXX - Cloud Native",
      "videos": [{ ... }],
      "materials": [{ ... }],
      "created_at": "2014-05-07T16:22:48-04:00",
      "updated_at": "2014-05-07T16:22:48-04:00"
    },
    {
      "id" : 2,
      "name" : "INT XXX - Cloud Native 2",
      "videos": [{ ... }],
      "materials": [{ ... }],
      "created_at": "2014-05-07T16:22:48-04:00",
      "updated_at": "2014-05-07T16:22:48-04:00"
    }
  ]
}

```
## Get One Subject
Get subject by id.

```
GET v1/subjects/:id
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of subject|

Example response:
```json
{
  "subject": {
      "id" : 1,
      "name" : "INT XXX - Cloud Native",
      "videos": [{ ... }],
      "materials": [{ ... }],
      "created_at": "2014-05-07T16:22:48-04:00",
      "updated_at": "2014-05-07T16:22:48-04:00"
   }
}

```

## Update Subject

Update old subjects in the service.

```
PUT v1/subjects/:id
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of subject|
|`name`|string|yes|The name of the subject|

Example response:
```json
{
  "code": 200,
  "message": "update successful",
  "subject": {
      "id" : 1,
      "name" : "INT XXX - New Class",
      "created_at": "2014-05-07T16:22:48-04:00",
      "updated_at": "2014-05-07T16:22:48-04:00"
    }
}

```

## Delete Subject

Delete old subjects in the service.

```
DELETE v1/subjects/:id
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of subject|

Example response:
```json
{
  "code": 200,
  "message": "delete successful",
}

```