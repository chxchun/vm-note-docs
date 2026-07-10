# windows 切换php默认执行版本脚本

windows下，由于项目需要手动下载安装了多个php版本，为了方便切换版本使用powershell脚本通过更改环境变量切换默认版本。  

**一、系统安装版本与目录如下**  
E:\php-7.2.34、E:\php-7.4.32、E:\php-8.2.14  

二、脚本实现及步骤  
1、创建powershell脚本switch-php.ps1，内容如下  

```powershell
# switch-php.ps1
# 更改环境变量切换php默认执行版本，如果报错则先执行Set-ExecutionPolicy RemoteSigned -Scope CurrentUser 来允许运行本地脚本
param([string]$Version)

$phpPaths = @{
    "72" = "E:\php-7.2.34"
    "74" = "E:\php-7.4.32"
    "82" = "E:\php-8.2.14"
}

if (-not $Version -or $Version -eq "list") {
    Write-Host "Usage: .\switch-php.ps1 [72|74|82]" -ForegroundColor Yellow
    php --version
    return
}

$targetPath = $phpPaths[$Version]
if (-not $targetPath) { Write-Host "Invalid version!" -ForegroundColor Red; return }

# 获取当前用户PATH并移除所有PHP路径
$currentUserPath = [Environment]::GetEnvironmentVariable("Path", "User")
foreach ($path in $phpPaths.Values) {
    $currentUserPath = $currentUserPath -replace [regex]::Escape($path + ";"), ""
    $currentUserPath = $currentUserPath -replace [regex]::Escape($path), ""
}

# 构建新PATH，将目标版本置于最前
$newUserPath = "$targetPath;" + $currentUserPath.TrimStart(';')

# 持久化到注册表 (永久生效)
[Environment]::SetEnvironmentVariable("Path", $newUserPath, "User")

# 刷新当前PowerShell会话的PATH
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [Environment]::GetEnvironmentVariable("Path", "User")

Write-Host "Switched to PHP $Version" -ForegroundColor Green
php --version

```

2、将保存该脚本的文件配置到环境变量中  
![image.png](../static/uploads/2026-05-31-d8e3lb222biplvv95mmg.png)  

3、执行  
切换到php8.2:  
switch-php.ps1 82  
![image.png](../static/uploads/2026-05-31-d8e3pna22biplvv95mn0.png)  
*注意：如果执行不成功需执行Set-ExecutionPolicy RemoteSigned -Scope CurrentUser 来允许运行本地脚本*  

4、其他已打开的powershell窗口如果也需要不关闭并更新默认版本可执行以下脚本刷新刷新当前PowerShell会话的PATH  

```powershell
# refresh-env.ps1
# 刷新当前PowerShell会话的PATH
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [Environment]::GetEnvironmentVariable("Path", "User")

Write-Host "refrsh env sucess" -ForegroundColor Green

```
