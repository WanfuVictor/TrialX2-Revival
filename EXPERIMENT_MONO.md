# 实验：替换 Mono 运行时

## 关键发现
Assembly-CSharp.dll 是标准 .NET PE 文件，理论上可以在任何 Mono 运行时上执行。

## Unity 3.5.7 Mono 版本
- 可能使用 Mono 2.6 或 2.10
- 需要找到兼容的 arm64 版本

## 实验步骤

1. **下载 Mono arm64 库**
   - 从 https://github.com/mono/mono/releases 下载
   - 或从其他 Unity 游戏中提取

2. **替换 libmono.so**
   - 保持相同的导出符号
   - 测试是否能加载游戏

3. **可能的兼容性问题**
   - 符号不匹配
   - 内存布局差异
   - Unity 特定修改

## 替代方案

### 使用 Unity 4.x 库
- Unity 4.6+ 支持 arm64
- 可能需要同时替换 libunity.so 和 libmono.so

### 使用 IL2CPP
- Unity 5.0+ 支持
- 需要重新编译游戏逻辑

## 下一步
1. 尝试从其他游戏提取 arm64 库
2. 测试替换效果
3. 根据错误信息调整
