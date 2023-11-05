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

原本的服务上线流程： 开发环境（code + 项目环境【自定义配置、各种三方库、依赖包】）-------> 测试环境（测试）------->线上环境

现在服务上线流程： 该项目的所需要的一切打包为镜像-------->测试环境（镜像）------->线上环境（镜像）
```
### 1.2 docker架构
```
基于golang的语言开发，本质就是一个docker服务；

docker本质是通过HTTP请求访问server端进行操作，详情用docker info来查看
```
### 1.3 docker的帮助命令
```
（1）查看docker支持所有命令
     docker

（2）查看具体的命令帮助文档
     docker cmd --help             # 如：docker stats --help

（3）查看所有的容器
     docker ps -a                  # docker ps -l （查看最后一次运行的容器）

（4）官方帮助文档 可以查看命令用法、各种工具用法
     https://docs.docker.com/reference/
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
                              # 进入容器 docker attach 容器ID                              进入容器正在执行的终端 不会启动新进程
                 
                              # 进入容器 docker exec -it 容器ID /bin/bash                  进入容器开启新的终端 （常用）
                           
                              # 优雅退出容器 Ctrl + P + Q               

（7）导入、导出容器           
                            # 导出 docker export 容器ID > 自定义名称.tar

                            # 导入（1） docker import   URL/exampleimg.tgz mydir/imagerepo      
                              导入（2） cat docker/ubuntu.tar | docker import -test/ubuntu:v1 

（8）删除容器                #  docker rm -rf 容器ID                             删除所有容器 docker rm -f $(docker ps -aq)


（9）将容器内部的文件cp到本地主机    docker cp 容器ID:容器内文件路径  本地主机的目标路径

docker run [可选参数] 镜像名称

--name == "自定义容器名称"         # 自定义镜像名称用来区分运行容器的名称 tomcat1 tomcat2 ...
-d                                # 后台运行容器
-it                               # 交互式方式运行容器并进入容器内部
-p                                # 指定容器的端口
                                  # (1) -p IP:主机端口:容器端口
                                  # (2) -p 主机端口:容器端口
                                  # (3) -p 容器端口
-P                                # 随机指定容器的端口

docker ps                         # 列出当前正在运行的容器
docker ps -a                      # 列出当前正在运行的容器 + 运行过的历史容器
docker ps -数字                   # 列出最近运行几个容器
docker ps -q                      # 只列出容器ID

(10) 获取容器日志
sudo docker logs 容器名           # 获取容器的最后几条日志  sudo docker -f 容器名 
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

     删除所有镜像                         sudo docker rmi $(docker images | grep none | awk '{print $3}' | sort -r)

     删除为none的镜像                     sudo docker images --no-trunc| grep none | awk '{print $3}' | xargs -r docker rmi

（5）创建镜像

           （a）本地自己创建的镜像中更新镜像，获取新的镜像，并提交该镜像【从远程仓库的镜像无法满足情况下】

           （b）dockerfile文件来创建一个新的镜像

（5）更新镜像
            (I) 通过镜像文件进入容器内部                 docker run -it 镜像名称 /bin/bash

            (II) 对容器内部进行修改，更新、修改等操作

            (III) 退出容器 exit

            (IV) 对更改的容器进行提交成为新的镜像        docker commit -m = "镜像描述信息" -a = "镜像作者"  被提交容器ID 新的镜像名称

 (6) 保存镜像 然后加载新的镜像

   sudo docker save 镜像名 > /home/新镜像名.tar

   sudo docker load < /home/自定义镜像

（7）设置镜像标签                         # docker tag 镜像ID 【用户名称/】Repo:Tag

（8）构建镜像----着重以dockfile构建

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
### 1.7 docker查看日志、元数据、容器内部进程
```
(1) 查看运行容器日志
    docker -tf --tail 数字 容器ID                 # -tf 显示日志  --tail 10 显示最近10条日志

(2) 查看容器的内部进程
    docker top  容器ID

(3) 查看容器的元数据                              *************很重要******************
    docker inspect 容器ID
```
# 二、 Docker的高级部分
## 2.1 容器联网、容器与容器互联
### 2.1.1 容器互联的前言
```
容器联网、容器互联的意义：一个容器可以使用另一个或多个其它容器提供的功能，这样可以构成一个微服务；
                        且功能最小化的隔离（容器就是一个个很小模子、容器联网组成一个模具）

主机访问容器手段： 通过网络端口来访问在docker服务内的容器（Port）

指定docker服务内的容器的端口： （1） -P 容器内部端口随机映射到主机端口  【容器端口map 随机 主机端口】    

                              （2） -p 容器内部端口映射到指定主机端口  【容器端口map 指定 主机端口】

（1）端口指定：    docker run -d -p 6000:5000 training/webapp python app.py                【主机上该服务的端口为5000，默认协议TCP】

（2）IP+端口：     docker run -d -p 127.0.0.1:6000:5000 training/webapp python app.py

（3）IP+端口+协议：docker run -d -p 127.0.0.1:6000:5000/udp training/webapp python app.py


查看特定端口的绑定： docker port adoring_stonebraker 5000       
```
### 2.1.2 容器互联的手段
```
容器互联的手段： (1) 端口映射--主机和容器通信  （2）网络---容器和容器通信

容器互联： A容器、B容器共享连接信息； 连接会创建一个【父子关系】，【父容器】可以看到【子容器】信息

容器命名： docker run -d -P --name runoob training/webapp python app.py       （--name给容器重命名）

          docker ps -l (查看容器名称等信息)
-----------------------------------------------------------------------------------------------------
（1）创建一个新的docker网络                    docker network create -d bridge test-net      【-d指定网络类型 bridge、overlay】

（2）运行一个容器连接到新建的名称为test-net     docker run -itd --name test1 --network test-net ubuntu /bin/bash 【容器名称test1】

     运行另一个容器连接到新建的名称为test-net   docker run -itd --name test2 --network test-net ubuntu /bin/bash 【容器名称test2】

（3）验证两个容器网络互通 【test1】ping【test2】的IP即可
```
### 2.1.3 单个容器和所有容器的DNS设置
```
======设置所有容器的DNS
(1) 设置所有容器的DNS  vim /etc/docker/daemon.json 增加如下字符

{
  "dns" : [
    "114.114.114.114",
    "8.8.8.8"
  ]
}
(2) 重启docker服务 service docker restart  

(3) 验证DNS是否设置成功   docker run -it --rm  ubuntu  cat etc/resolv.conf                 

======设置单个容器的DNS
docker run -it --rm -h host_ubuntu  --dns=114.114.114.114 --dns-search=test.com ubuntu

--rm：容器退出时自动清理容器内部的文件系统。

-h HOSTNAME 或者 --hostname=HOSTNAME： 设定容器的主机名，它会被写到容器内的 /etc/hostname 和 /etc/hosts。

--dns=IP_ADDRESS： 添加 DNS 服务器到容器的 /etc/resolv.conf 中，让容器用这个服务器来解析所有不在 /etc/hosts 中的主机名。

--dns-search=DOMAIN： 设定容器的搜索域，当设定搜索域为 .example.com 时，在搜索一个名为 host 的主机时，DNS 不仅搜索 host，还会搜索 host.example.com。
```
## 2.2 DockFile

## 2.3 Docker工具之 Docker Compose

## 2.4 Docker工具之 Docker Machine

## 2.5 Docker工具之 Docker Swarm

## 2.6 Docker工具总结
```
Docker Machine: 是官方编排项目之一，主要是为了实现多个平台上都能配置Docker环境（基于Go语言实现）--------实现了各个平台都可以安装docker

                此工具使得用户可以在任意主机上运行Docker容器；

Docker Compose：基于单机部署，用来定义和运行一个或多个容器的应用工具、或实现容器互联; 该工具可简化容器镜像、建立容器的运行（Python开发）------

                通过YAML文件定义多个容器之间的更新（执行顺序、依赖关系通过links标记指定）

                Compose：（1）服务----就是一个应用容器，但此应用容器可以包括若干个运行相同的镜像实例
           
                         （2）项目----由多个关联的应用容器构成完整业务单元; (YAML就是描述一个完整的项目由哪些服务构成)

Docker Swarm：容器集群管理、编排工具，目前最成熟的容器集群编排工具为Google开源的（K8s）

              Swarm内置kv存储功能、容错能力、去中心化设计、内置服务发现、负载均衡、路由网络、动态伸缩、滚动更新、安全传输等

              Swarm提供的API: (1) 标准Docker API;                    可以部署Jenkins、Compose、Dokku等
                              (2) 集群管理的 API;                    用于管理集群中节点

              Swarm中的任务： 是最小的调度单位，即某一个单独的容器

              Swarm中的服务： 一组任务集合，服务定义了任务熟悉

              服务模式：     （1） replicated services               按照自定义规则在各个worker节点上运行指定任务的个数

                             (2)  global services                   每个工作节点上运行一个任务
```
# 三、整个docker服务CMD
```
// shell 命令

（1） 启动docker         service docker start或systemctl start docker  (必须以root权限执行)         

（2） 停止docker         service docker stop 或systemctl stop  docker (restart、reload等)

 (3)  查看docker服务状态 docker stats(查看docker守护进程是否在运行)

（4） 查看docker相关信息 docker info
```