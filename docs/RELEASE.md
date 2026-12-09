# 发版清单

1. 改版本号（四处）：`src/Core/Models.cs` 的 `RuntimeInfo.Version`、`src/AssemblyInfo.cs`、`MemoryRecycler.csproj`、`build.ps1` 的 `-Version` 默认值。
2. 更新前端：`wwwroot/index.html` 的版本号与 `?v=` 参数、`wwwroot/js/app.js` 的 `CHANGELOG` 首条。
3. 构建：`pwsh -File build.ps1 -Version x.y.z`。
4. 上传 `dist/MemoryRecycler-Setup-v<x.y.z>.exe` 与 `dist/MemoryRecycler-v<x.y.z>-portable.zip`，记录直链。
5. 更新 `version.json`：`version`、`url`、`portableUrl`、`sha256`（小写）、`size`、`notes`、`publishedAt`。
6. 提交并推送；jsDelivr 有分钟级缓存，可等待或在 README 中提示用户稍后重试。
7. 自测：旧版本启动 15 秒后应弹出更新气泡，点击后自动下载安装并重启到新版本。
