# 版本与兼容（升级前后怎么快速对齐）

本文件基线：**DSH `0.3.0-rc.1`**（cordis `4.2.0`、schemastery `3.20.0`、cordis-plugin-loader `1.2.0`、cordis-plugin-include `1.2.0`、cosmokit `1.10.0`、Node `24.22.3`；392 个包、客户端槽位 150 个）。DSH 迭代很快，**下文所有「实测」都绑这个版本**；升级后按 §1 → §3 → §4 重新核对，不要照搬。

## 1. 先读出版本（不要凭记忆）

| 想知道 | 从哪读 |
|---|---|
| 发行版本、host 协议版本 | **安装根**（`$DSH_INSTALL_DIR/../../..`，包名 `@deepseek-ai/dsh-desktop-runtime`）的 `desktop-runtime.json`：`release.version` / `release.hostProtocolVersion` |
| 运行时（Node / pnpm / Python） | 安装根同级的 `resources/runtime/primary-runtime/runtime.json`（`desktopVersion`、`node`、`pnpm`、`pythonPackages`） |
| 每个包的版本 | `$DSH_INSTALL_DIR/../<pkg>/package.json`；上面那个 `desktop-runtime.json` 的 `sharedPackages` 也列了一遍 |
| 官方发布说明 | `$DSH_INSTALL_DIR/docs/upgrade-guide/README.md`（生成的索引）+ 各版本目录（见 §2） |

安装目录的定位见 `paths.md` §1–§2（`DSH_INSTALL_DIR` / `process.resourcesPath`），**不要写死**。

> 实测：`runtime.json` 的 `desktopVersion`、`dsh` 包版本、`desktop-runtime.json` 的 `release.version` 三者一致；但各子包版本并不统一（cordis `4.2.0-alpha.1`、schemastery `3.20.0-alpha.1`，其余多为发行版本号）。所以「DSH 版本」要区分发行版本与单个包版本。

## 2. 官方没有 CHANGELOG，但 `0.2.2-rc.2` 起文档随安装发布

安装内**仍然没有** CHANGELOG；但 `$DSH_INSTALL_DIR/docs/` 已经是一整套与当前版本一致的文档，信息源按优先级：

1. **活体 API 目录（最准，需 creator mode）**：`cordis_inspect_query` 查 `Service`、`Event`、`Tool`、`Slots`/`what:"client"`、`Theme`、`Config.listConfigs`——读的是**当前正在运行**的进程。
2. **`docs/upgrade-guide/`**：官方唯一成体系的破坏性改动说明，按版本目录组织，`guide.zh.md` 是中文；**这份现在随安装发布**，不用去仓库找。先读 `README.md` 索引再挑主题。
3. **`docs/subsystems/`、`docs/user/develop/`、`docs/cookbook/`**：机制契约与做法（槽位、client 模块、Web 客户端、设置、工具、插件发布）。
4. **每个包的 `README.md` + `src/*.ts`**：README 描述契约，`src` 是原始 TS 实现（`0.2.2-rc.2` 起几乎每个包都带），`lib/index.js` 只是构建产物。
5. **快照对比**：升级前后各采一次 API 表面，用 `scripts/api-snapshot.mjs` 输出变化清单（§3）。

## 3. 升级前后做 API 快照 diff

`scripts/api-snapshot.mjs` 采集：发行版本 + 每包版本 + **槽位（直接解析安装内的 `slot-catalog.ts`）** + 宿主 cordis 服务名（扫描 `super(ctx, "<name>")`）。

```
# 在宿主进程内（run_code 的 node:fs 能读 asar），或 shell 里用 ELECTRON_RUN_AS_NODE 跑
node api-snapshot.mjs --out before.json
# …升级…
node api-snapshot.mjs --out after.json
node api-snapshot.mjs --diff before.json
```

diff 输出五类变化：**包新增/移除、包版本变化、槽位新增、槽位消失、服务新增/消失**。这几类正好对应插件最容易被打断的依赖——注册目标、注入服务，以及「哪个包还在」。

**不想跑脚本时的手工办法**：读安装内该包的 `src/*.ts`，搜你依赖的符号。搜不到 = 一定没有；搜得到 ≠ 契约没变（可能保留兼容实现，也可能只是内部用法）。

## 4. 必须知道的破坏性改动（截至 `0.3.0-alpha.1`）

每条都标「现状」：**已生效**=安装里就是新契约；**弃用**=旧写法还能跑但已标记废弃；**未生效**=指南已发布、当前安装还是旧契约。

> **别信指南目录名**：`docs/upgrade-guide/<版本>/` 的目录按计划归口，代码可能晚一档发布（实测：投影句柄的指南在 `v0.2.1-rc.2/` 下，代码到 `0.2.2-alpha.2` 才进 tag）。判断某个改动是否已生效，以安装内 `src/` 为准（§3 的手工办法）。
>
> **索引按「升级前版本」分节，随打包生成**：`0.3.0-rc.1` 的索引从 `v0.1.7-rc.2` 到 `v0.3.0-alpha.1` 共 **22 节**。某节缺失只表示那一版没引入需要迁移的条目。注意 **rc 版本不单独建目录**：`0.3.0-rc.1` 没有自己的升级指南，最后一条是 `v0.3.0-alpha.1`（讲的是 alpha.1 要改什么），alpha.1 → rc.1 之间的变化只能靠 §3 的快照 diff 与包 `README`/`src` 自查——本文件这一轮实测到的唯一差异是槽位 **144 → 150**。另外 **0.2.2 线没有正式版**：npm 的 `latest` 停在 `0.2.2-rc.5`——「从 0.2.2 升级」实际是「从 rc 线某一版升级」，先确认自己那一版，再按节次逐跳。

### 4.1 Session 投影注册改为异步句柄（`0.2.2-alpha.2` 起）

**现状：已生效；旧写法保留兼容但已弃用。** 指南：`docs/upgrade-guide/v0.2.1-rc.2/session-projection-handles/`。

- `ctx.sessionProjections.register(definition)` 返回 `Promise<ProjectionHandle<S>>`；定义仍同步安装，await 之后拿到带 `stateOf(session)` 与 `dispose()` 的句柄。
- 运行时返回值是**可调用的 thenable**（`typeof registration === 'function'`，`instanceof Promise` 为 false）：直接把它当 disposer 调用仍会释放注册，但该用法已弃用；按 `typeof` / `instanceof` 分支的代码会被它骗过（Vitest 的 `.rejects` 会**调用**它，而不是观察拒绝）。
- 注册表级 `ctx.sessionProjections.stateOf(session, key)` 已弃用；`SessionProjectionStateMap` 已移除，宿主状态类型写在 `ProjectionDefinition<K, S>` 的第二个类型参数上。
- 迁移：在异步 `apply()` 或 `[Service.init]()` 里 `const handle = await ctx.sessionProjections.register(definition)`，**先保存句柄再对外提供依赖它的能力**；读宿主状态改用 `handle.stateOf(session)` 或所属域服务（`ctx.agents.turnBoundaryOf(session)`、`ctx.agentPresets.presetForSession(session)`、`ctx.tokenMeter.contextPressure(session)`）；释放用 `await handle.dispose()`（fiber 释放仍自动释放）。

### 4.2 客户端右键菜单：类型、服务与图标（`0.2.1-rc.2` / `0.2.2-alpha.3` 起）

**现状：已生效，无兼容别名。** 指南：`docs/upgrade-guide/v0.2.2-alpha.2/context-menu-target/` + `v0.2.1-rc.2/context-menu-services/`；契约细节看 `@deepseek-ai/dsh-client-ui-context-menu` 的 `README.zh.md`。

- `MenuTarget` → `ContextMenuTarget`（与 `ContextMenuTargetMap` 同名族）；目标字段与运行时行为不变。
- 工作区与侧栏注入的 `menuTarget` / `useMenuTarget` → `contextMenuTarget` / `useContextMenuTarget`。
- **服务也改名**：`ctx.menus` → `ctx.contextMenus`；`MenuTargetMap` → `ContextMenuTargetMap`。
- 菜单项**改成数据贡献**：`ctx.effect(() => ctx.contextMenus.register({ id, target, order, resolve }))`，`resolve` 返回本地化动作（`id` / 禁用状态 / 子菜单 / `run`）；旧 React Slot 不再覆盖内置动作的排序。可用 `commandId` 关联已有快捷键命令（仅展示，不调度）。
- 图标不再接受 React 节点，改为 `{ key, src? }`，通过 keyed 槽位 `contextMenu.icon` 渲染：`ctx.slots.inject('contextMenu.icon', () => ctx.slots.register({ name: 'contextMenu.icon', key: 'my-plugin.action' }, Icon))`。
- 打开菜单的组件侧：`const { getTriggerProps } = useContextMenu()`，把 `getTriggerProps(target, handlers?)` 展开到每个触发元素（可在循环里调）。`ctx.contextMenus.open(target, { x, y })` 供 Canvas/特殊编辑器直接开。
- 会话行/标签行的菜单项 Slot 名仍可用，但**拥有权移到了 `contextMenu.content` 适配器**：自定义 Slot 宿主应停止声明 `sidebar.workspaces.session.menu.item` 与 `sidebar.right.tab.menu.item`。

### 4.3 投影 snapshot 的计算范围（`0.2.2-alpha.3` 起）

**现状：已生效。** 指南：`docs/upgrade-guide/v0.2.2-alpha.2/projection-snapshot-scope/`。

- `ctx.sessionProjections.snapshot(session, keys)` **只计算它返回的单元**：传 `keys` 时只算选中的，不传时只算定义了 `wire` 的。
- 注册表 `cachedSnapshot(session, keys)` 已弃用；持久化缓存的 `ctx.sessionProjectionCache.cachedSnapshot(header, keys)` 不变。
- `session.list` 摘要的 `projections` 不再带 `contextBreakdown` 与 `contextPressure`。
- 迁移：用 `register()` 返回句柄的 `handle.stateOf(session)` 读自己单元的宿主状态；`cachedSnapshot` 换成 `snapshot`。

### 4.4 Loader 条目树与 Include 持久化（`0.2.2-alpha.3` 起）

**现状：已生效。** 指南：`docs/upgrade-guide/v0.2.2-alpha.2/cordis-loader-entry-trees/`。普通插件无感；只有**自己实现 `EntryTree` 子类、调用 `applyEntryPatches`、或依赖 Include 写盘**的代码受影响。

- `EntryTree.write()` 移除，子类改为实现 `commit(change: EntryChange)`。
- `applyEntryPatches(data, patches, warn)` 总是返回克隆后的条目。
- Include 用 journal 持久化运行时变更；要确认落盘要 `await include.flush()`；patch 所拥有的字段与插入行写入**父 Include 的 patch**。
- 实践含义：「运行时给 bundle 插入行写 `disabled: true`」这类改动**重启后不再保留**。需要持久化的开关请直接改 profile 的 `cordis.patch.yml`。
- 长期规则：**插件代码不得读取、改写 profile 的 `cordis.patch.yml`**。插件要改自己的配置，调用 `ctx.get('configEditor')?.edit(ctx.fiber.entry, current => ({ ...current, field }))`，并把字段声明 `.volatile()`。

### 4.5 CSS 锚定菜单（`0.2.2-rc.2` 起：**已生效**）

**现状：已生效。** `0.2.2-rc.1` 时还能在安装里搜到 `useAnchoredPosition` / `getAnchorRect`，`0.2.2-rc.2` 已经**搜不到了**——旧代码不是警告，是直接拿到 `undefined`。指南：`docs/upgrade-guide/v0.2.2-alpha.2/css-anchored-menus/`。

- `@deepseek-ai/dsh-client-ui-primitives` 移除了 `useAnchoredPosition`（值导出）与 `AnchoredPositionOptions`（类型导出）。这个包**不是独立安装包**，只作为浏览器模块表里的基线模块存在（§4.6），require 仍然可行。
- `Menu` 的 `getAnchorRect` 换成 `anchorRef`（指向触发元素的 ref）或 `anchorPoint`（`{ x, y }`，客户端视口坐标，等同 `event.clientX/clientY` 或 `getBoundingClientRect()`）。
- 自己实现的面板改用 CSS Anchor Positioning：触发元素设唯一 `anchor-name`，面板设 `position-anchor`，位置与尺寸限制用 CSS 写。
- `anchorPoint` 由 `Menu` 在打开或坐标变化时做 Safari → 布局视口的换算，**调用方不要自己再叠加视觉视口偏移**。
- 受影响面：任何自己实现了面板定位的客户端插件。`0.2.2-rc.2` 当时的实测是 `dsh-better-sidebar` 有 4 处 `getAnchorRect`、`dsh-codex-subscription` 有 1 处 `useAnchoredPosition`；两个包随后都自行适配（better-sidebar 0.32.1 把菜单与 `fileAddressFor` 都换成本地实现，codex-subscription 3.2.29 自带 `useAnchoredPosition`）。**这类结论只对插件当前版本成立**，升级后再判要重扫一遍，别拿旧结论套。
- macOS Desktop 另有窗口区域规则：覆盖可拖动页头的自定义浮层要在可见视口元素上声明 `data-window-drag-exclude`（或 `data-window-drag-controls`），否则交互控件会被当成拖动区（`v0.2.2-rc.1/window-drag-regions/`）。仅影响 macOS Desktop。

### 4.6 客户端清单新增 `dsh.client.external`，`inject` 只是包依赖（`0.2.2-rc.2`）

**现状：已生效（新字段 + 语义澄清）。** 字段定义在 `@deepseek-ai/dsh-package-manifest` 的 `DshClientManifest`。

- `dsh.client.inject`：**包名依赖边**（决定工厂到达顺序与客户端组合），**不是 Cordis 服务注入**。服务注入仍写在客户端插件的 `return { inject: [...] }` 里。
- `dsh.client.external`：超出**基线模块表**的精确模块请求，含子路径（如 `<pkg>/client`）；类型导入会被擦除，不产生请求。
- **基线模块表**（Web 外壳静态提供，随安装固定）：`react`、`react/jsx-runtime`、`react-dom`、`react-dom/client`、`@deepseek-ai/cordis`、`zod`、`@tanstack/react-virtual`、`@deepseek-ai/dsh-client-store`、`@deepseek-ai/dsh-client-ui-slots`、`@deepseek-ai/dsh-client-ui-primitives`、`@deepseek-ai/dsh-client-ui-dockkit`。这些**不需要安装、也不该写进 dependencies**。
- 其余模块要么写进 `dsh.client.external`（由宿主组合进图），要么就别 require——运行时解析不到会直接抛，客户端 bundle 整个不加载。

### 4.7 Plugin Manager API：`updatable` → `update`（`0.2.2-rc.1` 起）

**现状：已生效。** 指南：`docs/upgrade-guide/v0.2.2-rc.1/plugin-update-method/`。只影响**读取 Plugin Manager Host API / `@deepseek-ai/dsh-plugin-manager/types` / 远端客户端**的代码；`plugin_manager` 工具本身不变。

- `pluginManager.listBundles()` 不再返回 `BundleInfo.updatable: boolean`，改为可选 `BundleInfo.update: 'registry' | 'git'`。判「能不能列版本」看 `update === 'registry'`；判「能不能被 `updateBundle` 替换」看 `update !== undefined`。
- `ManagementError['code']` 新增 `unexpected-package`（安装到的包名/版本与请求不符，已回滚）。对错误码做穷尽 `switch` 的代码要补这一支。

### 4.8 `0.2.3-alpha.1`：会话状态、路由鉴权、Cordis 4.2、MCP、PTC

**现状：已生效（`0.2.3-alpha.2` 实测）。** 这一版的条目散在指南 `v0.2.2-rc.2` … `v0.2.2-rc.5` 五节里。只列会打到插件的几条：

- **会话状态变成独立服务**（指南 `v0.2.2-rc.2/session-status-package`）。`dsh-client-ui-session` 不再导出 `SessionStatus` / `SessionStatusSnapshot` / `UseSessionStatus`，也不再提供根 hook；改从 `@deepseek-ai/dsh-client-ui-session-status/client` 导入。`ctx.uiSession.sessionStatus` 现在是**需要注入的子服务**：读它就要把 `'uiSession.sessionStatus'` 加进 Cordis `inject`，用了 `useSessionStatus` 的还要在 `dsh.client.inject` 里列那个包。**未注入是抛错，不是 `undefined`**——写在 `try` 里的读取会让整轮逻辑静默跳过（实测：`dsh-chime` 的检测循环因此不再触发音效与通知）。
- **命名路由默认要鉴权**（指南 `v0.2.2-rc.2/connection-page-peer`）。`webServer.register({...})` 不写 `auth` 时按 `required` 处理（`dsh-host-webserver` 的 `authPolicy()`：`auth ?? 'required'`），没有 `webserver/authorize` 的准入就回 503。浏览器同源带 Cookie 一般能过；**本机脚本、CLI、桌面外壳发起的请求会挂**。自带 loopback + 同源 + token 校验的本地接口（例如 MCP 面板的控制路由）应显式写 `auth: 'anonymous'`，语义与 0.2.2 的行为一致。
- **Cordis 4.2.0-alpha.1：`ctx.root` 不存在**（指南 `v0.2.2-rc.2/cordis-root-and-intercept-metadata`）。读它抛 `cannot get property "root" without inject`；改 `ctx[Context.root]`，纯 JS 读 `ctx[Symbol.for('cordis.root')]`。同版把 `Service.config` 改成 `Service.metadata`、`[Service.resolveConfig]()` 改成 `[Service.resolveIntercept]()`、`Config.merge` 改成 `[Service.mergeIntercept]`。
- **MCP 客户端不再导出 `probeServer`**。`@deepseek-ai/dsh-mcp-client` 根入口只剩 `createMcpToolDefinition` / `McpLocalError` / `McpToolError` / `McpClientHost`；管理方走 `ctx.mcpClientHost` 的 `validate` / `mount` / `probe` / `authorization`，另有 `toolLoading: 'on-demand'`、OAuth 凭据刷新、`McpConnectionStatus`。按旧导出探测的代码表现为恒 `PROBE_UNSUPPORTED`（实测 `dsh-mcp-glue`）。
- **工具与模型面**：`list_agents` 返回 `{ running, limit, agents }`；`working_directory` 工具与 `subagent` 的 `cwd` 参数移除（改用 `enter_worktree` / `exit_worktree`，目录只由 Host 操作移动）；Node PTC 默认 `scoped-repl`、自定义 bootstrap 协议升到 5；`propose_action` 与 action-cards 的 `queuedMessageLimit` / `callId` 移除，改由回答里的 action-card 代码块出卡片；`ctx.sessionQuery.inspectSession` 移除。
- **客户端产物与样式**（指南 `v0.2.2-rc.2/client-module-metadata`）：`__ModuleLoader__.load({ id, factory, meta })` 多了可选 `meta`；样式交给框架在挂载时安装（`meta.stylesheets`），CSS Modules 类名格式变了。**旧预设产物仍能加载**，只是自己插的 `<style data-plugin>` 不再被回收——属于「该重建」而不是「会坏」。
- **模块导出规范**：移除仅测试用的导出与旧子路径，类型改从 `/types` 或包根导入（指南 `v0.2.2-rc.2/package-export-cleanup`）。
- **Loader / Include**（指南 `v0.2.2-rc.3` 的 Loader 条目校验一条）：YAML 1.2 解析、条目选项校验（`name` 必须是字符串、`group` 必须带 `config` 列表），`applyEntryPatches` 返回 `PatchResult`。常规 `insert` 条目（`id` / `name` / `config`）不受影响。


### 4.9 `0.2.3-alpha.2`：客户端 React 19、槽位标准 props、清单与安装边

**现状：已生效（`0.3.0-rc.1` 复测仍生效）。** 官方指南在 `upgrade-guide/v0.2.3-alpha.2/`，30 条。会打到插件的：

- **客户端运行时换成 React 19**（`react-19-client-runtime`）。浏览器模块表从 React 18.3 换成 19.3，DSH 不再支持 React 18：自带一份 React 18 副本的 bundle 创建的元素在 React 19 下**不渲染**；`ReactDOM.render`、`unmountComponentAtNode`、`findDOMNode`、`react-dom/test-utils`、字符串 ref、legacy context、函数组件上的 `defaultProps`/`propTypes` 全部失效。迁移：一律 `require('react')` 走模块表、不要打包第二份 React；`element.ref` 改读 `element.props.ref`；TS 里全局 `JSX` 命名空间没了、`useRef` 必须带初始值。
- **槽位标准 props 变必需**（`theme-standard-prop` / `responsive-standard-props`）：每个 Slot 组件收到必需的 `useTheme`；手写完整 props 的还要提供 `responsive` 与 `document` hooks。用 `ctx.slots.register` 注册、由框架注入 props 的组件不受影响；自己构造 props 或直接调渲染函数的才要补。
- **调用方 `className` 被移除**（`slot-class-name-props`）：`contextMenu.button` 工厂与 `conversation.hero.brand.mark` 不再接受 `className`；菜单按钮改传 `size: 'sm' | 'row'`（不传则是无样式原生按钮）。
- **内置 General Settings 行改挂组条目槽位**（`general-settings-group-slots`）：替换官方内置行不能再写 `settings.general.item`，要挂 `settings.general.group.<group>.item`（当前有 `data` / `display` / `interaction` / `notifications` / `updates` 五组）。
- **三个客户端基础包变动态插件包**（`client-packages-dynamic-plugins`）：`ui-slots` / `ui-primitives` / `ui-dockkit` 现在是 `immediately: true` 的动态包，`<package>/client` 是推荐说明符，包根在 Node 里是空 Host 条目；完整 Web composition 必须显式列出它们的行。插件的 `dsh.client.inject` 继续按包名写。
- **profile 安装不再替换同名 bundle 行**（`bundle-row-package-selection`）：往 profile 装同名包不会顶掉 bundle 插入的行；要覆盖请改 patch 的 `config`/`disabled`。
- **DOM 包裹变化**（`factory-content-roots` / `list-item-roots` / `hoc-slot-children-outlet`）：工厂输出、list 条目、hoc 转发 children 各多一层 DOM，直接子代（`>`）、相邻兄弟（`+`/`~`）与 `:empty` 选择器会失配——CSS 尽量锚在 `data-*` 或自己的 class 上。
- **会话面板指示灯**（`session-panel-indicators`）：不再自动把插件输出变成 toggle 上的点，要自己画。
- **工具注册根**（`tool-registry-roots`）：工具执行器包变成根注册表，`ctx.tools` 路由过去；步骤级工具条件改为 provider 按 Agent 添加工具。
- `conversation-focus-kinds`：会话视图 focus 变成带 kind 的值；`workspace-changes-timeout` 默认从 30s 改为 3s。

### 4.10 `0.2.3-alpha.3`：emit 语义、会话数据包、指示器槽位删除

**现状：已生效（`0.3.0-rc.1` 复测仍生效）。** 官方指南在 `upgrade-guide/v0.2.3-alpha.3/`，23 条。插件相关：

- **`ctx.emit()` 隔离监听器错误**（`cordis-emit-error-isolation`）：现在会跑完所有监听器，把同步异常合并成一个 `AggregateError` 抛出（message：`one or more listeners of event "<name>" failed`，`.errors` 按监听器顺序）；监听器返回的 Promise 被拒只按 error 级别记日志，不再逃逸成 `unhandledRejection`。迁移：以前 catch 某个监听器自身错误的地方改 catch `AggregateError`。
- **监听器移除改为快照**（`cordis-listener-removal-snapshot`）：一次 dispatch 进行中被注销的监听器本轮不再执行；`waterfall` 链继续走下一个监听器。
- **`conversation.session.panel.indicator` 槽位删除**（`session-panel-indicator-removed`）：挂在会话面板 toggle 上的标记不再渲染；需要指示器的插件改画到自己的槽位或样式里。
- **Chat node 渲染器多一个 `usePresentation`**（`chat-node-presentation-hook`）：node 槽位现在把 `usePresentation` 传给渲染器，导出的 `PresentationInjected` 类型移除。只读 props 的组件无需改；从包根 import 那个类型的 TS 代码要改。
- **消息反馈只对 live 会话**（`message-feedback-live-sessions`）：冷会话的反馈写、冷读、`feedback/committed` 事件和冷遥测上传都移除。
- **会话数据重构**（`session-data-package` / `session-store-package` / `session-construction-data`）：数据移入 `@deepseek-ai/dsh-session-data`，经 `ctx.sessionData` 创建/恢复/读取/fork；`@deepseek-ai/dsh-session` **不再是插件**，composition 要挂 `@deepseek-ai/dsh-session-store`（它也导出 `Session` / `SessionStore` 等名字）；旧的静态工厂与 `SessionStore` 的创建/fork 重载移除。插件侧要点：读会话走 `ctx.sessionData`，别再把 `dsh-session` 当插件行挂。
- **`tool-call-parent`**：工具调用带上父级关系；**`ptc-state-loss`**：自定义持久 PTC provider 要在不可用时报 `reportStateLoss(owner)`；**`liveshare-plugin-offer-waits-for-bundles`**：LiveShare 要等插件管理器报告 bundles 后才给查看者提供插件方法。

### 4.11 `0.2.3-alpha.4`：会话面板活动服务改名、Session 状态迁入 `ctx.sessionData`、执行环境改名

**现状：已生效（`0.3.0-rc.1` 实测）。** 官方指南在 `upgrade-guide/v0.2.3-alpha.4/`，22 条。会打到插件的：

- **会话面板活动服务改名**（`session-panel-activities-api`）：客户端 `ctx.sessionActivities.registerSource(...)` → `ctx.sessionPanelActivities.register(...)`；类型 `SessionActivities`/`SessionActivitySource`/`SessionActivityStatus` → `SessionPanelActivities`/`SessionPanelActivity`/`SessionPanelActivityItem`/`SessionPanelActivityItemStatus`，旧的 `{ id, status }` 条目换成 `SessionPanelActivityItem`。`ui-session-panel/client`、`ui-jobs/client`、`ui-agent-team/client` 移除了内部组件与快照类型的重导出（`SessionPanelProps`、`SessionPanelInjected`、`SessionIsland`、`SessionPanelSectionEntry`、`ProjectRowProps`、`JobsSectionProps`、`TeamBoardProps` …），分栏与活动改用 `SessionPanelSectionOwnerProps`、`PanelFoldProps`、`PanelDetailsProps`、`SessionPanelActivityItem*OwnerProps`。**实测**：这是**客户端**服务，由 `dsh-client-ui-session-panel` 用 `ctx.reflect.provide('sessionPanelActivities', …)` 提供；`inject` 里写 `'sessionPanelActivities'`。配套槽位是 `conversation.session.panel.activity.{icon, item.*}`（本轮新增的 4 个 `item` 子槽位就在其中）。
- **注册的 Session 状态迁入 `ctx.sessionData`**（`session-state-map`）：`ctx.sessionData.register({ key, init, apply, stateVersion?, stateSchema? })` 返回可 `await` 成 `SessionStateHandle`（`stateOf` / `readerFor` / `dispose`）的 disposer；`evaluateState` 删除。投影注册表删掉 `checkpoint`/`restore`/`restoreFloor`/`viewCheckpoint`/`hydrate`/`cachedSnapshot` 与 `ProjectionCheckpoint`/`ProjectionCheckpointRow` 类型；`getProjections(subject, keys?)` 是热读，`snapshot`/`snapshotData` 弃用；`getProjectionsFromCache(header, keys?, { acceptLowerFormatVersion? })` 是零 I/O 读；`sessionProjectionCache.cachedPredecessorTitle(header)` 删除，改 `checkpointRowsFor(data)` / `checkpointRowsForHeader(header, options?)`。**组合要求**：`sessionData` provider 必须排在 `@deepseek-ai/dsh-session-projection` 之前（随发行 bundle 已经如此）。**实测**：`evaluateState` 在 `dsh-session-projection/src` 已搜不到，`getProjectionsFromCache` 在。
- **投影通知与失败单元**（`session-projection-publication` / `session-projection-stopped-units`）：变更通知改为每个被驱动事件发一帧，并用其值反映到的日志 watermark 标记；单元 `apply` 抛错时**停**在已接受的事件处，不再让读取整体失败，`ProjectionSnapshot` 用新增的 `meta` / `error` 字段报告——靠 catch 判断「投影坏了」的代码改读 `error`。
- **`ArraySessionData` 构造函数多一个参数**（`session-data-service-binding`）：第二参是创建它的 `sessionData` 服务，服务实例随插件过期；自己 new 数据容器做测试替身的要跟着改。
- **Agent 创建改走 `ctx.agents`**（`agent-creation-registry` / `declarative-agent-config`）：`dsh-agent-loop` 不再暴露工厂创建方法与启动器配置的 agent 标识上下文值，也不再接受 `config.agents`、不再发 `agent-loop/config-start-failed`。`ctx.agents` 实测存在（`dsh-agent` 提供）。
- **工具执行环境改名 `exec-host`**（`exec-host-rename`）：包与服务名从此前的 `exec-env*` 改为 `exec-host*`（`dsh-exec-host`、`dsh-exec-host-ssh`、`dsh-fs-exec-host`、`dsh-tool-exec-host`、`dsh-client-ui-exec-host`），持久化 `workspace-root/change` 字段与默认远程 SSH 守护进程路径一并改名。**实测**：安装内已无任何 `exec-env` 包。
- **「DeepSeek 会话导入」不再是 bundle**（`deepseek-chat-import-bundle-retired`）：`@deepseek-ai/dsh-deepseek-chat-import` 仍存在，但 `dsh.bundle` 为 null、不再导出 `./cordis.patch.yml`；`deepseek-chat-import` 行改由 `@deepseek-ai/dsh-web-app` 在所有 Web/桌面 profile 挂载，入口从「新建会话」旁按钮移到 设置 → 通用设置 → 数据管理。该行新增 `stagingDirectory`（压缩包落盘暂存，默认上限 512 MiB → 5 GiB），`DeepseekChatImportRequest.archive`（字节）换成 `archiveFd`（文件描述符）。**实测**：exports 里已无 `./cordis.patch.yml`。**连带影响**：不能再用它当「完整 bundle 样例」，见 `SKILL.md` §6。
- 其余条目与 UI 插件关系小：`pi-ai-1-9-model-catalog`（删 22 个模型 ID）、`app-cast-frame-rate`（30 → 15 fps）、`cua-*`（Computer Use 的平台行为）、`forge-viewer-list-queries` / `forge-tool-missing-failure`（Forge 类型与错误码）、`ptc-bootstrap-protocol`（自定义 Node PTC bootstrap 协议 5 → 6）、`unrecorded-session-preset`、`working-directory-context-plugin`。碰这些子系统时再去读对应 `guide.zh.md`。

### 4.12 `0.3.0-alpha.1`：`dsh-client-ui-rewind` 移除

**现状：已移除（`0.3.0-rc.1` 安装里没有该包）。** 官方指南 `upgrade-guide/v0.3.0-alpha.1/client-ui-rewind-removed/`（该版本只有这一条）：实验性 bundle `@deepseek-ai/dsh-client-ui-rewind` 及其全部入口、`ctx.rewind` 服务、`rewind` Remote、已发送消息下的「撤回并从此处重来」控件全部删除。

迁移：从 `dsh.profile.bundles`、`$DSH_HOME/cordis.patch.yml` / profile patch / `--patch` overlay 里的 `id: rewind` 行、`compatibility.json` 的 `@deepseek-ai/dsh-client-ui-rewind@…` 项，以及插件代码里对该包的 import 与对 `ctx.rewind` / `rewind` Remote 的调用中清掉它。已存在的 `origin: 'rewind'` 会话仍按普通会话读取。**自己没装过这个 bundle 的 profile 不受影响**——本轮升级后 `dsh.profile.bundles` 与 patch 里都没有它。

> 收尾提醒：`0.3.0-rc.1` 没有独立的升级指南目录（最新是 `v0.3.0-alpha.1`）。升级后仍按 §3 做一次 API 快照 diff，别只依赖指南。

## 5. 声明宿主版本：会被真实检查（不是纯声明）

插件可以在 `package.json` 里声明自己支持的 DSH 版本——DSH 会读它，不满足就禁用插件或拒绝安装。判定在 `@deepseek-ai/dsh-app-boot` 的 `plugin-compatibility` 模块里（`evaluatePluginCompatibility`，只读 manifest、不执行插件代码）：

1. 写了 `engines.dsh`（SemVer 范围）→ **只看它**，`peerDependencies` 被忽略；
2. 没写 `engines.dsh` → 回退检查 `peerDependencies` 中所有 `@deepseek-ai/dsh` / `@deepseek-ai/dsh-*` 的范围；
3. 比较用 `semver.satisfies(runtime, range, { includePrerelease: true })`，prerelease 参与；
4. `engines.dsh` 的 `workspace:` 范围视为不满足；peer 的 `workspace:^/~/*` 视为当前运行时；空/非法范围不满足。

不满足的后果：启动加载 profile 时逐条目 preflight → `row.disabled = true`，stderr 输出 `dsh: disabling profile plugin <id>: …`；bundle 的 package.json 不兼容则整个 bundle 跳过；安装时在 pnpm 之前预检，直接拒绝（`incompatible-version`），装完复查不兼容会回滚。

**反制：精确版本豁免**（明知风险也要跑时）：

- 记录在 profile 目录的 `compatibility.json`：`{ "包名@精确版本": ["精确 dsh 版本", ...] }`
- 授予：`dsh plugin allow-version <pkg@version> --dsh-version <exact> --accept-risk`，或插件管理器；撤销 `dsh plugin revoke-version`；查看 `dsh plugin version-exemptions`
- 只对精确 `name@version` + 精确宿主版本生效；豁免后允许运行，但警告可能崩溃或数据丢失。

**自测自己的 manifest**（宿主进程内，用 `run_code`）：

```js
const { evaluatePluginCompatibility } = await import(
  pathToFileURL(join(packagesRoot(), "dsh-app-boot", "lib", "index.js")).href,
)
evaluatePluginCompatibility(JSON.parse(readFileSync("<插件目录>/package.json", "utf8")))
// undefined = 兼容；否则返回 { name, version, runtimeVersion, requirements, exempted }
```

**写法建议**：只支持当前线就写 `engines.dsh`（如 `">=0.2.2"`）；想同时兼容 `0.2.0` 旧宿主，再在 `peerDependencies["@deepseek-ai/dsh"]` 写同范围——新宿主仍只认 `engines.dsh`。

- `dsh.manifestVersion` 在安装里检索不到任何读取逻辑，**不要依赖它**。
- DSH 包在 `peerDependencies` 里还有生态含义：非必需的用 `peerDependenciesMeta.optional` 标记；宿主半真正 `import` 的第三方库才进 `dependencies`。

## 6. 升级后的回归清单

1. `node --test --test-isolation=none`（沙箱环境）——离线契约测试全绿。
2. 跑 `api-snapshot.mjs --diff`——确认注册的槽位、读取的服务都还在（槽位清单直接来自安装内的 slot 目录）。
3. 确认宿主已加载新版本（HMR 重组完成；必要时按 `install-and-devloop.md` 的「HMR 与重启边界」重启）后，验证宿主路由/接口状态码。
4. 验证 volatile 配置通道仍能投影与写入（`config-channel.md`）。
5. 按 §4 逐条核对自己用到的接口（重点：客户端是否还打包 React 18、槽位是否收到新增的 `useTheme` 标准 prop、`ctx.emit` 的错误是否按 `AggregateError` 处理）：投影注册是否已 `await`、右键菜单是否用 `ctx.contextMenus` + 数据贡献 + keyed 图标、菜单锚点是否还传 `getAnchorRect`、客户端清单是否需要 `external`、有没有改 profile patch。
6. UI：让用户刷新页面确认；没有浏览器控制工具时**不要**声称界面正常。
7. 把新的实测结论与版本号一起写进插件文档，**不要只写「改了什么」**。
8. 核对 `engines.dsh` / `@deepseek-ai/dsh*` peer 与目标宿主版本（§5）。
9. 用**没有 Cookie 的调用方**（`curl`、本机脚本、CLI）打一次自己的命名路由：503 就是被默认鉴权挡住了，该匿名的显式写 `auth: 'anonymous'`。
10. 只读服务同样要注入：`inject` 里补齐新的服务名（如 `'uiSession.sessionStatus'`），并检查插件没有在 `try` 里把注入错误吞成「拿不到数据」。
