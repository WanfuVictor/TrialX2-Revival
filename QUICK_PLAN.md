# 64位移植方案 - 实操步骤

## 方案：使用现代 Unity arm64 库替换

### 原理
- Unity 2017+ 支持 arm64
- 核心导出符号（JNI_OnLoad, ANativeActivity_onCreate）保持兼容
- 游戏逻辑在 C# DLL 中，与引擎版本相对独立

### 需要的文件
从任何一个 Unity 2017-2019 的游戏中提取：
- `libunity.so` (arm64)
- `libmono.so` (arm64)

### 推荐来源（免费游戏）
1. **Crossy Road** - 经典 Unity 游戏
2. **Subway Surfers** - 使用较新 Unity
3. **Temple Run 2** - 老游戏，持续更新

### 操作步骤

1. **下载 APK**
   - 使用 APKPure 或 APKMirror 网站
   - 搜索游戏名称 + "arm64"
   - 下载 APK 文件

2. **提取库文件**
   ```bash
   # 解压 APK
   unzip game.apk -d game_extracted
   
   # 查找 arm64 库
   ls game_extracted/lib/arm64-v8a/
   
   # 复制需要的文件
   cp game_extracted/lib/arm64-v8a/libunity.so ./trialx2_libs/
   cp game_extracted/lib/arm64-v8a/libmono.so ./trialx2_libs/
   ```

3. **替换到 TrialX2**
   ```bash
   # 复制到 decompiled 目录
   cp trialx2_libs/libunity.so decompiled/lib/arm64-v8a/
   cp trialx2_libs/libmono.so decompiled/lib/arm64-v8a/
   ```

4. **重新打包测试**
   ```bash
   apktool b decompiled -o build/TrialX2-arm64.apk
   apksigner sign ... build/TrialX2-arm64.apk
   adb install build/TrialX2-arm64.apk
   ```

### 可能的问题
- 符号不匹配 → 需要找更旧版本的 Unity (2017.4 LTS)
- 游戏崩溃 → 检查 logcat 日志
- 画面异常 → 可能需要调整渲染设置

### 下一步
福哥，你可以在手机上下载一个免费 Unity 游戏（推荐 Crossy Road 或类似的老游戏），
然后用文件管理器把 APK 分享出来，我来提取库文件。
