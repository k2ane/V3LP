# Buildroot Package for Allwinner V3LP 🚀

> ⚠️ 注意：此项目仅支持全志 V3LP / V3s 平台

## ✨ 项目特性

- 🐧 **主线 Linux 内核**: `Linux 7.1.13`
- ⚡ **极速启动**: 从 `Starting kernel...` 到 `/sbin/init` 仅需约 **0.3 秒**
- 🔒 **硬件加密加速**: 通过 `/dev/crypto` 在用户空间访问，详见 [cryptodev-linux](http://cryptodev-linux.org/)

---

## 🎯 已验证的硬件功能

### 通信接口
- ✅ SPI 串行外设接口
- ✅ I²C 总线
- ✅ UART 串口
- ✅ LRADC（低分辨率 ADC）
- ✅ SDIO 卡接口
- ✅ USB 设备/主机模式
- ✅ 以太网 (Ethernet)

### 多媒体支持
- 📷 **摄像头**: DVP 并行摄像头接口
- 🎥 **视频编码**: H.264 硬编
  - 标清 (BP): 720p @ 60fps
  - 中清 (MP): 1080p @ 30fps

> ℹ️ 更多信息可参考 [Sunxi 主线状态矩阵](https://linux-sunxi.org/Linux_mainlining_effort#Status_Matrix) 中的 S3/V3s 列所列功能（作者未亲自测试，仅供参考）

---

## 📦 快速开始指南

### 1️⃣ 准备环境

```bash
# 切换到任意合适的目录（请确保有足够的磁盘空间）
cd /some/working/directory
```

### 2️⃣ 克隆代码库

```bash
# 下载此项目的源代码
git clone https://github.com/mint1944/v3lp
cd v3lp
```

### 3️⃣ 获取 Buildroot 发行版

```bash
# 前往 Buildroot 官网下载对应版本
wget https://buildroot.org/downloads/buildroot-x.y.z.tar.gz
tar -xf buildroot-x.y.z.tar.gz

# 进入 Buildroot 目录
cd buildroot-x.y.z
```

### 4️⃣ 配置项目

```bash
# 加载 V3LP/全志零号板的外部配置
make BR2_EXTERNAL=../v3lp licheepi_zero_defconfig
```

### 5️⃣ 自定义配置（可选） ⚙️

如有需要，可进入菜单进行详细配置：

```bash
# Make 主菜单 - Buildroot 核心选项
make nconfig

# Linux 内核配置
make linux-nconfig

# U-Boot 引导加载程序配置
make uboot-nconfig

# BusyBox 工具集配置
make busybox-menuconfig

# ⭐ CedarVE H.264 编码演示（位于 External options → Multimedia sub-menu）
# 建议启用以获得完整的多媒体功能
```

### 6️⃣ 获取源代码包

```bash
# 下载内核、U-Boot 等所有源码
make source
```

### 7️⃣ 编译系统

```bash
# 开始构建（可能需要较长时间，请耐心等待）
make all -j$(nproc)
```

> 💡 **提示**: `-j$(nproc)` 使用多核并行编译，可大幅缩短编译时间

### 8️⃣ 烧录镜像 🔥

```bash
# 将生成的镜像写入 SD 卡（请确保/dev/sdX 路径正确！）
sudo dd if=output/images/sdcard.img of=/dev/sdX bs=4M status=progress && sync
```

> ⚠️ **警告**: 操作前请确认 `/dev/sdX` 对应正确的 SD 卡设备，错误写入可能导致数据丢失

---

## 🎬 H.264 编码演示

在配置步骤中（`make nconfig`），进入 **External options** → **Multimedia** 子菜单：

1. ✅ 启用 `CedarVE H.264 encoding demo` 选项
2. 继续完成 Buildroot 编译流程

### 源代码参考

演示程序的源代码托管于：[h264enc_demo](https://github.com/Unturned3/h264enc_demo)

---

## 📝 常见问题

**Q: 编译时间很长怎么办？**

A: 使用 `-j$(nproc)` 参数启用多核并行编译，可显著加快构建速度。

**Q: 如何查看支持的硬件功能？**

A: 参考 [Sunxi Mainline Status Matrix](https://linux-sunxi.org/Linux_mainlining_effort#Status_Matrix) 中的 S3/V3s 列。

---

## 🙏 致谢

本项目基于以下开源项目构建：
- [Buildroot](https://buildroot.org/) - 嵌入式 Linux 发行版构建框架
- [U-Boot](https://www.denx.de/wiki/u-boot) - 引导加载程序
- [BusyBox](http://busybox.net/) - 嵌入式系统工具集

---

## 📜 许可证

本项目遵循 [Buildroot](https://www.kernel.org/pub/linux/tools/buildroot/LICENSE) 的开源许可证。