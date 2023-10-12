# 1. dockerfile文件意义
```
通过基础镜像创建一个新的镜像；（在基础镜像上加上自己OP--->新的镜像---->自己工程环境）

dockerfile 指令必须大写 执行顺序从上向下； 格式：CMD 参数

dockerfile 基本框架如下：

-----------------------------------------------------------
FROM            基础镜像信息
===========================
MAINTAINER      维护者信息
===========================
CMD             镜像操作指令
===========================
ENTRYPOINT      容器启动时执行指令
-----------------------------------------------------------

dockerfile 编译构建

(1) docker build -t 镜像名称 .                                      # 构建镜像，注意 .，表示当前目录

(2) docker images                                                   # 查看本地镜像

(3) docker run -it 容器名称  /bin/bash                              # 运行容器
```
# 2. docker文件框架
```
######## dockerfile 开头
FROM ubuntu:18.04        

MAINTAINER baibing "baibing@sina.com"

######## dockerfile body
..............
######## dockerfile body

######## dockerfile 结尾 
方式1：
CMD ["/bin/bash"]                                  # 等价于 sudo docker run -it 容器名称 /bin/bash       
CMD ["/bin/bash", "-l"]                            # 等价于 sudo docker run -it 容器名称 /bin/bash -l 将-l参数传递给/bin/bash 

方式2：
ENTRYPOINT ["/usr/sbin/nginx"]                     # 构建容器之后，仍需要执行sudo docker run -it 容器名称
ENTRYPOINT ["/usr/sbin/nginx", "-g", "daemon off;"]# 构建容器之后，仍需要执行sudo docker run -it 容器名称 -g "daemon off;" 以前台方式启动容器作为守护进程
```