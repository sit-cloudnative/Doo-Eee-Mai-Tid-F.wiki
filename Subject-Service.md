## Get Subjects

Get all subjects by program's id.

```
GET /program/{program_id}/subjects
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
| `program_id`         | integer      | yes          | The unique ID of program   |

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
GET /subject/{subject_id}
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
| `subject_id` | integer      | yes          | The unique ID of subject   |

### Example response:
- status: 200
```json
{
"subject_id": 2,
"subject_name": "IT Fundamental",
"subject_code": "INT101",
"subject_description": ""
}
```