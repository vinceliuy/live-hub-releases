# live-hub-releases

`live_hub`（直播聚合）的**安装包发布源**，源码不在这个仓库。

App 内「设置 → 版本 → 检查更新」会读这里的 latest release：

- `live-hub-<版本>-macos.zip`：macOS 版（.app 打包）
- `live-hub-<版本>-windows.zip`：Windows 版（可选）

每个资产都带 GitHub 计算的 `sha256` 摘要，客户端下载后会逐字节校验。
关注列表保存在数据目录（macOS `~/Library/Application Support/live_hub`），
覆盖安装不会丢失。
