# 安装、依赖与开发循环

## 两条安装路线

### A. creator mode（`cordis` preset）——官方路线

当前会话工具表里**有** `plugin_manager` / `cordis_inspect_*` 时用它：

1. 在工作区写好 bundle 目录（`package.json` + `cordis.patch.yml` + 代码）。
2. `plugin_manager` `action: install_bundle`，`target` 给**绝对目录**。它会代为装包、选择 bundle 并写入 profile。
3. 读返回的 `application` / `warnings` 判断是否真的生效，别靠日志猜。`overridden` = 被更高优先级层盖住；`restart-required` = 还没生效；`incompatible-version` = 插件声明的宿主版本与运行时不符（安装被拒，见 `version-compat.md` §5）。
4. 需要构建脚本的包，只有在**用户明确同意**后才传 `approvedBuilds`。

不要手改 profile 的 `package.json`/`cordis.patch.yml`，也不要手跑 pnpm——`install_bundle` 会做，而且手改每一处都要单独审批。

这套工具的来源：`dsh-web-app` 的 `presets/cordis.patch.yml` 里挂了 `@deepseek-ai/dsh-tool-cordis` + `@deepseek-ai/dsh-plugin-manager/tools`；**默认 preset 是 `ptc`，所以默认没有**。要切：改 `agent-preset-registry` 的 `selectedDefault`（或新会话选 `cordis` preset）。

### B. 手工 link 路线——默认 preset（无 creator 工具）下唯一可用

> 有 CLI 的场合，优先用 `dsh plugin --profile <name> add <本地目录|包名>`：它把依赖装进 profile、同步 `dsh.profile.bundles`、并触发热重组，比手写 profile 稳。**Desktop profile 例外**：`dsh plugin --profile desktop …` 会被 CLI 拒绝（`profile "desktop" is managed exclusively by the Electron application`），那个 profile 只能由 Electron 管理——用插件页或 `plugin_manager`。

**三处改 `~/.dsh` + 一次 pnpm。动手前需取得用户明确同意**（改的是整个 profile 的插件组成；HMR 默认启用，改完即时重组，通常不用重启）。

```powershell
$profileDir = $env:DSH_PROFILE_DIR    # 由 harness 注入；通用取值见 references/paths.md
$repo       = "<插件仓库绝对路径>"
```

1. **profile `package.json`**：`dependencies` 加 `"<pkg>": "link:$repo"`（开发期）或版本号（已发 npm）；`dsh.profile.bundles` 数组加 `"<pkg>"`。
2. **装 link**：在 `$profileDir` 跑 `pnpm install`。结果应是 `$profileDir\node_modules\<pkg>` 指向仓库（junction/symlink）。**仓库改了就是运行版改了，不存在第二份副本。**
   失败时先看原因：`ERR_PNPM_NO_MATCHING_VERSION` 之类**往往来自与你无关的依赖**（实测遇到过平台专用间接依赖在镜像上缺版本）。这种 install 会整盘失败，**你的 link 也没建出来**——降级为手工建同形链接：
   ```powershell
   New-Item -ItemType Junction -Path "$profileDir\node_modules\@local\my-plugin" -Target $repo
   ```
   代价：lockfile 里没有这条记录，下次 install 成功会按 `package.json` 重建，一直失败则 junction 继续可用。
3. **profile `cordis.patch.yml`** 加条目（**仅当包没有自带 `dsh.bundle.patch`，或要覆盖某行 `config` 时**；包内 patch 已 insert 的话这里再加就是重复 id）：
   ```yaml
   - insert:
       - id: my-plugin
         name: '@local/my-plugin'
         config: {}
   ```
   注意 patch 语义：**带 `id` 而无 `insert` 是覆盖**，且 `config` 是**整体替换不是深合并**——覆盖官方行时要把该行需要的字段全部重写。无 `id` 的覆盖会被警告并跳过。
4. **等热重组**：patch 文件与 profile `package.json` 都在 HMR 的监视列表里（`dsh-hmr` `lib/index.js` 的 `watchConfig(profile.patchPath)`、`watchConfig(join(profile.home, PROFILE_PATCH_FILENAME))`、`watchConfig('<profile>/package.json')`），写入后宿主半当场 import 并 apply。**比对的是内容**（`refresh()` 里 `inputs === lastInputs` 直接 return），`touch`/改 mtime 不触发。**先 `pnpm install` 再写 bundles/patch**；包缺失导致的 import 失败会记为 `failed`，下一次重组时自动重试（改动 patch 内容或再写一次 bundles 列表即可触发）。
5. 验证：设置 → 插件页出现条目；宿主路由可直接 curl；涉及 UI 时按页面实际表现确认，必要时由用户刷新。
   若插件页显示**禁用**或 stderr 出现 `disabling profile plugin`，先核对 `engines.dsh`/peer 与当前 DSH 版本（`version-compat.md` §5）；不要用改版本号硬过，优先升级插件或走精确版本豁免。

**回滚**：从 `dsh.profile.bundles` 移除 → 删 patch 条目 → `pnpm remove <pkg>`。被丢弃映射下的模块会被驱逐，同样即时生效。

## 依赖解析（最容易踩的一节）

| 半边 | 解析方式 | 结论 |
|---|---|---|
| 宿主半 | Node 原生 ESM，裸包名只沿**模块自己所在目录**往上找 | `import` 的包必须进 `dependencies` 且装在**插件自己的 node_modules**；`@deepseek-ai/*` 不会从 app.asar 里解析到 |
| 客户端半 | DSH 浏览器模块表 `__ModuleLoader__` | **基线表**（react、cordis、zod、client-store，以及 `ui-slots` / `ui-primitives` / `dockkit` 的 `<pkg>/client`——后三个自 `0.2.3-alpha.2` 起也是安装内的动态插件包）不需要安装；其余模块写进 `dsh.client.external`。`dsh.client.inject` 只是包依赖边 |

- `dsh-app-boot` 的 `bareModuleBaseUrl` 只特判 **cordis 条目名**从哪加载，**不管条目内部的 import**。
- 链接安装下，仓库里的 `node_modules` 就是宿主解析用的那份；所以 `pnpm install` 要在**插件仓库**里也跑一次。
- **`engines.dsh` / `@deepseek-ai/dsh*` peer 不是纯声明**：DSH 会真实检查（写了 `engines.dsh` 就只看它，没写才回退看 peer），不满足时**安装被拒、启动时插件被禁用**。写法与豁免见 `version-compat.md` §5。
- **基线模块表**（`0.2.2-rc.3` 实测，rc.2 起未变）：`react`、`react/jsx-runtime`、`react-dom`、`react-dom/client`、`@deepseek-ai/cordis`、`zod`、`@tanstack/react-virtual`、`@deepseek-ai/dsh-client-store`、`@deepseek-ai/dsh-client-ui-slots`、`@deepseek-ai/dsh-client-ui-primitives`、`@deepseek-ai/dsh-client-ui-dockkit`。这些在 `node_modules` 里**找不到对应包**是正常的（它们由 Web 外壳静态提供）。

生态惯例：`dependencies` = 宿主真 import 的（如 `@deepseek-ai/schemastery`）；`peerDependencies` = `@deepseek-ai/cordis`；其余 DSH 包进 `peerDependencies` + `peerDependenciesMeta.optional`；**宿主版本声明用 `engines.dsh`**；要兼容 `0.2.0` 旧宿主，再在 `peerDependencies["@deepseek-ai/dsh"]` 留同范围作回退。

## 开发循环：改哪半、怎么生效

| 改了 | 生效方式 |
|---|---|
| `lib/client.js`（客户端半） | `dsh-client-hmr` 轮询入口产物（默认 `pollIntervalMs: 500`）发现 mtime/ctime/size 变化 → 重载该插件 bundle，**页面不用手动刷新**。React 状态会丢，数据层（会话/连接）保留。失败**不回滚**，会出现在插件列表里可重试。 |
| `lib/index.js`（宿主半） | 下次**重组**时替换：比较 profile 目录与其 link 目标下已加载模块的 inode/size/mtime，驱逐变了的模块、停掉受影响的 Loader 条目、按磁盘当前内容重新 import。触发方式是任一监视输入**内容**变化——跑 `scripts/refresh-hmr.mjs`（改 profile patch 的标记注释）、改 bundles 列表、插件页开关/安装；**不是 touch**。不需要重启，也不需要额外挂 `dsh-hmr`。 |
| `cordis.patch.yml` 的 `config` | 保存即热重组（HMR 默认开）；设置页写入同样即时。 |
| 源码检出（`packages/*`） | `pnpm run dev:web` 同时起宿主 + 重建 watcher；`--no-serve` 只挂 watcher 到别处起的宿主。 |

想让「改文件」本身就能触发宿主半重载（不依赖下一次重组），在 profile patch 里给 base bundle 那行 `hmr` 打开源码监听（写入 `~/.dsh`，需先经用户确认）：

```yaml
- id: hmr
  disabled: false
  config:
    root: ["."]
```

**"改完 host 没观测到重组就说已生效"是最常见的假报告**——看插件页状态、宿主日志的 `restart required: <reason>` 与 `changed modules keep running their previous code` 警告，或直接打路由。

### 主动触发：固定格式注释（改完宿主半的标准动作）

默认 profile 的 hmr 行是 `config: { root: [] }`——**profile 配置热重载，模块源码不监听**。所以改完插件宿主半（`index.js` / 编译产出的 `lib/index.js`）不会有任何反应，必须人为制造一次「profile 输入内容变化」。

约定：在 profile 的 `cordis.patch.yml` 里维护**一行固定格式注释**，只改时间戳：

```yaml
# dsh-hmr-refresh: 2026-11-16T23:20:01.234+08:00
```

- 注释不参与 patch 语义，不会覆盖任何条目，也不影响用户自己写的 `insert` / 覆盖行；
- 触发依据是**文件内容**比较（`refresh()` 里 `inputs === lastInputs` 直接 return），所以只改时间戳就够，`touch` / 改 mtime 不算；
- 同一文件里只保留一行标记（脚本会替换而不是追加），文件不会越写越长。

脚本（`scripts/refresh-hmr.mjs`）：

```powershell
node <skill>/scripts/refresh-hmr.mjs             # 改写 $DSH_PROFILE_DIR/cordis.patch.yml 的标记行
node <skill>/scripts/refresh-hmr.mjs --dry-run   # 只显示要写什么，不落盘
node <skill>/scripts/refresh-hmr.mjs --print     # 打印当前标记行
node <skill>/scripts/refresh-hmr.mjs --file <patch.yml>        # 指定文件
node <skill>/scripts/refresh-hmr.mjs --profile-dir <profileDir> # 指定 profile
```

行为细节：

- 定位顺序 `--file` → `--profile-dir` → `$DSH_PROFILE_DIR` → `$DSH_HOME/profiles/$DSH_PROFILE`；
- patch 不存在时创建为 `[]` + 标记行（空 patch 等价于无操作，安全）；
- 只替换匹配 `^# dsh-hmr-refresh:` 的那一行，其余字节原样保留；
- 写入 `~/.dsh` 属于对 profile 的修改：**先直接尝试；被拒就带一次提权重试**（`danger-full-access`，审批里说明「只写 profile patch 的标记行」）——**不要把这件事丢给用户**。只有提权也被拒、或会话没有审批通道时，才请用户代跑，或改走插件页开关/重装（`plugin_manager` 的 apply 路径内部会调 `hmr.reconcileProfile()`）。不要先征询「要不要触发」，这一步是改插件流程的一部分。

触发之后：等 HMR debounce（默认 100ms）+ 重组耗时，再按 `SKILL.md` §4 验证——插件页该行状态、`restart required: <reason>` / `changed modules keep running their previous code` 警告、健康路由回 200。该行变 `failed` 表示新代码 import 失败：先修代码，再跑一次脚本重试。

**不要**为了制造变化去改 patch 的真实字段——那会顺带改变插件行为；也**不要**在宿主半没改的情况下反复触发（每次重组都会停掉相关条目再起来，属于无谓抖动）。

### HMR 行的现状

`dsh-base` 的 `hmr` 行（`@deepseek-ai/dsh-hmr`）默认在有 `profileContext` 时启用（`root: []` 表示不监听源码文件）。它的重组能力分两代，当前安装是后一代：

| 能力 | 重组内容 |
|---|---|
| 配置层（`reconcileProfilePatches`） | 应用 patch 变化、开关条目；已加载模块不动 |
| 配置层 + `recomposeProfile()`（`0.2.1-alpha.3` 起） | 额外发布新的运行时解析、替换磁盘上变过的已加载模块 → 装新包、改宿主半代码不用重启 |

### HMR 与重启边界

`dsh-hmr` 的 README 与 Plugin Manager 的 `restartReason` 是同一份清单（`lib/types/tools.js` 的 `RESTART_STEPS`）：

| 场景 | 结果 |
|---|---|
| 装插件、开关插件行、改 `config`、改已加载插件的宿主半代码 | 热重组，`application: 'applied'` |
| 仅启动型 profile（headless / sdk / acp 的 `- id: hmr, disabled: true`） | `no-hmr`，必须重启 |
| 已安装包换目录/link 目标，或替换 DSH 安装自带的同名包 | `package-moved`，先卸载再装 |
| 改动落在 DSH 自身进程加载的模块 | `host-module` |
| 改动落在 Loader 树外的插件（preset 行、`ctx.loader.create()`） | `unmanaged-plugin` |
| 拿不到 ESM 缓存（packed worker loader）或模块比较失败 | `module-comparison` |
| 手工 `pnpm add` 但没改 `dsh.profile.bundles` | 不触发重组（纯依赖变更），等下一次重组或重启 |

替换失败**不回滚**：旧代码不再运行，条目记为 `failed`，下一次重组会再 import 一次，修好文件/依赖后自动起来。

## 发版

1. 改 `package.json` 的 `version`，同步 README 的 changelog（中英各一份，写清**为什么**）。
2. 改过依赖就 `pnpm install`，确认 lock 同步。
3. `files` 白名单要包含实际发布物（`lib`、`cordis.patch.yml`、`README.md`、`docs`、`LICENSE`）——漏了 `cordis.patch.yml` 会让安装方装出一个**没有 patch 的空包**。
4. `npm publish`（`publishConfig.access: public`）。
5. 改过版本后，profile 里如果钉的是版本号而非 link，需要重新 `pnpm install`。

## 安全与护栏

- 改 `~/.dsh`（profile package.json / cordis.patch.yml / node_modules）需取得用户明确同意；它会影响该 profile 下的所有会话。**重启 DSH** 仍属高影响操作（会打断正在跑的会话），同样需要明确同意——但装插件本身通常不需要重启。
- 插件路由默认只对 loopback 开放；不要为了让外部访问而放宽校验。
- 插件代码跑在**宿主进程内**（完整权限），所以安装 bundle 属于高影响操作，要用户明确同意。
