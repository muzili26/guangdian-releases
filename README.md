# 光点音乐发布页

这里只放安装包、远程策略和维护说明，不放源码。

## 远程策略

App 发布版固定读取**最新 Release 里的附件 `policy.json`**：

https://github.com/muzili26/guangdian-releases/releases/latest/download/policy.json

管理方式：在 GitHub 网页进入最新 Release → 编辑 Release → 删除旧的 `policy.json` → 上传新的 `policy.json`（或新建一个 Release 并附上 `policy.json`）。不需要重新发版 App。

常用修改：

- 强制下线：`"killSwitch": true`
- 强制旧版本更新：把 `"minVersionCode"` 改成新的 `versionCode`，并填写 `"downloadUrl"`
- 提示文案：修改 `"message"`

注意：`main` 分支的 `policy.json` 只作为同步留档，不作为 App 读取来源，避免 CDN 缓存不一致。

测试版不读取远端策略，只在设置页使用本地模拟开关。