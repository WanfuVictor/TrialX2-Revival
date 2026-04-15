# Mono arm64 编译计划

## 当前状态
- ✅ libunity.so (arm64) - 来自 Crossy Road
- ❌ libmono.so (arm64) - 需要编译

## 编译环境需求

### 必需工具
1. **Android NDK** - 用于交叉编译 arm64
   - 推荐版本: NDK r21 或更新
   - 大小: 约 1-2 GB

2. **编译工具链**
   - autoconf, automake, libtool
   - cmake, pkg-config

3. **Mono 源代码**
   - Unity 3.5.7 使用 Mono 2.10.x
   - 源码: https://github.com/mono/mono

## 编译步骤

### 1. 安装 NDK
```bash
sdkmanager "ndk;21.4.7075529"
```

### 2. 安装编译工具
```bash
brew install autoconf automake libtool cmake pkg-config
```

### 3. 下载 Mono 2.10 源码
```bash
cd ~/TrialX2-Revival/research
git clone --branch mono-2.10 https://github.com/mono/mono.git
```

### 4. 配置交叉编译
```bash
export ANDROID_NDK=$ANDROID_HOME/ndk/21.4.7075529
export TOOLCHAIN=$ANDROID_NDK/toolchains/llvm/prebuilt/darwin-x86_64
export TARGET=aarch64-linux-android
export API=21

# 配置 Mono
./autogen.sh \
  --host=$TARGET \
  --disable-mcs-build \
  --enable-minimal=profiler
```

### 5. 编译
```bash
make -j4
```

### 6. 提取 libmono.so
编译完成后，从 .libs/ 目录提取 libmono.so

## 预计时间
- NDK 下载: 10-30 分钟
- 编译: 20-60 分钟
- 总计: 1-2 小时

## 风险
- Unity 对 Mono 有定制修改
- 可能需要调整 API 兼容性
- 符号导出可能不匹配

## 替代方案
如果编译失败，可以尝试：
1. 使用预编译的 Mono arm64 库
2. 寻找其他 Unity 4.x 游戏的库
3. 使用更新版本的 Mono (可能需要修改游戏代码)
