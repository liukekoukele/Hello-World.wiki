### 1. 安装git服务
   在系统命令行输入:git 验证系统是否安装git  如果没有可以使用`sudo apt-get install git`安装或者下载最新的git源码安装[[下载]](https://git-scm.com/download)

### 2. 创建用户管理git
```
  $ groupadd git
  $ useradd git -g git
  //给git创建密码
  $ sudo passwd git 
```
### 3. 创建证书登录
收集所有需要登录的用户的公钥，公钥位于id_rsa.pub文件中，把我们的公钥导入到/home/username/.ssh/authorized_keys文件里，一行一个。
```
$ cd /home/git/
$ mkdir .ssh
$ chmod 755 .ssh
$ touch .ssh/authorized_keys
$ chmod 644 .ssh/authorized_keys
``` 
如果子服务端的公钥没有包含在服务端的authorized_keys中，子端的git clone请求将被拒绝


子端生成公钥的方法：
使用命令：`ssh-keygen`  然后在username/.ssh/id_dsa.pub文件可以查看，将其复制到服务器端的authorized_keys中即可

### 4. 初始化git仓库
首先我们选定一个目录作为Git仓库，假定是/home/gitrepo/runoob.git，在/home/gitrepo目录下输入命令：
```
$ cd /home
$ mkdir gitrepo
$ chown git:git gitrepo/
$ cd gitrepo

$ git init --bare runoob.git
Initialized empty Git repository in /home/gitrepo/runoob.git/
```
以上命令Git创建一个空仓库，服务器上的Git仓库通常都以.git结尾。然后，把仓库所属用户改为git：
`$ chown -R git:git runoob.git`

### 5. 在子服务端克隆仓库

```
$ git clone git@your server IP:/home/gitrepo/runoob.git
Cloning into 'runoob'...
warning: You appear to have cloned an empty repository.
Checking connectivity... done.
```

## 可能出现的问题：
1.  克隆失败：

可能原因1：可能是子端的公钥在服务器端不对，检查一下。

可能原因2：试一下ssh能不能登录到服务器端，如果不能，重新百度配一下.