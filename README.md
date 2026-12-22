# 光点音乐发布页

这里只放安装包、远程策略和维护说明，不放源码。

## 远程策略

App 发布版会读取本仓库 `main` 分支的 `policy.json`（备用地址为 jsDelivr 和 Release 附件）：

- 强制下线：把 `"killSwitch"` 改成 `true`
- 强制更新：把 `"minVersionCode"` 改成新的 `versionCode`，并填写 `"downloadUrl"`
- 提示文案：修改 `"message"`

在 GitHub 网页直接编辑 `policy.json` 即可，不需要重新发版 App。修改 Release 附件仅作为备用路径，日常管理以 `main` 分支文件为准。

测试版不读取远端策略，只在设置页使用本地模拟开关。