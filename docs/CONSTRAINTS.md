# 项目约束文档

## 1. 文件分类规则

### 1.1 固定文件（提交到 Git）
| 目录 | 说明 |
|------|------|
| `ics-openvpn/` | OpenVPN 源码（git submodule 或 clone） |
| `.github/workflows/` | GitHub Actions 配置 |
| `docs/` | 项目文档 |
| `README.md` | 项目说明 |

### 1.2 临时文件（不提交，放 tmp/）
| 目录 | 说明 |
|------|------|
| `tmp/` | 所有调试、测试、临时下载文件 |
| `tmp/build-logs/` | 构建日志 |
| `tmp/test-apks/` | 测试用 APK |

### 1.3 .gitignore 必须包含
```
tmp/
*.log
*.apk
local.properties
```

## 2. 依赖分类

### 2.1 必须依赖（构建必需）
- OpenJDK 17
- Android SDK (API 37, build-tools 36.0.0)
- NDK 30.0.14904198
- CMake 3.22.1
- SWIG 4.2.0

### 2.2 临时依赖（仅调试用）
- QEMU (x86-64 模拟) — 已证明在 ARM64 上不可行
- 其他调试工具

## 3. 构建环境约束

### 3.1 本地环境限制
- 设备架构：**aarch64 (ARM64)**
- Android SDK 的 `aidl` 工具**只有 x86-64 版本**，无法在 ARM64 上原生运行
- 因此**本地无法直接构建 APK**

### 3.2 解决方案
- 使用 **GitHub Actions**（x86-64 云端环境）构建
- 本地仅做代码修改和 Git 操作

## 4. Git 规范

### 4.1 分支策略
- `main`：稳定分支
- `dev`：开发分支
- 功能分支：`feature/xxx`

### 4.2 提交规范
- 使用语义化提交消息
- 一次提交只做一件事

## 5. 安全约束

- 不在代码中硬编码密钥
- 签名密钥通过 GitHub Secrets 管理
- 不提交 `local.properties`、`*.keystore` 等敏感文件