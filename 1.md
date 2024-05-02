# linux
## 创建linux子系统

> 提前准备

**开启linux子系统**

![开启linux子系统](https://github.com/suchang001/-/assets/168727219/fdcec51c-3f9d-4ee1-88b7-a873f64de04a)

**开启虚拟机**

以管理员模式运行powershell运行：

dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

**重启计算机**

**下载内核更新包**

[适用于 x64 计算机的 WSL2 Linux 内核更新包](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

**设置wsl默认版本：**

以管理员模式运行powershell运行：

wsl --set-default-version 2

> 下载安装ununtu>

> 设置用户

**设置密码：** sudo password root（用户名）

**创建用户：** sudo /home/用户名 -m 用户名

**普通用户提权：** su

> 安装gcc g++

**检查系统版本：** sb_release -a

**备份源文件：** sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak

**更改源文件：** sudo nano /etc/apt/sources.list

**更新apt-get：** apt-get update

**安装gcc/g++：** apt-get install gcc g++

> 安装sshd服务

**安装开源的ssh服务：** sudo apt install openssh-server

**安装客户端程序：** sudo apt install openssh-client

> 修改sshd_config配置文件

**利用everything搜索etc\ssh\sshd_config修改配置文件sshd_config**

**或者在linux控制台：**

vim /etc/ssh/sshd_config 进行修改

**修改项：**

LoginGraceTime 2m

PermitRootLogin yes

PubkeyAuthentication yes

PasswordAuthentication yes

ChallengeResponseAuthentication no

UsePAM yes

X11Forwarding yes

PrintMotd no

AcceptEnv LANG LC_*

Subsystem sftp /usr/lib/openssh/sftp-server

> 设置sshd开机启动服务

在C:\Users\51962\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup目录下创建bat文件，其内容如下：

C:\Windows\System32\bash.exe -c "sudo service ssh start"

***
