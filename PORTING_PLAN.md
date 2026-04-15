# 64位移植方案研究

## Unity 3.5.7f6 架构分析

### 关键组件
1. **libunity.so** - Unity 引擎核心
   - 导出: ANativeActivity_onCreate, JNI_OnLoad, UnitySendMessage
   
2. **libmono.so** - Mono 运行时
   - 处理 C# 代码执行
   - 292 个导出符号
   
3. **libjni.so** - JNI 桥接层

## 可行方案

### 方案1: 替换 libmono.so (推荐)
- Mono 是开源的: https://github.com/mono/mono
- 可以尝试编译 arm64 版本的 libmono.so
- 风险: 可能与 Unity 3.x 的修改版本不兼容

### 方案2: 使用 libhoudini (ARM转译)
- 在 x86/x64 模拟器上运行 ARM 应用
- 很多模拟器内置支持
- 优点: 不需要修改 APK

### 方案3: 寻找社区移植版本
- 搜索其他 Unity 3.x 游戏的 64 位移植
- 可能找到可复用的解决方案

## 实验计划

1. **先测试 libhoudini 方案**
   - 在 x86 模拟器上测试
   
2. **如果失败，尝试替换 libmono.so**
   - 下载 Mono 5.x 或更早版本的 arm64 库
   - 测试兼容性

3. **最后考虑完全重写**
   - 使用新版 Unity 重新打包
   - 工作量最大，但最可靠
