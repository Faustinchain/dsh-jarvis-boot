# dsh-jarvis-boot

贾维斯风格的 DSH 开机动画。全屏方舟反应堆 HUD：环系生长 → 启动日志逐行打出 → 进度条走满 → 停在「系统就绪 / SYSTEM READY」，点一下（或回车）淡出，进主界面。

![开机动画](docs/preview-boot.png)

![就绪页面](docs/preview-ready.png)

## 特性

- **3.4 秒完整节拍**：环系旋转、刻度、启动日志、遥测读数、进度条，全部按时间轴推进。
- **不锁界面**：播放中按 `Esc` 直接跳就绪；就绪后点任意处 / `Enter` / 空格进入；播放中也可以点「跳过引导」。
- **零依赖、单文件**：`lib/client.js` 约 20KB，没有构建步骤，没有外部字体或图片。
- **Shadow DOM 隔离**：样式不会漏进宿主，宿主的样式也压不扁 HUD。
- **闸门式转场**：点进主界面时，覆盖层从中间一分为二向上下滑出，接缝带一条金色发光线。
- **内置皮肤**：加载即套用一套暖红黑配色（`#120a0a` 底、红橙强调、红主按钮、顶部红色发光线），不用去设置里挑，也不会被宿主的配色刷新盖掉。
- **可关**：`window.__JARVIS_BOOT_DISABLED__ = true` 直接不挂载；或从 profile 的 `bundles` 里删掉本插件。
- **尊重系统偏好**：检测到 `prefers-reduced-motion: reduce` 时直接进就绪态。

## 安装

先确认你有一个可用的 DSH profile（默认 `desktop`）。

### 从 GitHub 装（pnpm）

```bash
cd "$DSH_HOME/profiles/desktop"
pnpm add github:Faustinchain/dsh-jarvis-boot
```

然后把这两处补上：

1. `package.json` 的 `dsh.profile.bundles` 数组里加 `"dsh-jarvis-boot"`；
2. 确认 `cordis.patch.yml` 里有一行 insert（本包自带的 patch 会自动生效，若没生效就手动加）：

```yaml
- insert:
    - id: jarvis-boot
      name: 'dsh-jarvis-boot'
```

重启 DSH，打开 Web GUI 就能看到。

### 本地开发

```powershell
# 把仓库放进 profile 的 node_modules，并按上面的步骤登记
Copy-Item .\lib "C:\Users\<you>\.dsh\profiles\desktop\node_modules\dsh-jarvis-boot\lib" -Recurse
```

改完 `lib/client.js` 后重启 DSH 生效。

## 内置皮肤

插件在页面加载时直接把配色写进 `html` 与 `body` 的内联样式（`style.setProperty(name, value, "important")`）。内联 `!important` 的优先级高于任何样式表、`@layer` 和宿主主题运行时后写入的规则，所以不需要手动选主题，也不会被宿主的下一次配色刷新覆盖。

当前配色：暖红黑底 `#120a0a`、红橙强调 `#ff5a3c`、红色主按钮 `#c8101c`，另加三处点缀——窗口顶端 2px 红色发光线、红色文本选区、红色滚动条。

就绪页底部有一行自检读数：

```
BUILD 0.2.4 · SKIN ON #120a0a
```

`SKIN ON` 后面的值是从 `body` 上读回的 `--dsw-alias-bg-base`。如果它显示 `OFF` 或颜色不对，说明这次的样式没注进去。

不想要皮肤，直接把本插件的 `dsh-jarvis-boot` 从 `dsh.profile.bundles` 里去掉即可（0.2.3 起已移除运行时的开关变量，避免"上次关过就再也不生效"）。

## 调试入口

页面里有一个调试对象：

```js
window.__JARVIS_BOOT__.seek(1800);  // 跳到第 1.8 秒
window.__JARVIS_BOOT__.skip();      // 直接进就绪
window.__JARVIS_BOOT__.dismiss();   // 立刻关掉覆盖层
window.__JARVIS_BOOT_DISABLED__ = true; // 下次加载不再播放
```

## 工作方式

宿主（`@deepseek-ai/dsh-client-modules`）会把 profile 里每个插件的 client bundle 合成一个 combo 下发。本包做了三件事：

1. `package.json` 用 `dsh.client` 声明这是 web 端插件，`exports["./client"]` 指向构建好的 `lib/client.js`；
2. `lib/client.js` 调 `window.__ModuleLoader__.load({ id, factory })` 注册 `apply(ctx)` / `inject`，`apply` 里用 `ctx.effect(() => mount())` 挂载覆盖层并返回卸载函数；
3. `cordis.patch.yml` 把插件 insert 进 profile 的 loader。

`inject` 为空——不需要任何插槽、路由或服务，挂载完全靠客户端自己。

## 仓库结构

```
lib/client.js      浏览器端：HUD、时间轴、交互（全部逻辑都在这里）
lib/index.js       Node 侧：空插件，只为满足 loader
cordis.patch.yml   profile 挂载行
test/preview.html  离线预览器：stub 掉 ModuleLoader 直接跑 client.js
test/shot.mjs      CDP 截图脚本（配合 headless Edge）
docs/              README 截图
```

## 已知限制

- 每次**页面载入**都会播一次（不是每次应用启动一次）；如果你想「每次启动只播一次」，需要在 client 里加一层 sessionStorage 判断。
- 播放期间是全屏覆盖，和别的开机动画插件同时启用会互相抢屏幕——建议只留一个。

## License

MIT
