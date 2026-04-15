# TrialX2 64位移植 - 进度记录

## 日期: 2026-04-15

## 📋 项目信息
- 游戏: TrialX2 (极限摩托2)
- 原始版本: Unity 3.5.7f6 (2012)
- 包名: com.galapagossoft.trialx2_gl2
- 目标: 64位移植，兼容 Android 15/16

## ✅ 已完成的工作

### 1. 反编译分析
- ✅ 使用 apktool 2.11.1 反编译成功
- ✅ 分析了游戏结构和依赖
- ✅ 识别出 Unity 3.5.7f6 版本

### 2. AndroidManifest 修复
- ✅ 添加 `android:extractNativeLibs="true"`
- ✅ 添加 `android:requestLegacyExternalStorage="true"`
- ✅ 更新 targetSdkVersion 到 33
- ✅ 移除废弃权限

### 3. 编译 Mono arm64
- ✅ 下载 Mono 6.12 源码
- ✅ 使用 Android NDK 25 交叉编译
- ✅ 生成 libmonosgen-2.0.so (arm64)
- ✅ 文件大小: 19.3 MB

### 4. Smali 代码修改
- ✅ 注释掉 nativeFile 调用
- ✅ 添加 initJni(Context) 方法签名
- ✅ 修改 CPU 检测逻辑

### 5. 库文件替换测试
- ✅ 测试了 Crossy Road 的 libunity.so (Unity 2017+)
- ✅ 测试了极限摩托4 的 libunity.so (Unity 2017+)
- ✅ 发现 API 不兼容问题

## ❌ 遇到的问题

### 1. 架构不兼容
- 模拟器只有 arm64-v8a，不支持 32 位
- 所有找到的游戏都是 32 位 (armeabi-v7a)

### 2. API 不兼容
- Unity 3.5.7 使用 nativeFile(String)
- Unity 2017+ 使用 initJni(Context)
- 两个版本的 API 完全不同

### 3. 库文件缺失
- 需要同时有 arm64 的 libunity.so 和 libmono.so
- 现代 Unity 游戏使用 IL2CPP，没有 libmono.so

## 📁 收集的资源

### 游戏 APK
- 极限摩托3: Unity 4.6.9f1, armeabi-v7a
- 极限摩托4: Unity 2017+, arm64-v8a
- Crossy Road: Unity 2017+, arm64-v8a
- 神庙逃亡1: Unity 5.x, armeabi-v7a
- Subway Surfers: Unity 5.x, armeabi-v7a

### 编译的库
- libmono.so (arm64): 编译成功
- libunity.so (arm64): 需要兼容版本

## 🎯 下一步计划

### 方案 A: 真机测试
- 在小米14 Ultra 上测试 32 位版本
- 如果能运行，说明手机支持 32 位应用

### 方案 B: 继续 64 位移植
- 寻找 Unity 4.x 的 arm64 游戏
- 或继续修改 smali 代码适配新版 API

### 方案 C: 使用 libhoudini
- 配置支持 ARM 转译的模拟器
- 在 x86 模拟器上运行 32 位应用

## 📊 当前状态
- 进度: 70%
- 核心问题: Unity 版本 API 不兼容
- 建议: 先真机测试，再决定下一步
