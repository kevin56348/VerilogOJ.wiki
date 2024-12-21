# 欢迎来到 VerilogOJ wiki

## 简介

VerilogOJ（Verilog 在线测评系统，以下简称“本项目”），虽然名为 OJ，但实质上只是一个测评系统的简单后端，打包在了 Docker 镜像中。可以实现对同一道题目进行详细评判，实现多测试点以及 Special Judge 等功能。

虽然在硬件的世界里几乎容不得差错，如奔腾的一个浮点除错误导致了 Intel 数亿美元的损失，但对于刚刚迈入 Verilog 大门的初级学习者来说，知道自己错在何处、有何错误是很重要的，这样可以帮助初学者更加理解电路、熟悉电路。同时对于诸如平时作业、考试等场景来说，一个功能的缺失或错误后果并没有严重到完全不可以给分，而 Verilog 的测评系统目前似乎缺少这种功能。本项目是为了此种目的而设，并将相关环境封装为了 Docker image，便于使用与部署。

## 声明

本项目使用了 Icarus Verilog 与 Verilator 对 Verilog 文件进行仿真。

本项目基于 GNU 通用公共许可协议发布，发布该程序是 **希望它能有用，但是并无保障；甚至连可销售和符合某个特定的目的都不保证**。请参看 GNU 通用公共许可证，了解详情。

## 部署

我们提供了带有最新代码的 Docker 镜像，如果需要，还可自行挂载测试脚本。该 Docker 镜像默认`g++`版本为`14.1`，默认`python`版本为`3.8.10`，包括如下库：

| name       | version     |
| ---------- | ----------- |
| pip        | 20.0.2      |
| PyYAML     | 6.0.1       |
| setuptools | 45.2.0      |
| sh         | 2.0.7       |
| six        | 1.16.0      |
| svgwrite   | 1.4.3       |
| wavedrom   | 2.0.3.post3 |
| wheel      | 0.34.2      |

在 Release 中下载本项目的 Docker 镜像，加载镜像：

```powershell
docker load -i X:\path\to\your\image
```

并执行以下指令即可进行评测。评测结果将会输出到标准输出。

```powershell
docker run --rm `
    -v X:\path\to\your\code\submit:/coursegrader/submit/ `
    -v X:\path\to\your\tespoints\testdata:/coursegrader/testdata/ `
    -e PATH="/usr/bin/:/usr/local/bin/:/root/gcc/gcc141/bin:${PATH}" `
    -e LD_LIBRARY_PATH="/root/gcc/gcc141/lib:/root/gcc/gcc141/lib64:/root/gcc/gcc141/libxec:${LD_LIBRARY_PATH}" `
    ustb/oj:v1.0 `
    python3.8 /home/test/exec.py
```
