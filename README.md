# VrdVM

基于 [AEmulator Plus](https://github.com/somerandomusernam2/AEmulator-Plus)（GPL-3.0）引擎的 Android 虚拟机管理器。自带 QEMU 引擎，不依赖外部 App，无需 root，可在 arm64 手机上启动 Android 2.3–7.x 固件。

## 功能

- 内置引擎：AEmulator Plus 的 QEMU 引擎直接打包在 APK 内，点卡片即在应用内启动虚拟机
- 固件导入：支持 recovery 卡刷包 zip、Odin tar、Google factory image、system.img
- 导入进度：导入时显示文件名、进度条、百分比与当前步骤
- 虚拟机管理：长按卡片可进入 / 关闭 / 删除虚拟机；退出后回到 VrdVM 列表
- 双主题：MD3（Material You）与 Miuix（HyperOS 风格）一键切换
- 启动记录：记录每次启动，可查看详情、删除单条或清空
- 镜像解析：自动识别 Android 版本、SDK、内核版本

## 支持的系统

Android 2.3 – 7.x：支持（QEMU 转译）
Android 8.0+：不支持（引擎限制）

## 安装

1. 下载 Releases 里的 APK
2. 安装后打开 VrdVM，完成首次向导（授予存储权限）
3. 在「虚拟机」页点「导入系统镜像」，选择你自己的固件
4. 点卡片启动；首次启动较慢，系统需要初始化

## 数据位置

- 引擎镜像：/data/data/com.vrd.vm/files/images/
- 应用配置：SharedPreferences("vrd")

## 构建

- Android SDK 36 + JDK 17
- ./gradlew :app:assembleDebug

## 许可

本项目基于 AEmulator Plus（GPL-3.0），衍生作品同样以 GPL-3.0 发布。
AEmulator Plus 源自 drel4/AEmulator-Sunset，其上游为 uxazu/AEmulator。

## 声明

- 本项目不提供任何系统镜像/ROM，需用户自行准备
- 厂商固件（MIUI、One UI 等）版权归各厂商所有，请勿再分发
