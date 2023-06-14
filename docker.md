> 一、Docker的背景历史
### 1.1 Docker的背景
```
DevOps: Develop开发 和 Operation运维 的环境不一致, 导致项目的部署上线十分困难

Docker的Logo就是很好的示例：docker服务本身就是类似一个集装箱（本地商店） 集装箱上有很多的箱子（镜像就是模板）---镜像实例化之后就是容器

Docker的version: CE版(community edition) EE版(Enterprise Edition)

Docker是一种容器技术，属于虚拟技术的一种;（虚拟技术体现在隔离性）

VM虚拟：虚拟粒度较大 将整个OS的kernel 和各种lib、硬件等都进行了打包封装

Docker：虚拟粒度小  不会打包kernel

优势： 占用资源小、允许速度快

Dock在内核中支持的2种决定性的技术： （1）通过namespace实现资源的隔离        （2）通过control group实现了资源的限制
```
### 1.2 docker架构
### 1.3 docker的帮助命令
```
（1）查看docker支持所有命令
     docker

（2）查看具体的命令帮助文档
     docker cmd --help             # 如：docker stats --help

（3）查看所有的容器
     docker ps -a
```
### 1.4 docker的容器命令
```
（1）【本地没有】获取镜像模板     # docker pull  ==镜像名称==

（2）启动容器并进入容器          # docker run -it 镜像名称 /bin/bash               // 通过镜像以命令行的模式启动并进入容器内容 -i 表示交互式操作 -t 以终端的方式

（3）启动已停止的容器            # docker start 容器ID                            // 先查看所有的容器

（4）后台运行容器               # docker run -itd --name 容器名称 镜像名称 /bin/bash // 通过镜像名称 以命令行且后台运行的方式 启动一个容器     

（5）停止重启容器               # 停止容器 docker stop 容器ID 

                               # 重启容器 docker restart 容器ID

（6）进入容器、退出容器（仅仅是退出容器交互终端，不会影响容器的运行）   
                              # 进入容器 docker attach 容器ID 
                 
                              # 退出容器 docker exec -it 容器ID /bin/bash

（7）导入、导出容器           
                            # 导出 docker export 容器ID > 自定义名称.tar

                            # 导入（1） docker import   URL/exampleimg.tgz mydir/imagerepo      
                              导入（2） cat docker/ubuntu.tar | docker import -test/ubuntu:v1 

（8）删除容器                #  docker rm -rf 容器ID
```
<hr/>

### 1.5 docker本地镜像命令
```
(1) 查看本地主机上所有的docker镜像      # docker images [ls]
 
    REPOSITORY：表示镜像的仓库源               // 同一个仓库源 可以对应多个tag 如Ubuntu仓库源 有多个版本 

    TAG：镜像的标签                           // REPOSITORY + TAG 定义唯一的镜像

    IMAGE ID：镜像ID

    CREATED：镜像创建时间

    SIZE：镜像大小

如 docker run -it ubuntu:14.04 /bin/bash     // ubuntu:14.04 可表示唯一的镜像源 通过唯一的镜像源以命令行的方式启动容器

（2） 从远程仓库拉去某镜像源               # docker pull ubuntu:13.04

（3） 从远程仓库查看某镜像源               # docker search http          // 模糊查询

    NAME: 镜像仓库源的名称

    DESCRIPTION: 镜像的描述

    OFFICIAL: 是否 docker 官方发布

    stars: 类似 Github 里面的 star，表示点赞、喜欢的意思。

    AUTOMATED: 自动构建。

（4）删除镜像                             # dock rmi 镜像名称

（5）创建镜像

           （a）本地自己创建的镜像中更新镜像，获取新的镜像，并提交该镜像【从远程仓库的镜像无法满足情况下】

           （b）dockerfile文件来创建一个新的镜像

（5）更新镜像
            (I) 通过镜像文件进入容器内部                 docker run -it 镜像名称 /bin/bash

            (II) 对容器内部进行修改，更新、修改等操作

            (III) 退出容器 exit

            (IV) 对更改的容器进行提交成为新的镜像        docker commit -m = "镜像描述信息" -a = "镜像作者"  被提交容器ID 新的镜像名称

（6）设置镜像标签                         # docker tag 镜像ID 【用户名称/】Repo:Tag

（7）构建镜像----着重以dockfile构建

            （I）查看dockfile            # cat Dockfile

            （II）docker build -t 镜像名称 构建镜像目录

            （III）通过新镜像文件创建容器  # docker run -it 新的镜像名称 /bin/bash
```
<hr/>

### 1.6 远程仓库管理
```
（1）远程仓库的登录                  docker login

（2）远程仓库的退出登录              docker logout

（3）远程仓库的搜索镜像              docker search 镜像名称

（4）远程仓库的拉取镜像              docker pull 镜像名称

（5）推送本地镜像到远程仓库          docker push 用户名/镜像名称

## 远程仓库的注册
    https://hub.docker.com         # 注册账户

## 镜像加速器
    科大镜像：https://docker.mirrors.ustc.edu.cn/
    网易：https://hub-mirror.c.163.com/
    阿里云：https://<你的ID>.mirror.aliyuncs.com
    七牛云加速器：https://reg-mirror.qiniu.com
```
# 二、 Docker的高级部分
## 2.1 容器联网、容器与容器互联

## 2.2 DockFile

## 2.3 Docker工具之 Docker Compose

## 2.4 Docker工具之 Docker Machine

## 2.5 Docker工具之 Docker Swarm