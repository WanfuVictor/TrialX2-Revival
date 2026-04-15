# 64位移植研究

## Unity 3.5.7f6 库文件分析

### 当前文件
- `libunity.so` - Unity 引擎核心 (43KB)
- `libmono.so` - Mono 运行时 (84KB) 
- `libjni.so` - JNI 桥接 (32KB)

### 关键问题
1. 这些库是 32 位 ARM (armeabi)
2. 需要替换为 arm64-v8a 版本
3. Unity 3.x 官方不支持 arm64

## 可能的解决方案

### 方案1: 使用 Unity 4.x 库
- Unity 4.6+ 开始支持 arm64
- 风险：API 可能不兼容

### 方案2: 社区移植
- 搜索其他老游戏的 64 位移植版本
- 可能需要修改游戏逻辑代码

### 方案3: 使用 libhoudini (ARM转译)
- 在 x86 模拟器上运行
- 性能损失较大

## 下一步研究
1. 寻找类似游戏的 64 位版本
2. 分析 Unity 4.6+ 的 arm64 库
3. 测试兼容性
