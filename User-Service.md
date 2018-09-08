## Get Users
Get all users in this service.

```
GET /users
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of user|
|`studentId`|string|yes|the KMUTT Student ID|
|`fullName`|string|yes|The user first and last name|
|`faculty`|string|yes| The faculty of user|
|`major`|string|yes|The major in the faculty of user|

```sh
curl --header "Authorization: BEARER JUST_A_TOKEN" http://user-service/users
```

Example response:
```json
[
  {
    "id" : 1,
    "studentId" : "58130500009",
    "fullName" : "Kanisorn Sutham",
    "faculty" : "Information Technology",
    "major" : "Information Technology",
  },
  {
    "id" : 2,
    "studentId" : "58130500999",
    "fullName" : "JUSTA GIRL",
    "faculty" : "Information Technology",
    "major" : "Information Technology",
  }
]
```

---
## Get User
Get the user from this service.

```
GET /users/:id
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of user|
|`studentId`|string|yes|the KMUTT Student ID|
|`fullName`|string|yes|The user first and last name|
|`faculty`|string|yes| The faculty of user|
|`major`|string|yes|The major in the faculty of user|

```sh
curl --header "Authorization: BEARER JUST_A_TOKEN" http://user-service/users/1
```

Example response:
```json
{
    "id" : 1,
    "studentId" : "58130500009",
    "fullName" : "Kanisorn Sutham",
    "faculty" : "Information Technology",
    "major" : "Information Technology",
}
```

---
## Create User
Create the user from this service.

```
POST /users/
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`studentId`|string|yes|the KMUTT Student ID|
|`fullName`|string|yes|The user first and last name|
|`faculty`|string|yes| The faculty of user|
|`major`|string|yes|The major in the faculty of user|

```sh
curl --body "studentId=58130500009&fullName=Kanisorn Sutham&faculty=Information Technology&major=Information Technology" --header "Authorization: BEARER JUST_A_TOKEN" http://user-service/users/1
```

Example response:
```json
{
    "id" : 1,
    "studentId" : "58130500009",
    "fullName" : "Kanisorn Sutham",
    "faculty" : "Information Technology",
    "major" : "Information Technology",
}
```
On success the HTTP status code is `201` too.

---
## Update User
Update data of the user from this service.

```
PATCH /users/:id
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of user|
|`studentId`|string|no|the KMUTT Student ID|
|`fullName`|string|no|The user first and last name|
|`faculty`|string|no| The faculty of user|
|`major`|string|no|The major in the faculty of user|

```sh
curl --request PATCH --body "fullName=Just a name" --header "Authorization: BEARER JUST_A_TOKEN" http://user-service/users/1
```

Example response:
```json
{
    "id" : 1,
    "studentId" : "58130500009",
    "fullName" : "Just a name",
    "faculty" : "Information Technology",
    "major" : "Information Technology",
}
```

---
## Delete User
Delete the user from this service.

```
DELETE /users/:id
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of user|

```sh
curl --request DELETE --header "Authorization: BEARER JUST_A_TOKEN" http://user-service/users/1
```

On success the HTTP status code is `204` and no JSON response is expected.