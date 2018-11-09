## Get Subjects

Get all subjects by program's id.

```
GET /program/{program_id}/subjects
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
| `id`         | integer      | yes          | The unique ID of program   |

### Example response:
- status: 200
```json
[
  {
    "subject_id": "2",
    "subject_name": "IT Fundamental",
    "subject_code": "INT101",
    "subject_description": ""
  }
]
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