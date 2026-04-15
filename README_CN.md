# TrialX2 Revival - 极限摩托2 复活计划

> 让经典重生，重温青春记忆

[![Android](https://img.shields.io/badge/Android-15%2B-green)]()
[![Unity](https://img.shields.io/badge/Unity-3.5.7-blue)]()
[![License](https://img.shields.io/badge/License-MIT-blue.svg)]()

## 📖 项目简介

TrialX2（极限摩托2）是一款经典的安卓摩托车特技游戏，曾是无数 80/90 后的青春记忆。由于安卓系统的不断升级，这款老游戏在新设备上已经无法正常运行。

本项目致力于修复 TrialX2 的兼容性问题，让它能在现代安卓设备（Android 15/16+）上重新运行，让老玩家重温当年的乐趣。

## 🎯 项目目标

- [ ] Android 15/16 兼容性修复
- [ ] ARM64 架构支持
- [ ] 高分辨率屏幕适配
- [ ] 修复已知崩溃问题
- [ ] 优化存储权限（Scoped Storage）

## 📊 当前进度

### ✅ 已完成

1. **反编译分析**
   - 使用 apktool 2.11.1 成功反编译
   - 识别游戏引擎：Unity 3.5.7f6
   - 分析游戏结构和依赖

2. **AndroidManifest 修复**
   - 添加 `android:extractNativeLibs="true"`
   - 添加 `android:requestLegacyExternalStorage="true"`
   - 更新 targetSdkVersion 到 33
   - 移除废弃权限

3. **Mono arm64 编译**
   - 下载 Mono 6.12 源码
   - 使用 Android NDK 25 交叉编译
   - 成功生成 libmonosgen-2.0.so (arm64)
   - 文件大小：19.3 MB

4. **Smali 代码修改**
   - 添加 nativeFile 方法空实现
   - 修改 CPU 检测逻辑
   - 跳过硬件检测错误对话框

### ⏳ 进行中

1. **libunity.so 兼容性问题**
   - Unity 3.5.7 与 Unity 2017+ 的 API 不兼容
   - 需要找到兼容的 arm64 版本

2. **JNI_OnLoad 崩溃**
   - 新版 libunity.so 初始化时崩溃
   - 需要解决 API 差异

### ❌ 待解决

1. **32位架构限制**
   - 原始游戏只有 armeabi (32位) 库
   - 现代安卓设备不支持纯 32 位应用

2. **Unity 版本兼容性**
   - Unity 3.5.7 与新版 Unity 的 API 完全不同
   - 需要找到中间版本的兼容库

## 🔧 技术细节

### 游戏信息

| 项目 | 值 |
|------|-----|
| 包名 | com.galapagossoft.trialx2_gl2 |
| 版本 | 2.97 (164) |
| 引擎 | Unity 3.5.7f6 |
| 架构 | armeabi (32位) |
| minSdk | 8 (Android 2.2) |
| targetSdk | 16 (Android 4.1) |

### 收集的资源

- 极限摩托3: Unity 4.6.9f1, armeabi-v7a
- 极限摩托4: Unity 2017+, arm64-v8a
- Crossy Road: Unity 2017+, arm64-v8a
- 神庙逃亡1: Unity 5.x, armeabi-v7a
- Subway Surfers: Unity 5.x, armeabi-v7a

## 💡 解决方案

### 方案 A: 寻找 Unity 4.x 的 arm64 游戏
- **优点**：API 变化最小，可能快速解决
- **缺点**：需要找到合适的游戏
- **状态**：待搜索

### 方案 B: IL2CPP 替换
- **优点**：技术可行，成功率高
- **缺点**：工作量大，需要 Unity 环境
- **状态**：已分析，待实施

### 方案 C: 继续修改 smali 代码
- **优点**：不需要额外工具
- **缺点**：API 差异太大，成功率低
- **状态**：已尝试，遇到困难

## 🚀 快速开始

### 环境要求

- macOS 或 Linux
- Java 8+
- Android SDK
- Android NDK 25+

### 安装工具

```bash
# 安装 apktool
brew install apktool

# 安装 Android NDK
sdkmanager "ndk;25.2.9519653"
```

### 编译 Mono arm64

```bash
cd research
./build-mono-arm64-v2.sh
```

### 构建 APK

```bash
apktool b decompiled -o build/TrialX2.apk
apksigner sign --ks trialx2-test.keystore build/TrialX2.apk
```

## 📁 项目结构

```
TrialX2-Revival/
├── original/          # 原始 APK
├── decompiled/        # 反编译文件
├── build/             # 构建输出
├── docs/              # 文档
├── patches/           # 补丁文件
└── README.md          # 本文档
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 贡献方式

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 需要帮助

- 寻找 Unity 4.x 的 arm64 游戏
- 解决 libunity.so 兼容性问题
- 测试不同安卓设备的兼容性

## 📝 免责声明

本项目仅用于学习和技术研究目的。TrialX2 游戏的原始版权归作者所有。如果您是版权方并认为本项目侵犯了您的权益，请联系我们，我们将立即处理。

## 📄 License

MIT License

## 🙏 致谢

- apktool - APK 反编译工具
- Mono - 开源 .NET 运行时
- Android NDK - 原生开发工具包

---

**最后更新**: 2026-04-15
