# MemoryRecycler

Windows 内存回收与后台守护工具。原生 WinForms 外壳 + 内嵌 WebView2 面板，运行期间按策略回收后台/闲置进程的工作集与待机缓存；退出即停，不装服务、不注入、不留系统级持久改动。

- 当前版本：**v1.9.3**
- 适用系统：Windows 10 / 11 x64
- 依赖：.NET Framework 4.8（Win10 1903+ 自带）、Microsoft Edge WebView2 Runtime（缺失时自动回退系统浏览器）

## 下载（最新版）

| 版本 | 说明 | 链接 |
| --- | --- | --- |
| 安装版 v1.9.3 | 释放到 Program Files，带开始菜单/卸载入口 | https://aka.doubaocdn.com/s/yAsyF8GU1M |
| 绿色版 v1.9.3 | 解压即用，不写注册表安装项 | https://aka.doubaocdn.com/s/GUcV336B3p |
| 完整源码 v1.9.3 | src + wwwroot + installer + 构建脚本 | https://aka.doubaocdn.com/s/KIez2c5GcN |

校验值（与 `version.json` 一致，可用 `certutil -hashfile 文件名 SHA256` 核对）：

```
安装版 SHA256  018DD17484D4B8ED6429E3BFA655769C86335C95FFE2CD8CECA6799C3C0FF6C0
安装版 大小      829952
绿色版 SHA256  326E720B54777A1CA45304FBD2955880AD8A743D22C031D95C19E086DF6F8DFE
绿色版 大小      427900
```

> 安装包未做代码签名，Windows SmartScreen 可能提示“已保护你的电脑”，需点“更多信息 → 仍要运行”。程序会请求一次管理员权限（回收其他进程工作集必须），授权后运行期间不再确认。

## 长期保留稳定版

手动指定长期留档的版本，不受下方历史版本十份上限约束，作为稳定回退基点长期保存。

| 版本 | 日期 | 说明 | 安装版 | 绿色版 |
| --- | --- | --- | --- | --- |
| v1.9.2 | 2026-12-09 | 首个完整跑通发布链路的稳定基点（自更新 + 多镜像清单 + SHA256 校验） | https://aka.doubaocdn.com/s/aIU8LOJtS9 | https://aka.doubaocdn.com/s/PhjxIfmNkz |

> v1.9.2 已归入长期保留区，不再重复列入历史版本表，也不占用十份名额。

## 历史版本

已发布过的版本归档，供临时回退。**最多保留 10 份，超出时自动删除最旧的一版**（长期保留版不占名额）。

| 版本 | 日期 | 安装版 | 绿色版 | 源码 |
| --- | --- | --- | --- | --- |
| v1.9.0 | 2026-12-09 | https://aka.doubaocdn.com/s/kt5FlRbeKP | https://aka.doubaocdn.com/s/VkNznx4jwB | https://aka.doubaocdn.com/s/a2gLKbxtDo |

> v1.9.1 为本地中间版本，未对外发布，不列入归档。

## 功能

- **实时仪表盘**：物理内存 / 提交内存、可用容量、运行时长、管理员与特权状态。
- **手动回收**：智能回收（后台工作集 + 低优先级待机列表）、仅后台工作集、低优先级待机缓存、全量待机缓存、刷新已修改页，以及一键全量清理（物理页合并 → 清空工作集 → 写回修改页 → 修剪文件缓存 → 清空待机列表）。不结束进程、不删用户文件。
- **自动守护**：按占用阈值 / 可用内存阈值触发，带冷却时间与前台程序、活跃 CPU、白名单等多重跳过条件。
- **进程内存页**：按工作集排序查看进程，支持单进程精简。
- **电竞专区（巡航）**：进入游戏会话时临时保护启动器、加速器、通话/音频程序，并把闲置后台窗口挂起，退出即全部恢复。
- **运行日志**：全部动作可追溯，日志落在程序目录或 `%LocalAppData%\MemoryRecycler`。
- **内置自更新**：启动 15 秒后静默检查一次；托盘菜单“检查更新”与面板版本号下拉里的“检查更新”可手动触发，下载后自动静默升级并重启。

## 自更新协议

客户端按顺序尝试以下地址，任一成功即用（每次请求带时间戳参数，绕过 CDN 缓存；每个地址失败重试一次，单次超时 6 秒）。若某份清单显示“已是最新”，会继续比对后续镜像，取版本号最高的结果，避免旧缓存造成漏更新：

1. `https://gh-proxy.com/https://raw.githubusercontent.com/dedakes/MemoryRecycler/main/version.json`
2. `https://fastly.jsdelivr.net/gh/dedakes/MemoryRecycler@main/version.json`
3. `https://gcore.jsdelivr.net/gh/dedakes/MemoryRecycler@main/version.json`
4. `https://raw.githubusercontent.com/dedakes/MemoryRecycler/main/version.json`
5. `https://ghproxy.net/https://raw.githubusercontent.com/dedakes/MemoryRecycler/main/version.json`

全部地址都不可达时，客户端会退回上次成功获取并保存在本地的清单，仍能在界面里提示有新版本并给出下载地址。

清单格式：

```json
{
  "version": "1.9.3",
  "url": "安装包直链",
  "portableUrl": "绿色版 zip 直链",
  "sha256": "安装包 SHA256（强校验）",
  "size": 829952,
  "portableSha256": "绿色版 zip SHA256（强校验）",
  "portableSize": 427900,
  "notes": "更新说明，显示在确认框里",
  "pageUrl": "下载页",
  "publishedAt": "2026-12-10",
  "mandatory": false
}
```

下载完成后先核对大小再核对 SHA256，任一项不符即删除文件并重试一次。升级策略：已安装版（注册表 `InstallLocation` 与本程序目录一致）调用安装包 `/S` 静默覆盖安装，**沿用原安装目录**，不会另装一份；绿色版下载 zip、解压到独立临时目录，由批处理脚本等待进程退出后就地覆盖文件并重新启动。

## 发布新版本

```powershell
# 1. 改版本号：src\Core\Models.cs、src\AssemblyInfo.cs、MemoryRecycler.csproj、build.ps1 默认值
pwsh -File build.ps1 -Version 1.9.4
# 2. 上传 dist 里的 Setup.exe 与 portable.zip，拿到直链
# 3. 改 version.json：version / url / portableUrl / sha256 / size / portableSha256 / portableSize
# 4. 更新 README 的下载表与历史版本表（超过 10 份删最旧）
# 5. 提交 version.json 与 README
```

## 从源码构建

不需要 Visual Studio 或 .NET SDK，用 Windows 自带的 `csc.exe`：

```powershell
pwsh -File build.ps1 -Version 1.9.3
```

产物写入 `dist\`：绿色版 zip、安装包 exe、源码 zip、`SHA256SUMS.txt`。

编译前需自备以下二进制（体积原因未入库）：

- `lib\webview2\` 下的 `Microsoft.Web.WebView2.Core.dll`、`Microsoft.Web.WebView2.WinForms.dll`、`WebView2Loader.dll`（来自 NuGet 包 `Microsoft.Web.WebView2`）
- `src\app.ico`（可用 `tools\make-icon.ps1` 重新生成）

## 源码

仓库内为项目说明、更新清单与发版文档；完整可编译工程打包在上方“完整源码”链接中（含 src / wwwroot / installer / tools / build.ps1 与三个 WebView2 dll）。

想把完整源码搬进仓库，解压后在本目录执行：

```powershell
git init && git add . && git commit -m "v1.9.3"
git remote add origin https://github.com/dedakes/MemoryRecycler.git
git push -u origin main --force
```

## 目录结构

```
src/            主程序（Program、Core、UI、Web）
wwwroot/        前端面板（index.html、css、js）
installer/      安装器独立工程（内嵌 payload.zip）
tools/          图标生成等辅助脚本
build.ps1       一键构建
```

## 已知限制

- 未签名，SmartScreen 与部分杀软（360、火绒）会对“未签名 + 需管理员 + 操作其他进程”的组合告警；代码全部公开可审计。
- 仅支持 x64；依赖 .NET Framework 4.8，Win7/8 需自行安装。
- 本地面板仅监听 `127.0.0.1:17891`（端口占用自动向后顺延），不对外网开放。

## 许可

MIT，详见 [LICENSE](LICENSE)。回收思路参考 [Pavise-Game](https://github.com/dulaiduwang003/Pavise-Game)（GPL-3.0），未复制其源码。
