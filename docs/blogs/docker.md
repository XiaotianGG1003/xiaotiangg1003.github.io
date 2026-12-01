---
title: Docker安装与使用
---

# Docker安装与使用

## 安装

在 WSL 的 Ubuntu 中安装 Docker Engine

* **第 1 步：卸载可能冲突的旧包**
  Ubuntu 官方源里可能包含旧版或不兼容的 Docker 包，需要先清理掉。

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

* **第 2 步：添加 Docker 官方 GPG 密钥和软件源**
  这是确保你安装的是 Docker 官方最新版，而非 Ubuntu 仓库里版本较旧的 `docker.io` 的关键步骤。

```bash
# 更新包索引并安装必要工具
sudo apt update
sudo apt install ca-certificates curl

# 创建密钥存放目录
sudo install -m 0755 -d /etc/apt/keyrings

# 下载并添加 Docker 官方 GPG 密钥
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 添加 Docker 软件源
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

* **第 3 步：安装 Docker Engine**

```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

* **第 4 步：验证安装并配置免 sudo**
  安装完成后，运行测试容器，并把你当前的用户加入 `docker` 组，这样以后就不用每次输入 `sudo` 了

```bash
# 验证 Docker 是否正常工作
sudo docker run hello-world

# 将当前用户加入 docker 组（执行后需要退出 WSL 终端并重新进入才生效）
sudo usermod -aG docker $USER
```

* **可选：配置国内镜像加速**

  编辑 `/etc/docker/daemon.json`（如果不存在就新建），加入以下内容：

```json
{
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://docker.xuanyuan.me",
    "https://docker.m.daocloud.io"
  ]
}
```

```bash
# 然后重启 Docker 服务
sudo systemctl daemon-reload
sudo systemctl restart docker
```

用 `docker info` 检查输出中的 `Registry Mirrors` 字段，确认配置已生效。

## Docker基本命令

```sh
docker run 启动一个新容器。
docker start 启动一个已经停止的容器。
docker stop 停止正在运行的容器。
docker ps 列出所有正在运行的容器。
docker ps -a列出所有容器（包括已经停止的）。
docker images 列出所有镜像。
docker pull 拉取一个镜像到本地。
docker push 将一个本地的镜像推送到远程仓库。
docker rm 删除一个已经停止的容器。
docker rmi 删除一个镜像。
docker exec 在正在运行的容器中执行命令。
docker exec -it 容器名 bash进入容器
docker inspect 查看容器或镜像的详细信息。
docker build 根据 Dockerfile 创建镜像。
docker-compose 用于多容器的编排和管理。
```



运行一个容器

```sh
docker run --name containerName -p 80:80 -d nginx
```

- docker run ：创建并运行一个容器
- --name : 给容器起一个名字，比如叫做mn
- -p ：将宿主机端口与容器端口映射，冒号左侧是宿主机端口，右侧是容器端口
- -d：后台运行容器
- nginx：镜像名称，例如nginx



## 基于java17构建Java项目

* 新建一个空的目录，然后在目录中新建一个文件，命名为Dockerfile，将要构建的项目放在目录下。实例中为Middleware-Practice-0.0.1-SNAPSHOT.jar

* 编写Dockerfile文件：

  ![image-20240401203045283](../assets/blogs/docker/image-20240401203045283.png)

  ```dockerfile
  FROM openjdk:17-jdk-alpine
  WORKDIR /app
  COPY ./Middleware-Practice-0.0.1-SNAPSHOT.jar /app
  EXPOSE 8080
  ENTRYPOINT java -jar /app/Middleware-Practice-0.0.1-SNAPSHOT.jar
  ```

- 使用docker build命令构建镜像

  ```sh
  使用当前目录的 Dockerfile 创建镜像，标签为 hello-world
  --tag, -t: 镜像的名字及标签
  docker build -t hello-world .
  ```

- 使用docker run创建容器并运行

```sh
docker run --name Myhello-wolrd -p8080:8080 -d hello-world
```



小结：

1. Dockerfile的本质是一个文件，通过指令描述镜像的构建过程

2. Dockerfile的第一行必须是FROM，从一个基础镜像来构建

3. 基础镜像可以是基本操作系统，如Ubuntu。也可以是其他人制作好的镜像，例如：openjdk:17-jdk-alpine
