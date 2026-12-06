# 避坑文档

## 已踩过的坑

### 1. 本地 ARM64 无法构建 Android APK
- **现象**：`aidl` 报错 `cannot execute: required file not found`
- **原因**：Android SDK build-tools 的 `aidl` 只有 x86-64 二进制，系统是 aarch64
- **解决**：改用 GitHub Actions 云端构建
- **教训**：不要浪费时间在本地装环境，直接上 CI

### 2. QEMU 模拟 x86-64 也行不通
- **现象**：`qemu-x86_64-static: Could not open '/lib64/ld-linux-x86-64.so.2'`
- **原因**：ubuntu-ports 源不提供 amd64 的 libc6
- **解决**：放弃 QEMU 方案
- **教训**：跨架构模拟需要完整的 glibc，不是简单装个 qemu 就行

### 3. codeload.github.com 下载 ZIP 404
- **现象**：`curl https://codeload.github.com/.../zip/refs/heads/master` 返回 404
- **原因**：部分仓库默认分支不是 master/main（如 `icsopenvpn`、`dev`）
- **解决**：用 `git clone` 代替 ZIP 下载
- **教训**：codeload 对分支名敏感，git clone 更可靠

### 4. git submodule 在 ZIP 包中不存在
- **现象**：SWIG 找不到 `openvpn3/client/ovpncli.i`
- **原因**：GitHub ZIP 包不包含 submodule 内容
- **解决**：手动 `git clone` 每个 submodule
- **教训**：用 ZIP 下载后必须手动处理子模块

### 5. ovpncli.i 路径不对
- **现象**：构建脚本引用 `openvpn3/client/ovpncli.i`，实际在 `javacli/ovpncli.i`
- **解决**：创建软链接 `ln -s ../javacli/ovpncli.i client/ovpncli.i`
- **教训**：上游代码可能有路径不一致，注意检查

### 6. build-tools 版本不匹配
- **现象**：`compileUiOvpn23DebugAidl` 失败，找不到 build-tools 36.0.0
- **原因**：`build.gradle.kts` 中 `compileSdk = 37`，需要 build-tools 36
- **解决**：`sdkmanager "build-tools;36.0.0"`
- **教训**：compileSdk 和 build-tools 版本要对应

### 7. Gradle 内存不足
- **现象**：构建卡死或 OOM
- **原因**：可用内存仅约 1.2G
- **解决**：`-Dorg.gradle.jvmargs="-Xmx2g -XX:MaxMetaspaceSize=512m"`
- **教训**：低内存环境要限制 Gradle 堆大小

## 待验证的坑

- [ ] GitHub Actions 能否正常拉取 submodule
- [ ] 签名配置在 CI 中如何注入
- [ ] NDK 编译在 CI 中是否顺利

## 经验总结

1. **先查默认分支** — `curl https://api.github.com/repos/OWNER/REPO | grep default_branch`
2. **优先 git clone** — 比 ZIP 下载更可靠，自动处理 submodule
3. **CI 优先** — 本地环境受限时，直接上 GitHub Actions
4. **临时文件隔离** — 所有调试文件放 `tmp/`，不污染仓库