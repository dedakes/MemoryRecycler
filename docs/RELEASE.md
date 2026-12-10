# 发版清单

1. 改版本号（四处）：`src/Core/Models.cs` 的 `RuntimeInfo.Version`、`src/AssemblyInfo.cs`、`MemoryRecycler.csproj`、`build.ps1` 的 `-Version` 默认值。
2. 更新前端：`wwwroot/index.html` 的版本号与 `?v=` 参数、`wwwroot/js/app.js` 的 `CHANGELOG` 首条。
3. 构建：`pwsh -File build.ps1 -Version x.y.z`。
4. 归档到本地：安装版 exe 进 `桌面\MemoryRecycler\安装版`，便携 zip 进 `便携版`，说明 txt 进 `使用说明`（长期保留版另存一份到 `长期保留\v<x.y.z>`）。
5. 上传 `dist/MemoryRecycler-Setup-v<x.y.z>.exe` 与 `dist/MemoryRecycler-v<x.y.z>-portable.zip`，记录直链。
6. 更新 `version.json`：`version`、`url`、`portableUrl`、`sha256`（小写）、`size`、`notes`、`publishedAt`。
7. 改 README：
   - 「下载（最新版）」表换成新版本链接；
   - 把上一版追加到「历史版本」表首行（版本号 + 日期 + 安装/绿色/源码链接）；
   - 「历史版本」表超过 10 条时删掉最旧一行；
   - 「长期保留稳定版」表只在指定留档时新增行，不参与 10 条上限，也不因出新版而删除。
8. 提交并推送 `version.json` 与 `README.md`；jsDelivr 有分钟级缓存，客户端会取多镜像中最高版本，不影响生效。
9. 自测：旧版本启动 15 秒后应弹出更新气泡，点击后自动下载安装并重启到新版本。
