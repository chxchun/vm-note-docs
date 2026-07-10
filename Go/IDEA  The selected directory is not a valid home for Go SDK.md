# IDEA  The selected directory is not a valid home for Go SDK

IDEA设置GOROOT时报 The selected directory is not a valid home for Go SDK  
解决：  
文件${GOPATH}\src\runtime\internal\sys\zversion.go添加 const TheVersion = `go{version}`  
GOPATH为go安装的目录，version为当前版本，如当前版本为1.18.4，zversion.go修改后文件如下：  
![1676452712788.jpg](../static/uploads/2023-02-15-cfma7gtql1nuk5jq89ig.jpg)  