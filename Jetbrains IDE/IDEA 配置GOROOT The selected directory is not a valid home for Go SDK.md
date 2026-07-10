# IDEA 配置GOROOT The selected directory is not a valid home for Go SDK

**解决方法（go version=1.18.4）：**  
找到文件 ${GOROOT}/src/runtime/internal/sys/zversion.go，${GOROOT}为go安装目录  
在文件添加    
const TheVersion = `go1.18.4`  
参考链接[https://stackoverflow.com/questions/19108421/the-selected-directory-is-not-a-valid-home-for-go-sdk](https://stackoverflow.com/questions/19108421/the-selected-directory-is-not-a-valid-home-for-go-sdk)  