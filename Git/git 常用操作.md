# git 常用操作

1.创建裸库  
     git init --bare sample.git   
     裸创库没有工作区，只是为了共享，所以不让用户直接登录到服务器上去改工作区，并且服务器上的Git仓库通常都以.git结尾。  

2.更新文件  
     git pull         //更新本地库，并更新工作拷贝  
     git fetch        //更新本地库，但不更新工作拷贝  
     git checkout -m 版本号 文件/目录    //只更新指定文件或目录到工作拷贝中  

3.客户端保存密码  
　git config credential.helper store  

4.stash、reset --soft、cherry-pick、revert、reflog等更多操作参考[https://juejin.cn/post/7071780876501123085#heading-1](https://juejin.cn/post/7071780876501123085#heading-1)  