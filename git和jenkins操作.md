## Git命令操作
1. 生成ssh key命令：ssh-keygen -t rsa -C huangshayang@supeq.com（自己的邮箱地址），然后在github的Settings里添加，密钥在C盘，user，XXX，.ssh目录里，id_rsa.pub文件
2. 创建本地库，在文件夹里，输入命令：git init
3. 添加文件命令：git add XXX（文件名包括后缀）     git add .为添加所有改动的文件
4. 提交命令:git commit -m “XXX”（注释）
5. 查看修改的状态命令：git status
6. 链接远程的仓库地址：git remote add orgin XXXXXXXXXXXX（为仓库地址），在添加的时候可能会出现fatal: remote origin already exists.的报错，先输入git remote rm origin，再输入git remote add orgin XXXXXXXXXX
7. 创建了仓库后，默认是主分支，要创建其它分支，命令：git branch XXX（分支名），然后再切换到新建的分支git checkout XXX（分支名），这两个命令可以写成一个git checkout -b dev
8. 删除分支命令：git branch -d XXX（分支名）
9. 提交命令后，要push到远程库，输入命令：git push orgin XXX（分支名），但是在push的时候可能会有错误，error:failed to push som refs to .......，需要先git pull origin XXX（分支名），再输入git push origin XXX（分支名），在pull的时候也有可能出现fatal: refusing to merge unrelated histories错误，需要在后面加上--allow-unrelated-histories

以上，为测试常用的一些git命令操作



## 集成到jenkins里
1. 添加Git Plugin插件，在Global Config user.name Value和Global Config user.email Value填写用户名和邮箱
2. 在项目的配置里，添加Git的源码管理
 
URL填写仓库的地址，下面的验证，可以选择用户名和密码登录的验证
 
用户名和密码为登录仓库的用户名和密码
然后填写分支的名字，这个为你要拉取的仓库的分支名字
 

以上，代码拉取后，一般会放在自己本地的C:\Users\用户\.jenkins\workspace下面
