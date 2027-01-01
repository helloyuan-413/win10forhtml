# Win10 离线版 · 开发者文档

> 适用对象：维护与二次开发 `/workspace/Win10_Offline.html` 的开发者、为该系统编写自定义模拟软件的开发者。
> 代码内核版本：`DESKTOP_BUILD = 2027.01.01.1` ｜ 文档日期：2027-01-01
> 制作模拟软件请先看配套 Skill：`/workspace/win10-offline-app-builder/SKILL.md`

---

## 1. 总览与运行机制

`Win10_Offline.html` 是**单个离线 HTML 文件**，双击以 `file://` 直接开机，不需要服务器、登录、Token、安装包或本机服务。

| 机制 | 说明 |
|---|---|
| `/api/*` 拦截 | 运行时把 `fetch('/api/...')` 与同源请求拦截到本地内核（`/tmp/pyodide_build/offline_runtime.js` 编译内嵌），实现文件、安装包、权限、系统设置等接口 |
| 持久化 | 文件系统、KV、权限、设置全部落在浏览器 **IndexedDB**；`window.__offlineAPI.persistNow()` 等待事务完成并回读校验 |
| 应用窗口 | 软件一律以 `iframe srcdoc` 内嵌代码运行（`__offlineAppSrcdoc` 取源码），不通过 HTTPS 或 `/api/files/raw` 外链加载；srcdoc 为 opaque origin，桥接靠注入脚本 + `postMessage` |
| 图标体系 | 全站内联 SVG（`SVG_ICONS`，39 个键）与 `data:image/*`，无 emoji 字体依赖 |
| 版本与设置 | `DESKTOP_BUILD` 为内核版本；所有设置集中在 `C:/Windows/win10_settings.json`（C 盘唯一放行可写文件），进入时读取、改动时立即写回并回读校验 |

核心全局对象与事件：

| 名称 | 用途 |
|---|---|
| `window.__offlineAPI` | 底层离线内核原语（见 3.4） |
| `window.__offlineAppSrcdoc(scope, rel)` | 取已安装应用入口 HTML 原文用于 `srcdoc` |
| `window.__offlineOpenFile(scope, rel)` | 按文件类型在桌面内打开 |
| `window.win10Cloud` | 云账户 SDK 对象（离线版无云端服务，见 4.4） |
| `win10:fschange` | 文件系统变更事件，`window.addEventListener('win10:fschange', ...)` |

---

## 2. 虚拟磁盘与路径模型

| 盘符 | 内部 scope | 用途 | 应用权限 |
|---|---|---|---|
| `C:` | `system` | 系统盘（含 `Windows/win10_settings.json`） | 始终**只读**；应用不可写，设置仅由桌面自身写回 |
| `D:` | `private` | 桌面用户文件 | 越权读写需 `read_all_files` / `write_all_files` |
| `Z:` | `apps` | 已安装应用目录；`<pkg>/content/` 为程序，`<pkg>/data/`、`sdcard/` 为私有数据 | `<pkg>/` 内免授权；跨包/根目录需权限 |
| `P:` | `public` | 公共盘 | 越权读写需权限 |

路径归一：`resolvePath` / `normScope` 把 `D:/a.txt`、`D:\a.txt`、`{scope:'private', path:'a.txt'}` 统一为 `{sc, rel}`；`D:/apps/xxx` 会重定向到 `Z:/xxx`。

---

## 3. 自定义函数速查

### 3.1 注入到 EXE / 内嵌 HTML 软件窗口的全局函数

`__openhtmlBootstrap` 与 `__appLauncherBootstrap` 在 `srcdoc` 头部注入，软件内直接 `await` 调用：

| 函数 | 说明 |
|---|---|
| `listFiles(path)` | 列目录；支持 `'D:/dir'` 或 `{scope,path}` |
| `readFile(path)` | 读文本 |
| `readFileB64(path)` | 读二进制，返回 `data:` URL |
| `readFileB64Info(path)` | 读二进制完整信息 |
| `writeFile(path, content)` | 写文本，自动创建父目录 |
| `writeFileB64(path, b64)` | 写 base64 二进制 |
| `deleteFile(path)` | 删除文件 |
| `mkdir(path)` | 建文件夹 |
| `exists(path)` | 路径是否存在 |
| `openhtml(pkg)` / `open_html(pkg)` | 按包名打开另一软件；`openhtml('--list')` 列出已注册包名 |
| `listApps()` | 返回已安装应用包名数组（需 `list_apps` 权限） |
| `closeSelf()` | 关闭自身窗口 |
| `renamePackage(oldPkg, newPkg)` | 迁移并修改应用包名 |
| `background.run()` / `restore()` / `stop()` / `isRunning()` | 后台运行控制（需 `background_run` 权限） |
| `isBackground()` | 自身是否处于后台 |

### 3.2 `win10App` 应用桥（MIS / EXE 通用，推荐）

由 `makeAppApi(pkg, appName)` 生成，包含：

| 成员 | 说明 |
|---|---|
| `win10App.app` | `{ pkg, name }` |
| `win10App.files.list / read / readB64 / write / remove / mkdir / exists` | 文件桥；参数支持盘符字符串或 `{scope, path, content, content_b64}` |
| `win10App.files.readShared(a)` | **阅后即焚**读取被拖拽分享的文件（文本返回 `{kind:'text', content}`，二进制 `{kind:'binary', raw_url}`），同时删除分享记录 |
| `win10App.requestPermission(perm)` | 申请权限，返回 `Promise<boolean>`；三态 `allow/ask/deny` |
| `win10App.hasPermission(perm)` | 仅查询，不弹窗 |
| `win10App.onShare(cb)` | 注册分享监听；注册时自动补送「未阅分享」，返回取消函数 |
| `win10App.getSharedFiles()` | 查询待阅分享列表 `[{scope,path,name}]` |
| `win10App.background.{run,restore,stop,isRunning}` / `isBackground()` | 后台运行控制 |
| `win10App.ui.openWindow({id,title,html,width,height})` | 创建普通窗口（非模态遮罩），返回 `{id, element, close()}` |
| `win10App.ui.closeWindow(id)` / `closeSelf()` | 关闭子窗口或自身主窗口 |
| `win10App.ui.openhtml(pkg)` / `listApps()` | 召唤其它应用 / 列应用 |
| `win10App.cloud` | 云账户 SDK（离线版不可用，见 4.4） |

**权限常量（4 种）**：`read_all_files`（读自身目录以外文件）、`write_all_files`（写/删自身目录以外文件，C 盘除外）、`background_run`（后台运行）、`list_apps`（`listApps`）。免授权：接收拖拽分享文件、读写 `Z:/<pkg>/` 自身目录。

**底层 postMessage 协议**：软件发 `{source:'win10-app', reqId, pkg, type:'file'|'perm'|'bg'|'app', ...}`，桌面回 `{source:'win10-desktop', reqId, ok, result, error}`；桌面推送分享 `{source:'win10-desktop', type:'share', file}`。

### 3.3 桌面内核全局函数（宿主内部 / 开发者调试）

| 函数 | 说明 |
|---|---|
| `createWindow(id, title, html, w, h, opts)` | 创建系统普通窗口，登记到 `openWindows` |
| `closeWindow(id)` / `openApp(id)` | 关闭 / 打开内置应用 |
| `openhtml(pkg, opts)` | 按包名打开 EXE/内嵌 HTML 或已安装 `.mis` 软件 |
| `openAppWindow(name, pkg, src, opts)` / `openHtmlAppWindow(pkg, name, html, opts)` | 软件窗口装载与引导脚本注入 |
| `runInstalledApk(scope, path)` / `runInstalledApkForPkg(pkg)` | 运行已安装包（按 `meta.json` 的 `package` 匹配） |
| `storeItems()` / `storeInstall(it)` / `storeOpen(it)` / `storeRender()` | 商店清单、安装（保留数据）、打开、渲染 |
| `detectPackageName(html, fallback)` / `registerHtmlApp(pkg, name, scope, rel)` | 从 `<meta name="package">` 识别并注册 EXE 包名，同步写入 C 盘 `exeApps` |
| `unregisterHtmlAppByRel(scope, rel)` / `reregisterHtmlAppAt(scope, rel)` | 删除/回收/移动/重命名 EXE 时注销包名并关闭窗口；路径变更时保持包名重注册 |
| `parseDriveArg(s)` / `resolvePath(sc, rel)` / `normScope` / `cleanRel` / `key` | 路径与作用域工具 |
| `appFileOp(pkg, appName, op, arg)` | 应用文件操作与权限闸门 |
| `ensurePermission(pkg, perm, appName)` / `hasPerm(pkg, perm)` / `guardedListApps` | 权限申请、查询、应用列表闸门 |
| `sysSettingsWrite(data)` / `loadSysSettings()` | C 盘设置文件串行写（等待落盘 + 回读校验）/ 启动读取 |
| `KV.get(k, def)` / `KV.set(k, v)` | 写入 `C:/Windows/win10_settings.json` 的 `kv` 字段 |
| `showToast(text, ms)` / `notifyFsChanged()` | 系统提示 / 广播 `win10:fschange` |
| `showCreateMenu(scope, dir, node)` / `showDesktopContext(x,y)` / `showFileContext(...)` | 新建与右键菜单 |
| `openCmdShell(autorunFile, forceNew, scope)` | 打开 CMD Shell（可自动执行文件） |
| `openGraphicsWindow(name, lang, content)` | 打开 Python 图形窗口（canvas 680×480） |
| `openSettings(tab)` / `openPersonalize()` / `openPermissionSettings()` | 设置窗口（`perm`、`personalize` 等标签） |
| `openTaskManager()` / `openSms()` / `openAppStore()` | 任务管理器 / 短信 / 商店 |
| `enterBackground(pkg)` / `restoreBackground(pkg)` / `stopBackground(pkg)` | 后台隐藏、托盘恢复、结束 |
| `showTrayContext(x,y,appId,st,isBackground)` | 托盘右键菜单（显示窗口 / 关闭窗口） |
| `notifyShare(pkg, file)` / `loadAppShares(pkg)` | 分享事件推送与待阅队列 |
| `exportFile(scope, path, isDir)` / `uninstallApp(a)` | 导出文件 / 卸载应用 |
| `openCloud()` | 离线版提示「无云账户，文件和数据均保存在本机」 |

### 3.4 `window.__offlineAPI`（底层离线内核原语）

`getState()`、`blobURL`、`b64dec`、`b64enc`、`txt2b64`、`b642txt`、`inflateRawJS`、`guessMime`、`normScope`、`cleanRel`、`key`、`parentOf`、`listDir`、`writeFile`、`mkdir`、`readText(sc, rel)`、`readBytes(sc, rel)`、`kvGet`、`kvSet`、`cacheGet`、`cachePut`、`aiCfg`、`persistNow`。

---

## 4. 开发者工具

### 4.1 CMD Shell（真实运行环境，非模拟终端）

入口：桌面右键「打开 CMD Shell」、开始菜单、或 `openCmdShell()`。顶部显示「离线 Linux · 官方 CPython 3.13.2 + Clang 20」。

| 类别 | 命令 |
|---|---|
| 文件 | `ls cd pwd cat echo touch mkdir rm rmdir cp mv find tree` |
| 文本 | `grep head tail wc sort uniq sed diff` |
| 系统 | `uname whoami hostname date env export alias history which du df` |
| Python | `python3` / `python`（Pyodide 官方 CPython 3.13.2，343 个官方包）、`pip install 包名`、`pip install D:/xxx.whl`、`pip config list\|set`，默认清华源，可联网装包并缓存 |
| C/C++ | `g++` / `gcc` / `clang++ 源码.cpp [-o 程序.wasm]`、`./程序.wasm`（Clang 20 + WASI，unpkg/jsdelivr 加载） |
| JS / 网络 | `node`（浏览器 JS）、`curl` / `wget`（联网下载，目标需允许 CORS） |
| 软件 | `openhtml "com.app"` / `open_html "com.app"` / `openhtml --list` |
| Shell 特性 | 管道 `\|`、重定向 `> >>`、`&&`、`;`、Tab 补全、Ctrl+C/L/U/A/E、别名 `ll la cls py python`、历史上下键 |

内置「清屏」「已装库」按钮；`help` 输出完整命令表。

**图形窗口**：Python 代码使用 `turtle` / `pygame` / `tkinter` / `canvas` 绘图时，由 `openGraphicsWindow` 打开 720×540 的 canvas 窗口（680×480 画布，含「▶ 运行」按钮与错误输出），通过 `window.__turtleReset` / `__turtleClear` / `__turtleBg` / `__turtleLine` 等桥接函数绘制。

### 4.2 文件、安装包与分享工具

- **资源管理器**：四盘浏览、新建文件/文件夹/URL、导入本地文件、重命名、删除、导出、拖拽文件到应用图标分享、拖拽文件到文件管理器直接打开。
- **安装包**：**仅支持 `.mis`**（ZIP，入口候选 `index.html`、`main.exe`、`main.py` 等，图标候选 `icon.png`/`icon.jpg`/`logo.png`/`favicon.ico`），`.apk` / `.hk` / 其它后缀一律拒装（双击提示且 `/api/apk/install` 返回错误）与 `.exe` 内嵌 HTML（`<meta name="package" content="com.app">`，双击注册包名，删除后自动注销）；安装/升级只替换 `apps/<pkg>/content/`，**保留 `data/`、`sdcard/`、存档与隐藏标记**；支持卸载、修改包名并迁移数据。
- **分享**：拖文件/存档到应用图标 = 一次性共享路径（不复制源文件）；应用用 `win10App.onShare` 监听、`readShared` 读完即删；未打开时错过的分享在打开后补送，刷新后只补送未阅项。
- **回收站**：删除项自动压缩、显示占用条、可恢复/清空。

### 4.3 系统管理与监控

- **应用商店**：`win10StoreData` JSON 清单内嵌（`id/name/file/pkg/desc/icon/b64`），支持安装、打开、卸载、升级检测与数据保留。
- **设置**：`perm` 标签列出每个应用所需权限与状态（始终允许 / 始终拒绝 / 每次询问），一列可折叠展开；`personalize` 标签调节标题栏样式（毛玻璃 / 白色框）与透明度滑块；底部显示 `DESKTOP_BUILD` 与「从 C 盘重读设置」。
- **后台运行 / 托盘**：非 emoji 锁图标；左键任意位置只恢复窗口，右键菜单「显示窗口 / 关闭窗口」。
- **任务管理器**：CPU / 内存 / 存储 / GPU 实时曲线与占用条；底部任务栏与托盘以应用图标（SVG 或 `/api/apk/icon`）显示。
- **短信 / 记事本 / 计算器**：本地收件箱 + 附件拖拽、离线记事、即点即算。

### 4.4 云账户 SDK（离线版状态）

`cloudApi`（`window.win10Cloud`）提供 `register`、`login`、`logout`、`getCurrent`、`getAppData`、`setAppData`，并挂载到 `makeAppApi().cloud`。**离线版没有后端云账户服务**：`openCloud()` 明确提示「离线版无云账户，文件和数据均保存在本机」；开发离线软件请以 `Z:/<pkg>/data/` 存档为准，不要依赖 `cloud.*` 成功返回。

### 4.5 图标系统

`SVG_ICONS`（39 个内联 SVG，位于 `Win10_Offline.html` 约 2092 行）：`archive back book browser calculator check cmdshell coffee doc download folder gear globe gzip image js link lock music notepad package palette paperclip phone python receipt recycle refresh robot send shell sms store taskmgr trash upload warn windows`。另有 `NM_ICON_SVG`、`appIconHTML(appId, st)`、`fileEmoji(name, isDir)`（按扩展名返回 SVG）。新增图标请继续用内联 SVG，不要引入 emoji。

---

## 5. 应用打包规范

```
com.demo.app.mis  (ZIP)
├── index.html        # 必须含 <meta name="package" content="com.demo.app">
├── icon.png          # 可选，256×256 PNG，也支持 icon.jpg / logo.png / favicon.ico
└── assets/...        # 可选，必须内联或相对引用且能被 srcdoc 内嵌读取
```

安装后：`Z:/<pkg>/content/` 为程序目录，`Z:/<pkg>/meta.json` 记录 `{package, source, installed_at, installed_at_str, files, entry, kind}`，`Z:/<pkg>/app.mis` 保存安装包原件，`Z:/<pkg>/data/`、`sdcard/` 为应用私有存档区。

包名推断：`AndroidManifest.xml` → HTML/EXE 的 `meta name="package"` / `data-package` / `var PACKAGE` → 文件名。

详细模板、API 示例与验证清单见 `win10-offline-app-builder/SKILL.md`。

---

## 6. 版本、设置与更新同步规则

1. **代码版本**：`DESKTOP_BUILD`（当前 `2027.01.01.1`），写入 `C:/Windows/win10_settings.json` 的 `build` 字段并在设置页底部显示。
2. **单一权威设置**：`C:/Windows/win10_settings.json` 保存 `perms`、`asked`、`title_style`、`title_alpha`、`kv`、`exeApps`（EXE 包名注册表）、`build`、`version`、`seq`、`updated`；`sysSettingsWrite()` 串行写、等待 IndexedDB 落盘并回读校验；C 盘其余路径与其余文件只读。
3. **宣传视频同步（长期约定）**：**每一次代码更新**（`DESKTOP_BUILD` 变更或新增功能/修复）都必须把该次**代码更新内容**写进 `Win10_离线版_宣传视频.mp4` 的「代码版本更新记录」段落，并**标明对应的代码版本号**；不是记录视频自身的改动。
   - 更新条目与规则数据：`promo_updates.json`
   - 渲染：`make_bgm.py`（BGM 不足按整拍循环 + 首尾淡入淡出）→ `render_promo_v4.py`（115 BPM 踩拍、线性不重复、平滑跟随鼠标、16:9、游戏最大化/工具不最大化、真实录屏与截图）
   - 维护约定同步写在 `/workspace/CHANGELOG.md` 顶部。

---

## 7. 调试与回归验证

以 `file://` 打开宿主（Chromium 需加 `--allow-file-access-from-files` 以模拟真实桌面环境）：

```python
import asyncio
from playwright.async_api import async_playwright

async def main():
    async with async_playwright() as pw:
        ctx = await pw.chromium.launch_persistent_context(
            './profile_dev', headless=True,
            args=['--no-sandbox','--disable-gpu','--allow-file-access-from-files'],
            viewport={'width':1920,'height':1080})
        p = ctx.pages[0] if ctx.pages else await ctx.new_page()
        errs = []; p.on('pageerror', lambda e: errs.append(str(e)))
        await p.goto('file:///workspace/Win10_Offline.html', wait_until='load')
        await p.wait_for_function("document.querySelectorAll('#icons .icon').length>0", timeout=60000)
        await p.evaluate("async()=>{for(const it of storeItems()) await storeInstall(it);}")
        print('errors:', errs)
        await ctx.close()
asyncio.run(main())
```

必查项：JS 语法 `node --check`、无 emoji 图标残留、无字符串泄漏、权限「始终允许」写入 C 盘并清空 localStorage 后仍生效、商店重装保留存档、分享与后台托盘可用。

---

## 8. 文件索引

| 文件 | 说明 |
|---|---|
| `/workspace/Win10_Offline.html` | 单文件离线版成品（内核 `DESKTOP_BUILD`） |
| `/workspace/win10-offline-app-builder/SKILL.md` | 给 AI 的模拟软件制作 Skill（已安装至 `~/.codebuddy/skills/`） |
| `/workspace/WIN10_OFFLINE_DEV.md` | 本文档 |
| `/workspace/CHANGELOG.md` | 功能更新日志与宣传视频维护约定 |
| `/workspace/Win10_离线版_宣传视频.mp4` | 离线版宣传视频（含代码版本更新记录） |
| `/workspace/index.html`、`win10.py` | 联网版前后端（对照实现） |
