# TrialX2 Revival - Bringing Back a Classic

> Reviving the classic motorcycle game for modern Android devices

[![Android](https://img.shields.io/badge/Android-15%2B-green)]()
[![Unity](https://img.shields.io/badge/Unity-3.5.7-blue)]()
[![License](https://img.shields.io/badge/License-MIT-blue.svg)]()

## 📖 About

TrialX2 is a classic Android motorcycle stunt game that was a favorite among many players in the 80s and 90s. Due to Android system upgrades, this old game can no longer run on modern devices.

This project aims to fix TrialX2's compatibility issues, allowing it to run on modern Android devices (Android 15/16+), so old players can relive their memories.

## 🎯 Project Goals

- [ ] Android 15/16 compatibility fix
- [ ] ARM64 architecture support
- [ ] High-resolution screen adaptation
- [ ] Fix known crash issues
- [ ] Optimize storage permissions (Scoped Storage)

## 📊 Current Progress

### ✅ Completed

1. **Decompilation Analysis**
   - Successfully decompiled with apktool 2.11.1
   - Game engine: Unity 3.5.7f6
   - Analyzed game structure and dependencies

2. **AndroidManifest Fixes**
   - Added `android:extractNativeLibs="true"`
   - Added `android:requestLegacyExternalStorage="true"`
   - Updated targetSdkVersion to 33
   - Removed deprecated permissions

3. **Mono arm64 Compilation**
   - Downloaded Mono 6.12 source code
   - Cross-compiled with Android NDK 25
   - Successfully generated libmonosgen-2.0.so (arm64)
   - File size: 19.3 MB

4. **Smali Code Modifications**
   - Added nativeFile method stub implementation
   - Modified CPU detection logic
   - Skipped hardware detection error dialog

### ⏳ In Progress

1. **libunity.so Compatibility Issues**
   - Unity 3.5.7 and Unity 2017+ have incompatible APIs
   - Need to find compatible arm64 version

2. **JNI_OnLoad Crash**
   - New libunity.so crashes during initialization
   - Need to resolve API differences

### ❌ To Be Solved

1. **32-bit Architecture Limitation**
   - Original game only has armeabi (32-bit) libraries
   - Modern Android devices don't support pure 32-bit apps

2. **Unity Version Compatibility**
   - Unity 3.5.7 has completely different APIs from newer versions
   - Need to find intermediate version compatible libraries

## 🔧 Technical Details

### Game Information

| Item | Value |
|------|-------|
| Package Name | com.galapagossoft.trialx2_gl2 |
| Version | 2.97 (164) |
| Engine | Unity 3.5.7f6 |
| Architecture | armeabi (32-bit) |
| minSdk | 8 (Android 2.2) |
| targetSdk | 16 (Android 4.1) |

### Collected Resources

- Xtreme Motorbikes 3: Unity 4.6.9f1, armeabi-v7a
- Xtreme Motorbikes 4: Unity 2017+, arm64-v8a
- Crossy Road: Unity 2017+, arm64-v8a
- Temple Run 1: Unity 5.x, armeabi-v7a
- Subway Surfers: Unity 5.x, armeabi-v7a

## 💡 Solutions

### Solution A: Find Unity 4.x arm64 Games
- **Pros**: Minimal API changes, potentially quick solution
- **Cons**: Need to find suitable games
- **Status**: To be searched

### Solution B: IL2CPP Replacement
- **Pros**: Technically feasible, high success rate
- **Cons**: Large workload, requires Unity environment
- **Status**: Analyzed, pending implementation

### Solution C: Continue Smali Code Modification
- **Pros**: No additional tools needed
- **Cons**: API differences too large, low success rate
- **Status**: Attempted, encountered difficulties

## 🚀 Quick Start

### Requirements

- macOS or Linux
- Java 8+
- Android SDK
- Android NDK 25+

### Install Tools

```bash
# Install apktool
brew install apktool

# Install Android NDK
sdkmanager "ndk;25.2.9519653"
```

### Compile Mono arm64

```bash
cd research
./build-mono-arm64-v2.sh
```

### Build APK

```bash
apktool b decompiled -o build/TrialX2.apk
apksigner sign --ks trialx2-test.keystore build/TrialX2.apk
```

## 📁 Project Structure

```
TrialX2-Revival/
├── original/          # Original APK
├── decompiled/        # Decompiled files
├── build/             # Build output
├── docs/              # Documentation
├── patches/           # Patch files
└── README.md          # This file
```

## 🤝 Contributing

Welcome to submit Issues and Pull Requests!

### How to Contribute

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

### Need Help

- Find Unity 4.x arm64 games
- Solve libunity.so compatibility issues
- Test compatibility on different Android devices

## 📝 Disclaimer

This project is for learning and technical research purposes only. The original copyright of TrialX2 belongs to the author. If you are the copyright holder and believe this project infringes your rights, please contact us and we will handle it immediately.

## 📄 License

MIT License

## 🙏 Acknowledgments

- apktool - APK decompilation tool
- Mono - Open source .NET runtime
- Android NDK - Native development kit

---

**Last Updated**: 2026-04-15
