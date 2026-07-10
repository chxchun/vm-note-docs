# 不小心win10启用hyper-v了，导致启动Vbox失败（VERR_NEM_VM_CREATE_FAILED）

解决方法就是关掉hyper-v服务，关闭方法：  
1、控制面板-》程序与功能-》启用或关闭Windows功能，去掉Hyper-V勾选，确定。  
![image.png](../static/uploads/2022-10-27-cdcvmj5ql1nr5c41qq00.png)  
2、管理员身份运行Window PowerShell，执行命令：bcdedit /set hypervisorlaunchtype off，最后重启电脑。  
![image.png](../static/uploads/2022-10-27-cdcvmplql1nr5c41qq0g.png)  