# 光点音乐发布页

这里只放安装包、远程策略和维护说明，不放源码。

## 远程策略

App 发布版读取 `main` 分支的 `policy.json`（GitHub Pages 地址，raw 作为备用）：

https://muzili26.github.io/guangdian-releases/policy.json

在 GitHub 网页直接编辑仓库里的 `policy.json` 即可，不需要重新发版 App；Pages 通常几十秒内更新。

常用修改：

- 强制下线：`"killSwitch": true`
- 强制旧版本更新：把 `"minVersionCode"` 改成新的 `versionCode`，并填写 `"downloadUrl"`
- 提示文案：修改 `"message"`

测试版不读取远端策略，只在设置页使用本地模拟开关。