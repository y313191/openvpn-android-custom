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

### 8. SHA-256 仓库导致 actions/checkout 失败
- **现象**：job 第一步 Checkout 失败，耗时约 27 秒，报
  `couldn't find remote ref <64位SHA>` / `git failed with exit code 128`
- **原因**：本仓库是 SHA-256 对象格式（提交哈希 64 位），runner 上的 git 无法按该哈希拉取
- **解决**：不用 `actions/checkout`，改为下载 tarball：
  `curl -fsSL https://codeload.github.com/OWNER/REPO/tar.gz/<sha> | tar -xz`
- **教训**：私有/公有还是 SHA 算法问题，先看失败的是不是 "Find the ref"

### 9. android-actions/setup-android@v3 在 runner 上失败
- **现象**：`Setup Android SDK` 步骤 failure，后续全跳过
- **解决**：直接使用 runner 镜像预装的 SDK（`/usr/local/lib/android/sdk`），
  自己把 `ANDROID_HOME`/`ANDROID_SDK_ROOT` 写进 `$GITHUB_ENV`，
  从 `find $SDK -name sdkmanager` 找 sdkmanager 并加进 `$GITHUB_PATH`
- **教训**：第三方 action 挂了不等于 SDK 不可用，先怀疑 action 兼容性（Node 24 强制升级）

### 10. 改 strings.xml 时字符串写到了 </resources> 外面
- **现象**：资源编译报 `junk after document element`
- **解决**：追加字符串必须先定位 `s.rindex('</resources>')` 再插入
- **教训**：改完立即用 `xml.etree.ElementTree.parse()` 校验

### 11. 重复的 string name
- **现象**：aapt2 报 duplicate resource
- **原因**：`inline_file_data` 上游已存在，汉化脚本又追加了一次
- **解决**：合并成一条，并写脚本检查 `[n for n in set(names) if names.count(n)>1]`

### 12. GitHub Actions 日志接口拿不到
- **现象**：`GET /actions/runs/<id>/logs` 返回 403 `Must have admin rights`
- **解决**：在 workflow 里加 `Report failure` 步骤，把错误行用 `::error::` 打成 annotation，
  再用公开的 `/check-runs/<id>/annotations` 接口读取

## 汉化要点

1. `main/src/main/res/values-zh-rCN/strings.xml` 是主汉化文件，需与 `values/strings.xml` 条目一一对应
2. 布局里不要留 `android:text="英文"`，全部换成 `@string/xxx`
3. 代码里 `setTitle("...")` / `Toast.makeText(..., "...")` 也要换资源，`setPositiveButton` 没有资源重载，用 `getString(R.string.x)`
4. 校验脚本：条目数量一致、`%s` 占位符一致、无未转义单引号、无重复 name、XML 可解析

## 待验证的坑

- [ ] GitHub Actions 能否正常拉取 submodule
- [ ] 签名配置在 CI 中如何注入
- [ ] NDK 编译在 CI 中是否顺利

## 经验总结

1. **先查默认分支** — `curl https://api.github.com/repos/OWNER/REPO | grep default_branch`
2. **优先 git clone** — 比 ZIP 下载更可靠，自动处理 submodule
3. **CI 优先** — 本地环境受限时，直接上 GitHub Actions
4. **临时文件隔离** — 所有调试文件放 `tmp/`，不污染仓库