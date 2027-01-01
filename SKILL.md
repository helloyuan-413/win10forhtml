---
name: win10-offline-app-builder
description: 制作可在《Win10 离线版》单文件桌面（Win10_Offline.html）中安装、打开与联网/离线运行的自定义模拟软件。适用于写 .mis 安装包（仅 .mis 可安装，.apk / .hk 等后缀一律拒装）、.exe 内嵌 HTML 软件、商店内嵌应用，调用 win10App 文件桥、openhtml/ listApps 应用召唤、权限申请、后台运行、拖拽分享与存档持久化。触发词：做模拟软件、写 MIS 应用、打包 APK、Win10 离线版应用、内嵌软件、openhtml、win10App、自制应用。
version: "1.0.0"
author: "WorkBuddy"
created: "2027-01-01"
updated: "2027-01-01"
---

# Win10 离线版 · 模拟软件制作 Skill

本 Skill 指导 AI 编写**能直接安装进 `/workspace/Win10_Offline.html` 并运行**的自定义模拟软件。目标用户设备可能是学习平板或无彩色 emoji 字体的环境，所有产物必须严格遵守下列平台约束。

## 一、平台硬约束（违反即不可用）

1. **纯离线单文件**：宿主是 `file://` 打开的 `Win10_Offline.html`，无服务器、无登录、无 Token、无 HTTPS 外链资源。软件代码、图标、静态资源必须内嵌在安装包或 HTML 内，禁止 `<script src="https://...">`、外链字体、外链图片。
2. **一律内嵌框架运行**：软件窗口是 `iframe srcdoc`（opaque origin `null`），**不能直接访问 `window.parent` 的函数/变量**，必须通过注入的 `win10App` 桥或 `postMessage` 与桌面通信。
3. **图标一律内联 SVG**：禁止任何 emoji 字符作为图标（学习平板可能显示方块）。可用桌面内置 `SVG_ICONS` 的 39 个键：`archive back book browser calculator check cmdshell coffee doc download folder gear globe gzip image js link lock music notepad package palette paperclip phone python receipt recycle refresh robot send shell sms store taskmgr trash upload warn windows`。安装包图标用 `icon.png` / `icon.jpg` / `logo.png` / `favicon.ico`。
4. **虚拟磁盘与权限**：
   - `C:` = `system`（系统盘，始终只读；唯一可写文件是 `C:/Windows/win10_settings.json`，应用不得写）
   - `D:` = `private`（桌面用户文件）
   - `Z:` = `apps`（已安装应用目录，`<pkg>/` 为该应用私有区）
   - `P:` = `public`（公共盘）
   - 应用在 `Z:/<pkg>/`（含 `data/`、`sdcard/`）内自由读写，**无需授权**；越出自身目录读写需申请权限；被拖拽分享的文件凭分享一次性直接读取，无需权限。
5. **持久化**：所有文件与状态保存在宿主 IndexedDB；`localStorage` 在 `file://` 下不可靠，软件存档应写 `Z:/<pkg>/data/`。
6. **窗口分类**：游戏类应用通常铺满窗口；设置/文件管理器/工具类保持普通窗口尺寸。软件内创建子窗口用 `win10App.ui.openWindow()`，不要用模态遮罩。

## 二、选对软件形态

| 形态 | 何时用 | 文件结构 |
|---|---|---|
| **`.mis` ZIP 包（唯一可安装后缀）** | 需要多文件（HTML+JS+CSS+图片），要进应用商店、可安装/卸载/升级且保留存档 | 必须保存为 `.mis`；`.apk` / `.hk` / `.zip` 等后缀不可安装，双击只会提示拒装。ZIP 根目录放 `index.html`（或 `content/index.html`），可选 `icon.png`、`manifest`/`meta.json` |
| **`.exe` 内嵌 HTML** | 单文件 HTML 软件，双击即注册包名，删除 / 回收 / 移动 / 重命名时自动注销包名 | 一个 `.html` 文本存为 `.exe`，内含 `<meta name="package" content="com.your.app">`；注册同步写进 `C:/Windows/win10_settings.json` 的 `exeApps` |
| **脚本包** | 想让 CMD Shell 执行 | ZIP 内含 `main.py` / `app.py` / `main.js` / `run.sh` 等入口 |
| **商店内嵌条目** | 要随宿主 HTML 一起分发、不依赖用户手动导入 | 在 `win10StoreData` JSON 数组中追加 `{id,name,file,pkg,desc,icon,b64}`，`b64` 为安装包 base64，`icon` 为 `data:image/...` |

**入口候选顺序**（`apkFindEntry`）：`index.html`、`index.htm`、`main.exe`、`app.exe`、`index.exe`、`run.exe`、`main.py`、`app.py`、`main.js`、`app.js`、`run.sh`、`main.sh`、`run.bat`，以及包内任意 `*.exe`。优先用 `index.html`。

**包名识别顺序**（`apkGuessPackage`）：`AndroidManifest.xml` → 入口 HTML/EXE 中的 `<meta name="package" content="...">` / `data-package` / `var PACKAGE` → 文件名。建议**同时**在 HTML 中声明 `<meta name="package" content="com.your.app">`，并让 `meta.json` 的 `package` 一致。

安装后目录为 `Z:/<pkg>/content/`，程序数据在 `Z:/<pkg>/data/`、`Z:/<pkg>/sdcard/`；更新或重装只替换 `content/`，**自动保留 data/ 与存档**。

## 三、应用内可用自定义函数（全部已注入）

### 1. 盘符直读函数（EXE / 内嵌 HTML 软件全局可用）

```js
await listFiles('D:/')                 // 列目录
await readFile('Z:/<pkg>/data/a.txt')  // 读文本
await readFileB64('D:/pic.png')        // 读二进制，返回 data URL
await writeFile('Z:/<pkg>/data/a.txt', '内容')   // 写文本，自动建父目录
await writeFileB64('Z:/<pkg>/data/x.bin', b64)   // 写 base64
await deleteFile('Z:/<pkg>/data/a.txt')
await mkdir('Z:/<pkg>/data')
await exists('Z:/<pkg>/data/a.txt')
await openhtml('com.other.app')        // 按包名召唤另一软件
await open_html('com.other.app')       // 别名
await listApps()                       // 返回已安装应用包名数组（需 list_apps 权限）
await closeSelf()                      // 关闭自身窗口
await renamePackage('com.old', 'com.new')
await background.run() / restore() / stop() / isRunning()
await isBackground()
```

### 2. `win10App` 桥接对象（MIS / EXE 通用，推荐）

```js
win10App.app                       // { pkg, name }
win10App.files.list(a)             // a 可为 'D:/dir' 或 {scope:'private',path:'dir'}
win10App.files.read(a)             // 返回文本内容
win10App.files.readB64(a)          // 返回 { data_url, ... }
win10App.files.write({scope:'apps', path:'<pkg>/data/a.txt', content:'...'})
win10App.files.write({scope:'apps', path:'...', content_b64:'...'})
win10App.files.remove(a) / mkdir(a) / exists(a)
win10App.files.readShared(a)       // 阅后即焚读分享文件 + 删分享记录
win10App.requestPermission(perm)   // 申请权限，Promise<boolean>
win10App.hasPermission(perm)       // 仅查询，不弹窗，Promise<boolean>
win10App.onShare(cb)               // 监听拖拽分享给本应用的文件；注册时补送未阅项，返回取消监听函数
win10App.getSharedFiles()          // 查询待阅分享列表
win10App.background.{run,restore,stop,isRunning}()
win10App.isBackground()
win10App.ui.openWindow({id,title,html,width,height}) // 返回 {id,element,close()}
win10App.ui.closeWindow(id) / closeSelf() / openhtml(pkg) / listApps()
```

四种可申请权限（三态 `allow | ask | deny`，持久化在 `C:/Windows/win10_settings.json`）：

| perm | 含义 |
|---|---|
| `read_all_files` | 读取自身 `Z:/<pkg>/` 以外所有磁盘 |
| `write_all_files` | 写入/删除自身目录以外文件（C 盘除外） |
| `background_run` | 隐藏窗口后继续运行（托盘锁图标恢复/关闭） |
| `list_apps` | `listApps()` 获取已安装应用列表 |

### 3. 底层 `postMessage` 协议（仅在未注入 `win10App` 时使用）

请求：`{ source:'win10-app', reqId, pkg, type:'file'|'perm'|'bg'|'app', ...payload }`
响应：`{ source:'win10-desktop', reqId, ok:true, result }` 或 `{ ok:false, error }`
桌面推送分享：`{ source:'win10-desktop', type:'share', file:{scope,path,name} }`

## 四、最小可运行模板（直接复制改）

将以下内容保存为 `index.html`，与 `icon.png` 一起压成 `com.demo.app.mis`：

```html
<!doctype html>
<html><head>
<meta charset="utf-8">
<meta name="package" content="com.demo.app">
<title>我的模拟软件</title>
<style>
  body{margin:0;font:14px "Microsoft YaHei",system-ui,sans-serif;background:#f4f7fb;color:#1a2c42}
  header{display:flex;align-items:center;gap:8px;background:#e9f1fb;padding:10px 14px;font-weight:bold;color:#164b82}
  main{padding:14px;display:flex;flex-direction:column;gap:10px}
  button{padding:7px 12px;border:1px solid #0078d4;background:#0078d4;color:#fff;border-radius:5px;cursor:pointer}
  textarea{width:100%;height:120px;box-sizing:border-box;font:13px monospace}
</style>
</head><body>
<header>
  <!-- 内联 SVG 图标，禁止 emoji -->
  <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="#1976d2" stroke-width="2"><rect x="3" y="4" width="18" height="16" rx="2"/><path d="M7 9h10M7 13h7"/></svg>
  我的模拟软件
</header>
<main>
  <textarea id="note" placeholder="存档内容"></textarea>
  <div>
    <button id="save">保存到 Z 盘</button>
    <button id="load">读取存档</button>
    <button id="bg">后台运行</button>
  </div>
  <div id="log"></div>
</main>
<script>
const PKG = 'com.demo.app';
const SAVE = 'Z:/' + PKG + '/data/save.txt';   // 自身目录免权限
const log = m => { document.getElementById('log').textContent = m; };
const api = window.win10App || {};

async function init() {
  try { const t = await (api.files ? api.files.read({scope:'apps', path:PKG + '/data/save.txt'}) : readFile(SAVE));
        if (t) document.getElementById('note').value = t; } catch(e) {}
  if (api.onShare) api.onShare(async files => {
    for (const f of files) {
      const d = await api.files.readShared(f);
      log('收到分享：' + (f.name || f.path) + '\n' + (d.content || '').slice(0, 200));
    }
  });
}
document.getElementById('save').onclick = async () => {
  const txt = document.getElementById('note').value;
  await (api.files ? api.files.write({scope:'apps', path:PKG + '/data/save.txt', content:txt}) : writeFile(SAVE, txt));
  log('已保存');
};
document.getElementById('load').onclick = init;
document.getElementById('bg').onclick = async () => {
  if (!api.background) return log('当前宿主不支持后台桥');
  const ok = await api.background.run();
  log(ok ? '已进入后台，托盘锁图标可恢复' : '后台权限被拒绝');
};
init();
</script></body></html>
```

打包命令（Python 标准库即可，ZIP 内路径为相对根路径，不要用 ZIP_DEFLATED 以外的加密/分卷）：

```python
import zipfile
with zipfile.ZipFile('我的模拟软件.mis', 'w', zipfile.ZIP_DEFLATED) as z:
    z.write('index.html', 'index.html')
    z.write('icon.png', 'icon.png')
```

要追加进宿主的商店清单：读取 `Win10_Offline.html` 中 `<script id="win10StoreData" type="application/json">`，追加一项 `{"id":"demo","name":"我的模拟软件","file":"我的模拟软件.mis","pkg":"com.demo.app","desc":"...","icon":"data:image/png;base64,...","b64":"<安装包 base64>"}` 后写回；用户也可在桌面直接把 `.mis` 文件拖到应用商店或安装。

## 五、AI 制作流程（按序执行）

1. **确认需求**：软件用途、交互形态、是否要存档/后台/分享/召唤其它应用、是否需要商店内嵌。
2. **定包名**：规范 `com.<作者>.<应用>`，全程一致（HTML meta、meta.json、商店 pkg、存档路径）。
3. **写界面**：优先单文件 `index.html`；图标全用内联 SVG；UI 适配 480×360 以上窗口，游戏可自适应铺满。
4. **接桥**：用 `win10App` 做存档读写、权限申请、分享接收、后台、窗口与 `openhtml`；所有调用 `try/catch`，权限被拒要有中文提示。
5. **打包**：Python `zipfile` 生成 `.mis`，包含 `index.html` 与 `icon.png`（建议 256×256）。
6. **验证**（用 Playwright 以 `file:///workspace/Win10_Offline.html` 打开）：
   - 无 `pageerror`、无 `SVG_ICONS` 之类的字符串泄漏；
   - 安装后 `Z:/<pkg>/data/` 存档写入并可重开读回；
   - 重装/升级后存档仍在；
   - 需要权限的操作会弹窗，点「始终允许」后写入 `C:/Windows/win10_settings.json` 且重启不再弹窗；
   - 拖拽分享文件能触发 `onShare` 并 `readShared` 一次成功；
   - 后台运行后托盘锁图标可恢复/关闭。

## 六、常见坑

- **不要写 C 盘**：C 盘只读，应用写入会被拦截；设置只由桌面自身写 `C:/Windows/win10_settings.json`。
- **不要在 `file://` 下用 `fetch` 加载包内相对路径**：软件在 `srcdoc` 中，资源必须内联（data URL / 内嵌 CSS/JS）。
- **不要用 emoji 当图标**：一律 SVG 或 `icon.png`。
- **不要假设 `window.parent.xxx` 可用**：opaque origin 会抛跨源异常；用注入的 `win10App` 或 `postMessage`。
- **存档别放 `D:/` 根目录**：放 `Z:/<pkg>/data/` 可免权限且随应用升级保留。
- **分享是一次性的**：`readShared` 读完即删分享记录；`onShare` 注册时会补送未阅项，不要按 file id 去重丢弃重复分享。
- **不要清 `apps/<pkg>/data`**：升级只替换 `content/`。

## 七、相关文件

- 开发者完整 API 与工具说明：`/workspace/WIN10_OFFLINE_DEV.md`
- 宿主单文件：`/workspace/Win10_Offline.html`（内核版本变量 `DESKTOP_BUILD`）
- 宣传视频更新规则：`/workspace/CHANGELOG.md` 与 `promo_updates.json`（每次**代码更新**都要把更新写进视频并标明代码版本号）
