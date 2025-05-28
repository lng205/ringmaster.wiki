# Ringmaster FEC

<div align="center">

![Ringmaster FEC Logo](https://via.placeholder.com/150x150.png?text=Ringmaster+FEC)

一个基于微软Ringmaster的视频会议研究平台，专注于前向纠错（FEC）技术

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Linux-blue.svg)](https://www.linux.org/)
[![C++](https://img.shields.io/badge/C++-17-blue.svg)](https://isocpp.org/std/the-standard)
[![CMake](https://img.shields.io/badge/CMake-3.10+-green.svg)](https://cmake.org/)

</div>

## 项目简介

Ringmaster FEC 是一个基于微软研究院开发的 [Ringmaster](https://github.com/microsoft/ringmaster) 视频会议研究平台的扩展项目。本项目在原有平台的基础上，实现了前向纠错（Forward Error Correction，FEC）方案，用于提高视频传输的可靠性。

### 主要特性

- 🎥 **高质量视频编码**
  - 基于VP9的视频编解码
  - 支持可变比特率（VBR）和固定比特率（CBR）
  - 可配置的编码参数

- 🔄 **可靠传输**
  - 基于Reed-Solomon编码的前向纠错
  - 自适应FEC策略
  - 支持可配置的冗余度

- 🌐 **网络模拟**
  - 支持延迟、丢包、带宽限制等网络条件模拟
  - 基于mahimahi的网络模拟工具
  - 可配置的网络参数

- 📊 **性能优化**
  - 多线程编码支持
  - 硬件加速支持
  - 内存优化

## 快速开始

### 环境要求

- Ubuntu 24.04 LTS（推荐）或其他Linux发行版
- 依赖库：libvpx-dev、libsdl2-dev、libjerasure-dev
- 网络模拟：mahimahi（可选）

### 安装步骤

```bash
# 安装依赖
sudo apt install libvpx-dev libsdl2-dev libjerasure-dev

# 编译项目
cmake -S src -B build
cmake --build build
```

### 基本使用

```bash
# 启动发送端
./build/sender 12345 video.y4m

# 启动接收端
./build/receiver 127.0.0.1 12345 704 576 --fps 30 --cbr 500
```

## 文档导航

- [📖 安装指南](安装指南) - 详细的安装步骤和环境配置
- [🚀 使用教程](使用教程) - 基本使用和高级功能说明
- [🏗️ 系统架构](系统架构) - 项目架构和技术栈说明
- [👨‍💻 开发指南](开发指南) - 开发规范和性能优化
- [❓ 常见问题](常见问题) - 常见问题解答
- [🤝 贡献指南](贡献指南) - 如何参与项目开发

## 项目结构

```
.
├── src/                # 源代码目录
│   ├── common/        # 公共组件
│   ├── sender/        # 发送端实现
│   ├── receiver/      # 接收端实现
│   └── fec/           # FEC实现
├── build/             # 构建输出目录
└── docs/             # 文档目录
```

## 版本信息

当前版本：v1.0.0

### 最新更新
- 初始版本发布
- 基本FEC功能实现
- 支持VP9编码
- 网络模拟功能

## 参与贡献

我们欢迎各种形式的贡献，包括但不限于：

- 提交问题和建议
- 改进文档
- 提交代码改进
- 分享使用经验

详见[贡献指南](贡献指南)。

## 许可证

本项目基于MIT许可证开源。详见[LICENSE](LICENSE)文件。

## 致谢

- [Ringmaster](https://github.com/microsoft/ringmaster) - 原始项目
- [libvpx](https://github.com/webmproject/libvpx) - VP9编码器
- [Jerasure](http://jerasure.org/) - FEC库
- [mahimahi](http://mahimahi.mit.edu/) - 网络模拟工具

---