## Exercise
Using for get and send exercise foreach subject.


### **GET /exercises**


|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of exercises.|
|`name`|string|yes|The name of exercise.|
|`description`|string|yes|The description of exercise.|
|`courseId`|interger|yes|The unique ID of course that exercise belong|
|`materials`|array|yes|The material id of exercise.|
|`startDate`|date|yes|The exercise start date.|
|`endDate`|date|yes|The exercie turnin date.|

Example response:
```json
[
  {
    "id" : 1,
    "name" : "Wiki of cloud native",
    "description" : "yes ! belong to toppic.",
    "courseId": 12,
    "materials": [
      1231,
      12312,
    ],
    "startDate": "2018-04-23T18:25:43.511Z",
    "endDate": "2019-04-23T18:25:43.511Z"
  }
]
```

### **GET /exercises/:id**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of exercises.|
|`name`|string|yes|The name of exercise.|
|`description`|string|yes|The description of exercise.|
|`courseId`|interger|yes|The unique ID of course that exercise belong|
|`materials`|array|yes|The material id of exercise.|
|`startDate`|date|yes|The exercise start date.|
|`endDate`|date|yes|The exercie turnin date.|

Example response:
```json
{
  "id" : 1,
  "name" : "Wiki of cloud native",
  "description" : "yes ! belong to toppic.",
  "courseId": 12,
  "materials": [
    1231,
    12312,
  ],
  "startDate": "2018-04-23T18:25:43.511Z",
  "endDate": "2019-04-23T18:25:43.511Z"
}
```

### **GET /exercises/course/:id**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of exercises.|
|`name`|string|yes|The name of exercise.|
|`description`|string|yes|The description of exercise.|
|`courseId`|interger|yes|The unique ID of course that exercise belong|
|`materials`|array|yes|The material id of exercise.|
|`startDate`|date|yes|The exercise start date.|
|`endDate`|date|yes|The exercie turnin date.|

Example response:
```json
[
  {
    "id" : 1,
    "name" : "Wiki of cloud native",
    "description" : "yes ! belong to toppic.",
    "courseId": 12,
    "materials": [
      1231,
      12312,
    ],
    "startDate": "2018-04-23T18:25:43.511Z",
    "endDate": "2019-04-23T18:25:43.511Z"
  }
]
```

### **POST /exercises**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of exercises.|
|`name`|string|yes|The name of exercise.|
|`description`|string|yes|The description of exercise.|
|`courseId`|interger|yes|The unique ID of course that exercise belong|
|`materials`|array|yes|The material id of exercise.|
|`startDate`|date|yes|The exercise start date.|
|`endDate`|date|yes|The exercie turnin date.|

Example request:
```json
[
  {
    "id" : 1,
    "name" : "Wiki of cloud native",
    "description" : "yes ! belong to toppic.",
    "courseId": 12,
    "materials": [
      1231,
      12312,
    ],
    "startDate": "2018-04-23T18:25:43.511Z",
    "endDate": "2019-04-23T18:25:43.511Z"
  }
]
```

Example response:
```json
[
  {
    "id" : 1,
    "name" : "Wiki of cloud native",
    "description" : "yes ! belong to toppic.",
    "courseId": 12,
    "materials": [
      1231,
      12312,
    ],
    "startDate": "2018-04-23T18:25:43.511Z",
    "endDate": "2019-04-23T18:25:43.511Z"
  }
]
```

### **PUT /exercises/:id**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of exercises.|
|`name`|string|yes|The name of exercise.|
|`description`|string|yes|The description of exercise.|
|`courseId`|interger|yes|The unique ID of course that exercise belong|
|`materials`|array|yes|The material id of exercise.|
|`startDate`|date|yes|The exercise start date.|
|`endDate`|date|yes|The exercie turnin date.|

Example request:
```json
{
  "name" : "Wiki of cloud native topic",
  "endDate": "2020-04-23T18:25:43.511Z"
}
```

Example response:
```json
{
  "id" : 1,
  "name" : "Wiki of cloud native",
  "description" : "yes ! belong to toppic.",
  "courseId": 12,
  "materials": [
    1231,
    12312,
  ],
  "startDate": "2018-04-23T18:25:43.511Z",
  "endDate": "2020-04-23T18:25:43.511Z"
}
```

### **DELETE /exercises/:id**

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`id`|integer|yes|The unique ID of exercises.|
|`name`|string|yes|The name of exercise.|
|`description`|string|yes|The description of exercise.|
|`courseId`|interger|yes|The unique ID of course that exercise belong|
|`materials`|array|yes|The material id of exercise.|
|`startDate`|date|yes|The exercise start date.|
|`endDate`|date|yes|The exercie turnin date.|

Example request:
```
DELETE /exercises/1
```

Example response:
```json
{
  "id" : 1,
  "name" : "Wiki of cloud native",
  "description" : "yes ! belong to toppic.",
  "courseId": 12,
  "materials": [
    1231,
    12312,
  ],
  "startDate": "2018-04-23T18:25:43.511Z",
  "endDate": "2020-04-23T18:25:43.511Z"
}
```
