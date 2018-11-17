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
curl --data "studentId=59130500049&password=94000503195" http://auth-service/login
```

Example response:
```json
{
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1OTEzMDUwMDA0OSJ9.dZrBSLY-aCnaH4NyP8yH4XGtd0M5V0GNfWckLO3tvUQ",
    "expiryDate" : 1536380205676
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
curl --header "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1OTEzMDUwMDA0OSJ9.dZrBSLY-aCnaH4NyP8yH4XGtd0M5V0GNfWckLO3tvUQ" http://auth-service/refresh-token
```

Example response:
```json
{
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1OTEzMDUwMDA0OSJ9.dZrBSLY-aCnaH4NyP8yH4XGtd0M5V0GNfWckLO3tvUQ",
    "expiryDate" : 1536380205676
}
```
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
    "id" : "59130500049",
    "fullName" : "Pureewat Kaewpoy",
    "faculty" : "SIT",
    "major" : "IT",
    "year": 3
}
```

---
