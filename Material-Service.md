Material service use for keeping a file of each course

***
# API for Material Service in route /materials
## [Get] Get material in course by courseId `/subjects/:subjectId/materials`

```
Header
Authorization: Bearer {token}
```

output should be
```json
[
 {
   "fileName": "20181106-220108-001_hello_cloud_native.pdf",
   "subjectId": 1,
   "path": "https://storage.cloudnative.pupu.life/minio/wow/20181106-220108-001_hello_cloud_native.pdf",
   "isActive": 1,
   "uploadedBy": 1
 },
 {
   "fileName": "20181106-224408-002_hello_cloud_native2.pdf",
   "subjectId": 1,
   "path": "https://storage.cloudnative.pupu.life/minio/wow/20181106-224408-002_hello_cloud_native2.pdf",
   "isActive": 1,
   "uploadedBy": 1
 }
]
```
## [Get] Get all materials `/materials`
output should be

```
Header
Authorization: Bearer {token}
```

```json
[
 {
   "fileName": "20181106-220108-001_hello_cloud_native.pdf",
   "subjectId": 1,
   "path": "https://storage.cloudnative.pupu.life/minio/wow/20181106-220108-001_hello_cloud_native.pdf",
   "isActive": 1,
   "uploadedBy": 1
 },
 {
   "fileName": "20181109-111111-001_hello_SoftwareProcess.pdf",
   "subjectId": 2,
   "path": "https://storage.cloudnative.pupu.life/minio/wow/20181109-111111-001_hello_SoftwareProcess.pdf",
   "isActive": 1,
   "uploadedBy": 1
 }
]
```
## [Post] Create new material `/subjects/:subjectId/materials`
input should has
1.File
2.isActive (boolean)

output should be `status 201`

```
Header
Authorization: Bearer {token}
```


```json
{
   "fileName": "20181106-220108-001_hello_cloud_native.pdf",
   "subjectId": 1,
   "path": "https://storage.cloudnative.pupu.life/minio/wow/20181106-220108-001_hello_cloud_native.pdf",
   "isActive": 1,
   "uploadedBy": 1
}
```
## [DELETE] Delete material by materialId `/materials/:fileName`
output should be `status 204`