---
title: WSL安装与使用
---

# WSL安装与使用

## 安装

### 方式一：自动安装

以**管理员身份**打开 PowerShell 或 Windows 终端

```powershell
wsl --install	# 一键安装
```

### 方式二：手动安装

1. 启用“适用于 Linux 的 Windows 子系统”和“虚拟机平台”组件
2. 访问 [WSL2_github](https://github.com/microsoft/WSL/releases) ，下载对应版本的msi文件，双击运行安装

## 常用命令

```powershell
wsl --help	# 查看帮助
wsl --list --online	# 查看有效发行版

# 安装指定发行版到目录
wsl --install -d <发行版名称> --location <目标目录>	
wsl --install -d Ubuntu-26.04 --location E:\WSL\Ubuntu-26.04

# 以root身份进入wsl 通过 passwd root 命令设置密码，后续从普通用户切换su root
wsl -u root

# 设置默认用户为root
wsl --manage <你的发行版名称> --set-default-user root

# 卸载发行版
wsl --unregister <发行版名称>

# 列出所有发行版及状态	
wsl --list --verbose / wsl -l -v
# 启动指定发行版	
wsl -d <发行版名称>
# 设置默认发行版	
wsl --set-default <发行版名称>
# 立即关闭所有 WSL 实例	
wsl --shutdown
# 以 root 用户进入（忘记密码时可用）	
wsl -u root
# 更新到最新WSL内核	
wsl --update
```

