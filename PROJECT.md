# TrialX2 Revival

## 项目目录结构

```
TrialX2-Revival/
├── original/          # 原始 APK 文件（不上传到 GitHub）
├── decompiled/        # 反编译后的文件
├── patched/           # 修复后的文件
├── build/             # 构建输出
├── docs/              # 文档和截图
├── patches/           # 补丁文件
└── README.md
```

## 修复步骤

1. 放置原始 APK 到 `original/` 目录
2. 使用 apktool 反编译
3. 分析问题并修复
4. 重新打包签名
5. 测试验证

## 已知问题（待分析）

- Android 15 上启动崩溃
- ARM64 不兼容
- 新版权限系统问题
