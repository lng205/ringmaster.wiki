# Ringmaster FEC

<div align="center">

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

## 文档导航

- [🏗️ 系统架构](系统架构) - 项目架构和技术栈说明
- [👨‍💻 开发指南](开发指南) - 开发规范和性能优化
- [❓ 常见问题](常见问题) - 常见问题解答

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
