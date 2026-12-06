# AI 交接文档

## 项目概述
- **目标**：基于 OpenVPN for Android (`ics-openvpn`) 自定义界面并构建 APK
- **源码仓库**：`schwabe/ics-openvpn`（GitHub）
- **目标仓库**：`git@github.com:y313191/openvpn-android-custom.git`
- **构建方式**：GitHub Actions（云端 x86-64）

## 当前状态

### 已完成
- [x] SSH 密钥配置（`~/.ssh/id_ed25519_client`）
- [x] GitHub SSH 连接测试通过
- [x] 项目目录结构创建
- [x] 约束文档、交接文档、避坑文档创建
- [x] 克隆 ics-openvpn 源码（含全部子模块）
- [x] 配置 GitHub Actions workflow
- [x] 推送到远程仓库 `y313191/openvpn-android-custom`

### 进行中
- [ ] 等待 GitHub Actions 首次构建结果
- [ ] 根据构建日志修复问题

### 待办
- [ ] 自定义界面（布局文件在 `main/src/ui/res/layout/`）
- [ ] 配置签名（GitHub Secrets）
- [ ] 测试构建并下载 APK

## 关键路径

| 内容 | 路径 |
|------|------|
| 界面布局 | `ics-openvpn/main/src/ui/res/layout/` |
| UI 源码 | `ics-openvpn/main/src/ui/java/de/blinkt/openvpn/` |
| 主 Activity | `ics-openvpn/main/src/ui/java/de/blinkt/openvpn/activities/MainActivity.kt` |
| 构建配置 | `ics-openvpn/main/build.gradle.kts` |
| GitHub Actions | `.github/workflows/build.yml` |

## 环境信息

- 本地：Ubuntu 24.04 ARM64，无 GUI
- 远程：GitHub Actions ubuntu-latest (x86-64)
- Java：17
- Android SDK：API 37，build-tools 36.0.0
- NDK：30.0.14904198

## 交接注意事项

1. **不要在本地尝试完整构建** — aidl 是 x86-64 二进制，ARM64 无法运行
2. 所有临时文件放 `tmp/`
3. 修改界面后推送到 GitHub，由 Actions 自动构建
4. APK 在 Actions 的 Artifacts 中下载