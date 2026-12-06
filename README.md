# OpenVPN Android Custom

基于 [ics-openvpn](https://github.com/schwabe/ics-openvpn) 自定义界面的 OpenVPN Android 客户端。

## 构建方式

使用 GitHub Actions 云端构建（x86-64），无需本地环境。

1. Fork 或推送代码到仓库
2. Actions 自动触发构建
3. 在 Actions → Artifacts 下载 APK

## 界面修改

布局文件：`ics-openvpn/main/src/ui/res/layout/`

## 文档

- [约束文档](docs/CONSTRAINTS.md)
- [AI交接文档](docs/AI_HANDOFF.md)
- [避坑文档](docs/PITFALLS.md)