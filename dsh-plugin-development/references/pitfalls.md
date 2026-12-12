# 坑清单

下列各条均来自真实故障或实测复现。**动手前扫一眼，能省一次排查。**

## 加载与依赖

1. **宿主半 import 了没装进自己 `node_modules` 的 `@deepseek-ai/*`** → `ERR_MODULE_NOT_FOUND` → **整个插件不加载**，UI 什么都不出现且几乎没有明显报错。宿主半的裸包名只沿模块目录往上找，不会从 app.asar 里"顺便"解析到。
2. **`Config` 字段忘了 `.volatile()`** → 设置项静默失效、写入被宿主编译拒绝（`Plugin entry "…" has no volatile fields`）。`volatile()` 只在 `@deepseek-ai/schemastery ≥ 3.18.3`，且必须真装进插件自己的 `node_modules`。
3. **客户端服务没写进 `inject`** → `ctx.get()` 返回 `undefined`，功能"看着有、实际不生效"（`configForms` 踩过）。
4. **`dsh.client.inject` 漏声明客户端包** → `require` 在浏览器模块表里解析失败，槽位条目直接崩。
5. **客户端 bundle 的 `id` 与包名不一致 / `configForms.get(id)` 用的不是 patch 行 id** → 配置读写打在空气上。应写断言锁住"配置命名空间必须等于 `cordis.patch.yml` 里的条目 id"。
6. **`engines.dsh` / `@deepseek-ai/dsh*` peer 与运行中的宿主版本不匹配** → 启动时该插件被**禁用**（stderr：`dsh: disabling profile plugin …`），安装时被**拒绝**（`incompatible-version`，`nothing was installed`）。写了 `engines.dsh` 就只看它、没写才回退看 peer；补救是升级插件版本，或按精确版本豁免（`dsh plugin allow-version <pkg@ver> --dsh-version <exact> --accept-risk`，见 `version-compat.md` §5）。

## 生命周期与热更

7. **裸注册（不进 `ctx.effect`）** → 热更/卸载后残留路由、监听、定时器。
8. **样式"只插一次"**（先查 head 里有没有再插）→ 热更后旧 `<style>` 还在，新 CSS 永远不生效，改颜色看着像没做。正确做法：**每次加载先删同名旧标签再插**。
9. **弹窗挂在会卸载的容器里**（比如「…」菜单内部）→ `setMenuOpen(false)` 与 `setOpen(true)` 同批处理后一起消失，表现为**"点了没反应"**。弹窗放 `shell.overlay`。
10. **`dsh-client-hmr` 重载会清掉旧 fiber 的样式、且失败不回滚** → 不要依赖"上次注入的东西还在"；重载后新 bundle 必须能自己重建全部资源。
11. **改完宿主半没观测到重组结果就宣称生效** → 假报告。`0.2.1+` 的重组会替换已加载模块，但触发点是监视输入（patch 内容、`dsh.profile.bundles` 列表、插件页操作），**改文件本身默认不触发**（`root: []`）。`refresh()` 比对的是 `[bundles 列表, patch 文件内容]` 这串字符串：**只改 mtime / `touch` 无效**，必须真的改内容。标准做法是跑 `scripts/refresh-hmr.mjs` 改写 `# dsh-hmr-refresh: <时间戳>` 那一行（见 `install-and-devloop.md` 的「主动触发」）。以前的坑是"忘了重启"，现在是"以为文件改完就自动生效"——两者都是没看状态就下结论。

## 权限与状态

12. **运行中会话不能删**（建议返回 409 `session-busy`），批量删除会"部分成功"并汇总失败数。
13. **宿主拿不到"浏览器当前会话"** → 单个删除路径可以删掉用户正在看的空闲会话；批量路径靠 `selectableIds` 排除 current 行。
14. **产出文件判定只认外层 `tool/call`** → 本 harness 里 agent 只直接调 `run_code`，真正的写文件记在 **`tool/ptc-dispatch-start` / `tool/ptc-dispatch`**；且相对路径必须按**会话 cwd** 绝对化。只认外层会让统计与删除一起失效。
15. **往 session 里 append 新 `type` 的事件** → 读取端只接受带 `ignorable: true` 的未知事件，而 `Session.append()` 设不了这个标记，会话将无法重新打开。

## 环境相关（官方 skill 未覆盖）

16. **`dsh --profile desktop --dump-config` 与 `dsh plugin --profile desktop …` 在 Desktop profile 下都失败**：`error: profile "desktop" is managed exclusively by the Electron application`（`args.ts` 里的 `rejectElectronProfile`，只有 Electron 载体自己调用时放行）。Desktop profile 只能靠读 bundle patch + profile patch、UI 插件页、或 `plugin_manager` 来改/看合成结果。
17. **默认 preset 是 `ptc`，没有 `plugin_manager` / `cordis_inspect_*`**。照官方插件流程直接找这两个工具会卡住——要么切 `cordis` preset，要么走手工路线（`install-and-devloop.md` §B）。`0.2.2-rc.2` 起官方 skill 叫 `dsh-doc`（旧四件套已删，按旧名加载会失败）。
18. **`node --test` 在 DSH 沙箱下报 `spawn EPERM`**（子进程管道被禁）。加 `--test-isolation=none` 进程内跑即通过。
19. **asar 里的文件用普通 shell 工具读不到**：`rg`/`glob`/`pwsh` 的 `ls`/`cat`/`cp` 全部 `ENOENT`。能读的三条路：`run_code` 的 `node:fs`、宿主 read 工具、shell 里 `ELECTRON_RUN_AS_NODE=1 $DSH_NODE_EXECUTABLE` 跑脚本（结果写文件）。按 `paths.md` §2–§3 定位，不要拼固定安装路径。
20. **patch 覆盖语义**：带 `id` 无 `insert` 是**整体替换**该行，`config` **不深合并**；覆盖官方行时必须把该行需要的字段全部重述。非 `insert` 且无 `id` 的条目会被警告并跳过。

## 写测试时的坑

21. **组件里的 `setInterval` 不清除会让 `node --test` 永不退出**（harness 里把 interval 变 no-op，`setTimeout` 保持真实）。
22. **把「实测」结论当成跨版本真理** → harness 每个小版本都可能改插件契约（槽位、服务、投影注册、菜单 API、`engines.dsh` 校验）。升级后先按 `version-compat.md` §4 逐条核对，再跑 `scripts/api-snapshot.mjs --diff` 与插件测试，别凭记忆断言。
23. **`lib/client.js` 是构建产物**（CRLF、超长 CSS 字符串、类名映射）——用工具改，别手抄；改完必须过语法检查 + harness。
24. **手工 `pnpm add` 之后没改 `dsh.profile.bundles`** → 包装进 `node_modules` 了，但 HMR 只在**有序 bundles 列表**变化时才重组（纯依赖变更不触发），表现为"装了却到处找不着"，要等下一次重组或重启。走 Plugin Manager 安装时它自己写列表并触发重组，没有这个问题。

## 实测补充（DSH `0.2.1-rc.2`）

25. **在 handler / 事件回调 / 定时器里读 `ctx.config`** → `cannot get property "config" without inject`。配置只能从 `apply(ctx, config)` 第二参数拿；需要请求期访问就把 volatile 引用在 `apply` 时缓存下来。
26. **自己的插件路由返回裸 400 就怀疑认证** → 想多了。未注册路径会走 fallback（认证部署里是 401），**400 基本等于 handler 抛错**。先把 handler 包 try/catch 并把错误写进响应体。
27. **profile 里 `pnpm install` 被无关依赖卡死** → 实测某个平台专用的间接依赖在镜像上缺版本（`ERR_PNPM_NO_MATCHING_VERSION`），导致整个 install 失败、**要装的 link 也没建出来**。降级：`New-Item -ItemType Junction` 手工建等价链接（与 pnpm 同形）；代价是 lockfile 里没记录。
28. **包内 `cordis.patch.yml` 已经 `insert` 了，又在 profile 的 `cordis.patch.yml` 里再 insert 一次** → 同一个 id 重复。bundles 路线（包里带 `dsh.bundle.patch`）**只需要把包列进 `dsh.profile.bundles`**；profile patch 只在"没有包内 patch"或"要覆盖某行 config"时才写。
29. **`node --test --test-isolation=none test/` 传目录** → `ERR_UNSUPPORTED_DIR_IMPORT`。别给路径参数，让 Node 自己发现；同理 `scripts.test` 里也别带。
30. **把组件的初始状态放在 `useEffect` 里初始化** → 离线 harness 的迷你 React 不跑 effect，冒烟测试覆盖不到那段逻辑（本次预览区就是这么漏的）。初始值用惰性 `useState(() => ...)`，副作用才放 effect。

## 多组件及相关环境补充（DSH `0.2.1-rc.2`）

31. **组件能加载，标题却显示完整文件 URL** → 客户端发现与展示元信息读取不是同一条链路。仅补子包名称、客户端字典或面板标题不足以修复宿主标题。优先采用真实可解析的具名子包，导出 locale 展示资源并随主包携带，验证实际归档。详见[多组件打包与展示名称](multi-components.md)；不要通过覆写宿主元信息方法或修改页面 DOM 掩盖打包问题。
32. **依赖缓存升级或安装中断，被误判为插件故障** → 包管理器版本、registry 或缓存布局变化可能使旧 lockfile 的离线校验失败；安装超时也可能已移除部分 `node_modules` 链接。先检查进程、原版本与现有链接，再决定修复范围；恢复后重跑构建和完整测试，不默认清空依赖、升级无关包或关闭供应链校验。手工工作区链接不能代替可复现的依赖声明与发布验证。
33. **把只读归档检查当成完成部署验证** → Windows 沙箱可能在路径规范化或解包检查阶段拒绝访问。归档读取、落盘解包、干净环境安装和 GUI 观察是不同层次；受阻时说明已验证范围，不为附加检查移除安全过滤或悄悄扩大权限。真正的工作区访问异常按对应权限诊断流程处理。
34. **用 Desktop 宿主的 `process.execPath` 猜 Node CLI** → 它可能指向 Electron 程序。构建或测试应使用已确认的 Node 可执行文件，避免误启动宿主程序。

## 实测补充（DSH `0.2.2-rc.2`）

35. **把 `dsh.client.inject` 当成 Cordis 服务注入** → 客户端插件里 `ctx.get('contextMenus')` 拿到 `undefined`，菜单/配置面板"看着装了但不生效"。`dsh.client.inject` 只是**包名依赖边**；服务注入写在 `return { inject: [...] }`。反过来，**超出基线模块表**的 require 没写进 `dsh.client.external` 时，浏览器侧直接抛错、整个客户端半不加载。
36. **还在用 `useAnchoredPosition` / `Menu.getAnchorRect` / `ctx.menus` / `MenuTarget`** → `0.2.2-rc.2` 已全部删除（不是弃用）。表现为 `undefined is not a function`、菜单错位或干脆不出现。改用 CSS 锚点 / `anchorRef` / `anchorPoint`、`ctx.contextMenus`、`ContextMenuTarget*`，见 `version-compat.md` §4.2 / §4.5。
37. **在 shell 里用管道抓子进程输出**（`$out = & $exe ...`、`Start-Process -RedirectStandardOutput` 到管道）→ 沙箱拒命名管道：`Access to the path '\\.\pipe\...' is denied` / `EPERM`。让子进程把结果**写文件**再 `Get-Content`；`node --test` 同理加 `--test-isolation=none`。
38. **拿旧版槽位清单当全集** → `0.2.2-rc.1 → rc.2` 就消失了 `command.label`、`input.file`、`remote.*` 五个名字（注册即 throw），区域级 `root`/`main`/`sidebar`/`rightbar` 又是老扫描漏掉的。查槽位以安装内 `slot-catalog.ts` 为准，见 `slots.md` §0。
39. **为了触发重组去改 patch 的真实字段**（塞一个假配置、删一行再写回）→ 顺带改了插件行为，排查时还以为是自己代码的问题。触发只用固定注释标记；`dsh-hmr-refresh` 这一行之外一个字节都不要动，也不要为触发而反复重跑（每次重组都会停掉相关条目再起）。

## 实测补充（DSH `0.2.3-alpha.2`）

40. **只读服务就不用注入** → 会话状态表在 `0.2.3` 变成了独立子服务 `uiSession.sessionStatus`，**读它也要注入**。没注入时 `ctx.get('uiSession').sessionStatus` 会抛 `cannot get property "uiSession.sessionStatus" without inject`；如果这个读取在 `try` 里（检测循环最常见），整轮逻辑会被静默跳过——表现为「插件装了、页面正常、功能就是不响」。实测 `dsh-chime` 的音效与通知就是这样没的：`inject` 补一个 `'uiSession.sessionStatus'` 即恢复，见 `version-compat.md` §4.8。
41. **命名路由不写 `auth`** → `0.2.3` 起 `webServer.register` 的 `auth` 缺省是 `required`，没有 `webserver/authorize` 准入就回 503。浏览器同源带 Cookie 往往没事，**本机脚本 / CLI / 桌面外壳**发起的调用会全部失败（实测 `dsh-mcp-glue` 的 `mcpctl.mjs`）。自带 loopback + 同源 + token 的本地接口显式写 `auth: 'anonymous'`；排查时先用无 Cookie 的 `curl` 打一发，别在页面里猜。
42. **按旧导出探测 MCP 桥** → `@deepseek-ai/dsh-mcp-client` 的根入口已经没有 `probeServer`，只剩 `createMcpToolDefinition` / `McpLocalError` / `McpToolError` / `McpClientHost`。`typeof plugin.probeServer !== 'function'` 恒真 → 探测恒 `PROBE_UNSUPPORTED`。改走 `ctx.mcpClientHost.probe(config, { timeoutMs })`（管理插件自己 `new McpClientHost(ctx)`，组合里已有该服务时直接复用），挂载用 `mount()`、校验用 `validate()`。

## 实测补充（DSH `0.3.0-rc.1`）

43. **还在用 `ctx.sessionActivities` / `SessionActivitySource`** → `0.2.3-alpha.4` 起改名：客户端服务是 `ctx.sessionPanelActivities`、方法是 `register(...)`、条目是 `SessionPanelActivityItem`、状态是 `SessionPanelActivityItemStatus`；注入名写 `'sessionPanelActivities'`。旧名字在 `0.3.0-rc.1` 里搜不到，注册会抛或 TS 直接报不存在（见 `version-compat.md` §4.11）。
44. **按 `exec-env` 找包或服务** → 工具执行环境已改名 `exec-host*`：`dsh-exec-host`、`dsh-exec-host-ssh`、`dsh-fs-exec-host`、`dsh-tool-exec-host`、`dsh-client-ui-exec-host`；安装内已无任何 `exec-env` 包。
45. **还想装 `@deepseek-ai/dsh-client-ui-rewind` / 用 `ctx.rewind`** → `0.3.0-alpha.1` 起整个移除（bundle、`ctx.rewind`、`rewind` Remote、消息下的撤回控件）。registry 上最后是 `0.3.0-alpha.1` 那份，装回去会因运行时 peer 版本校验失败而无法加载；从 `dsh.profile.bundles`、`id: rewind` 行、`compatibility.json` 与插件代码里一并清掉。
46. **拿 `@deepseek-ai/dsh-deepseek-chat-import` 当「完整 bundle 样例」** → `0.2.3-alpha.4` 起它不再是 bundle：`dsh.bundle` 为 `null`、不再导出 `./cordis.patch.yml`，`deepseek-chat-import` 行由 `@deepseek-ai/dsh-web-app` 挂载。看 bundle 清单改读 `dsh-timeline` / `dsh-client-ui-connectors` 这类仍带 `cordis.patch.yml` 的包。
47. **以为 `ui-slots` / `ui-primitives` / `dockkit` 没有包可读** → `0.2.3-alpha.2` 起它们是安装内的 `immediately` 客户端插件包（有 `package.json`、`README.md`、`src/*.ts`），可以直接读导出面；只有 `@deepseek-ai/dsh-client-store` 与 react / zod 等原生模块仍只在浏览器基线模块表里。注意它们**没有随包发布的类型声明**。
48. **拿 `plugins.row.config` 当纯追加槽** → 它的 `replaceRisk` 在 `0.3.0-rc.1` 是 `shadows-shipped-ui`：keyed 槽里占用官方已存在的 key 会顶替该行配置。自己插行时 key 用 `'<包名>#<行 id>'` 且行 id 必须是自己的。
