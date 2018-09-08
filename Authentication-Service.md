## Login
Make an authentication for the service

```
POST /login
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`studentId`|string|yes|The student ID that you want to loging in.|
|`password`|string|yes|The password that use to login with LDAP|

```sh
curl --data "studentId=58130500009&password=awesome_password" http://auth-service/login
```

Example response:
```json
{
    "token" : "_________JUST_A_TOKEN_________",
	"expiryDate" : "1536380205676"
}
```

---
## Refresh Token
Refresh your token for get a new token with new expiry date.

```
POST /refresh-token
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|No required|No required|No required|No required|

```sh
curl --header "Authorization: BEARER JUST_A_TOKEN" http://auth-service/refresh-token
```

Example response:
```json
{
    "token" : "_________JUST_A_TOKEN_________",
	"expiryDate" : "1536380205676"
}
```

---

## Logout
Logout from your authentication and remove you session in service.

```
POST /logout
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|No required|No required|No required|No required|

```sh
curl --header "Authorization: BEARER JUST_A_TOKEN" http://auth-service/logout
```

On success the HTTP status code is `200` and no JSON response is expected.

---

## Get Self User Data
Get your data with token.

```
GET /me
```

|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|No required|No required|No required|No required|

```sh
curl --header "Authorization: BEARER JUST_A_TOKEN" http://auth-service/me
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
