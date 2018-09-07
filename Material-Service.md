Material service use for keeping a file of each course

***
# API for Material Service in route /material
## Get `/material/:courseId`
output should be
`
{
 courseName: 'CloudNative Application'
 materials: [{fileName: '001_hello_cloud_native.pdf',active:0},{fileName: '002_introduction_cloud_native.pdf',active:1}]
}
`
