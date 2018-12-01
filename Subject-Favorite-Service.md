|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of favorites record|
|`userId`|integer|yes|The unique ID of user|
|`courseId`|integer|yes|The unique ID of course|


## Post Subject Favorite
Add a favorite subject class in this service.

```
POST /subject_favorites/{subject_id}/user/{user_id}
```

```
**Header**
Authorization: Bearer {token}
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

## Get Subject Favorite
Get all favorite subject class in this service.


```
GET /user/{user_id}/subject_favorites
```

```
**Header**
Authorization: Bearer {token}
```

Example response:
```json
[
    {
        "subject_Id": 100,
        "subject_Name": "Electronic Business Technology",
        "subject_Code": "BIS602",
        "subject_Description": "Laying the technological foundations for conducting commercial activities through electronic means, the business aspect of electronic business, the e-business models and online monetary transactions, the skills required for implementing a selected system solution, wireless technology, the use of markup, host, scripting languages, server based computing, outsourcing and application service provision."
    },
    {
        "subject_Id": 2,
        "subject_Name": "IT Fundamental",
        "subject_Code": "INT101",
        "subject_Description": ""
    }
]
```
