# 版本更新日志 (Changelog)

## v4.10.0 (2026-12-23)

### ✨ 全面适配 Antigravity `2.43.0` 大版本更新与 `agy CLI 1.6.2`（新增 145 条词条 + 57 组动态正则）
词库总规模跃升至 **6,954 条精确词条 + 737 组动态正则**，全面覆盖 `Antigravity 2.43.0`（`+323.3 KB` 前端新增，官方 `i18n/` 词库从 `7,311` 扩充至 `7,577` 条）的全新特性，补齐官方简中未译的 10 条节日与 PDF 查看器文案，并无损吸收 135 条官方多词对齐译文及 57 组动态正则：
- **云端对话直连本机设备 (`Allow cloud conversations to access this device`)**：完整汉化云端会话复用本地终端权限与沙箱设置运行命令、设备可用状态 (`Available to your cloud conversations as ...`)、远程电脑权限加载与修改失败提示；
- **自定义第三方插件市场 (`Your marketplaces` / `Add marketplace`)**：完整汉化内置与自添加插件市场管理、未同步提示、同步时间与维护者信息（`$PLUGINS$ · Synced $TIME$` / `Maintained by ...`）以及添加失败报错；
- **跨会话记忆 (`Saved memories`) 与智能体「回复语言 (`Response Language`)」设置**：完整汉化跨本地对话记住偏好设置说明、智能体回复首选语言设置及系统语言自动匹配提示；
- **节日限额重置礼遇 (`Holiday gift` / `A holiday reset, on us`)**：完整汉化节日配额重置通知卡片（`Your Gemini usage limits have been reset!` / `Enjoy the reset! Happy holidays.`）及节日帽显示/隐藏开关 (`Hide holiday hat`)；
- **内嵌音视频播放器与 PDF 查看器 (`Play/Pause/Seek/Mute/Unmute/Expand video & audio` / `Loading PDF viewer`)**：完整汉化播放倍速、循环播放、按域名按需加载外部图片/音视频提示（`Click to load video/audio from ...` / `Loaded image/audio/video from ...`）及 PDF 查看器加载/失败提示；
- **新版 5 小时 / 每周 / 每日限额与超额计费提示、云端稀疏检出 (`Git ref` / `Sparse paths`) 与工作区自定义排序**：完整汉化全套限额刷新倒计时、随用随付超额用量提示、`/env-setup` 独立云端环境说明、终端超链接跳转安全确认及精确 DNS 主机名校验提示；
- **全生态同步**：验证 `2.43.0` 主进程 `dist/utils.js` 与 `dist/main.js` 双重注入钩子完全兼容，沿用零 Gatekeeper 弹窗隔离签名链路，同步更新远程控制浏览器扩展包、油猴脚本及 `Gemini.app` 内嵌补丁至 `v4.10.0`。

---

## v4.9.1 (2026-12-22)

### 🔧 修复 `Gemini.app` 新版内嵌 ZIP 正向字节对齐超限问题 & 适配 `agy CLI 1.6.1`
- **根因定位**：`Gemini.app` 升级至 `1.159.4.1815`（内嵌 `agy 1.5.31` 含 16 国语言包）后，旧版 [`core/gemini-hub-patch.py`](./core/gemini-hub-patch.py) 强制精简 SVG 图标并以 `compresslevel=9` 最高压缩比打包，导致重打包后的内嵌 ZIP 体积比原始槽位小了 `196,032` 字节，超出 ZIP EOCD 注释字段 `65535` 字节上限而报错（`ZIP 对齐差值超出范围: 196032`）。
- **双向自适应字节对齐（[`core/gemini-hub-patch.py`](./core/gemini-hub-patch.py)）**：
  1. 优先不精简任何原版图标以保留 100% 静态资源，仅在 `diff < 0` 空间不足时再按体积自适应精简低频 SVG 图标；
  2. 当 `diff > 65535` 时，自动按 `compresslevel` 阶梯（`6 → 4 → 2 → 1`）自然匹配原始压缩密度（实测 `Gemini.app 1.159.4.1815` 无需任何占位文件即精确落入 `58,662` 字节，全量 580 条目 CRC 校验通过且支持幂等重装）；
  3. 增加无压缩 `ZIP_STORED` 占位条目 (`__agy_i18n_pad__.txt`) 终极兜底（重装时自动剥离不叠加），并在检测到官方新版本未汉化二进制时自动刷新基准备份 `gemini-agy.bak`。
- **同步 `agy CLI 1.6.1`**：验证与 `Antigravity 2.42.0` + `agy CLI 1.6.1` 全链路兼容，并同步更新全套件、远程控制浏览器扩展包与油猴脚本版本号至 `v4.9.1`。

---

## v4.9.0 (2026-12-18)

### ✨ 全面适配 Antigravity `2.42.0` 大版本更新（新增 162 条词条 + 18 组动态正则）
词库总规模跃升至 **6,809 条精确词条 + 680 组动态正则**，在适配 `Antigravity 2.42.0`（`+532.1 KB` 前端新增，官方 `i18n/` 词库从 `6,957` 扩充至 `7,311` 条）及 `agy CLI 1.6.0` 的基础上，补齐官方简中包尚未翻译的 79 条全新界面文案，并无损吸收 83 条官方多词对齐译文：
- **远程控制一次性 10 位配对码与设备管理 (`Pair a new device` / `10-digit pairing code` / `Remote devices connected` / `Unpair`)**：完整汉化单次有效配对码与二维码链接生成、使用任一即双方失效说明、过期重生成、设备连接时间动态提示（`Connected N mins/hrs ago`）及解绑确认与失败提示；
- **停止当前轮次并立即发送 (`Stop & send`) 与 `Tab` 建议采纳**：完整汉化运行中途打断并立即发出新消息 (`Stop current turn and send now`)、采纳补全建议 (`Accept suggestion (Tab)`) 以及任务取消失败提示；
- **`Gemini` 原生音频直听与听写诊断 (`Native audio dictation`)**：完整汉化 `Gemini` 直接聆听录音开关说明，以及语音听写繁忙、许可证受限、账单异常、配额耗尽、网络 `HTTP/2` / `TLS` 检测拦截豁免提示；
- **插件与组合包自动更新、自定义 `MCP` 服务器与 `OAuth` 客户端**：完整汉化 `N updates available`、`N auto-updated`、`Updated N plugins`、启用前审查 `Hooks` (`Needs review`)、插件视图不可用引导、添加自定义 `MCP` 服务器（`Add custom MCP server`）与自有 `OAuth` 客户端配置；
- **独立「权限」设置页 (`Settings → Permissions`) 与暂停环境一键恢复加载**：完整汉化 `Permissions & domains` 统一网站访问清单说明、通用/语音设置副标题，以及暂停会话环境中点击恢复加载 `PDF`、图片、录音、音频、媒体与产物的全套交互；
- **电脑操控与浏览器协同、沙箱回溯及 `Chrome` 多配置 Cookie 导入**：完整汉化 `Using browser and computer`、`Using computer · Thinking…`、计时与 `Allow for N minutes`、签名者展示 (`Signed by ...` / `Unverified signature`)、在新沙箱中根据代码库状态回溯对话 (`Fork in New Sandbox`) 以及按 `Chrome` 配置文件导入 Cookie 的动态提示；
- **全生态同步**：同步验证 `2.42.0` 主进程 `dist/utils.js` 与 `dist/main.js` 双重钩子、沿用 `v4.8.1` 的零 Gatekeeper 弹窗隔离探针与旧票据清理签名链路，同步更新远程控制浏览器扩展包、油猴脚本及 `Gemini.app` 内嵌补丁至 `v4.9.0`。

---

## v4.8.1 (2026-12-15)

### 🛡️ 彻底根治 macOS 升级汉化时触发「已损坏，无法打开，你应该将它移到废纸篓」弹窗
- **精准定位根因（`syspolicyd` `OSStatus -67054`）**：旧版 `cli.js` 在修改 `app.asar` 后、尚未执行外层 `codesign --force --deep` 封包重签前，直接在 `.app/Contents/Resources/bin/` 内部通过 `spawnSync` 执行了 `language_server --help` 启动探针，导致 macOS `Gatekeeper (syspolicyd)` 对半修改态的 `.app`（外层仍挂 Google 旧签名、内部 `app.asar` 已变更）立即发起校验并弹出 `“Antigravity”已损坏，无法打开。你应该将它移到废纸篓。`。
- **三层根治修复 ([`cli.js`](./cli.js))**：
  1. 将 `signMacBinaryAtomic` 的独立签名、签名校验与 `--help` 内核启动探针全部移至 `.app` 包外的 `os.tmpdir()` 执行，通过后再复制到同卷原子替换 `inode`，**彻底杜绝在半修改态 `.app` 内部执行任何进程**；
  2. 为 `isMacBinarySignatureAndEntitlementsValid` 增加 `runProbe` 开关（默认 `false`），外层封包签名前仅做静态权限、签名与 JIT `entitlements` 校验，不再触发 `syspolicyd` 扫描；
  3. 在 `syncMacAsarIntegrityAndSign` 执行外层深度重签前，自动清除 Google 官方残留的旧版装订公证票据 (`Contents/CodeResources`)，避免重签后 `CDHash` 与旧装订票据冲突。
- 同步更新全套件及远程控制扩展版本号至 `v4.8.1`。

---

## v4.8.0 (2026-12-15)

### ✨ 全面适配 Antigravity `2.41.1` 大版本更新（新增 658 条词条 + 28 组动态正则）
词库总规模跃升至 **6,647 条精确词条 + 662 组动态正则**，在适配 `2.41.1`（`+611 KB` 前端新增，官方首次内建 16 国语言 `i18n/` 资源架构）的基础上，深度补齐官方简中包尚未翻完的 147 条全新界面文案，并无损吸收 511 条官方多词对齐译文：
- **一键迁移其他 AI 编程工具配置 (`Migrate your stuff?` / `Import to Antigravity`)**：完整汉化自动扫描并导入 `Claude Code`、`OpenAI Codex` 与 `Cursor` 的规则、技能、MCP 服务器与本地会话全流程；
- **实时浏览器元素点选器 (`Add a page element to chat`) & 高风险操作拦截**：完整汉化网页元素拾取、方向键定位、`High-stakes browser action` 与外部跳转拦截提示；
- **上下文窗口指示器 (`Context window indicator`)、悬浮输入框 (`Floating chat input`) 与成果截图缩放**：完整汉化发送按钮旁上下文占用提示、侧边栏最大化悬浮输入栏、表格全屏展开 (`Expand table`) 及已完成应用成果截图预览；
- **`Google Drive` 超大文件上传指引 (`Use @drive`) & Hooks 生命周期可视化说明**：完整汉化超大文件夹引导至 Drive 引用、`Runs before/after tool calls`、`Runs on every user prompt`、企业 MCP 白名单与服务器 URL 严格校验提示；
- **官方多语言灰度无缝兼容**：`2.41.1` 官方原生 `i18n/zh-CN.json` 当前仍处于 `enable-i18n` 灰度且遗漏最新 147+ 条文案；无论官方开关是否启用，本补丁均能完整覆盖界面、Electron 原生菜单、`language_server` 中文会话标题、远程网页扩展及 `Gemini.app` 内嵌版，同步更新至 `v4.8.0`。

---

## v4.7.0 (2026-12-13)

### ✨ 全面适配 Antigravity `2.40.0` 最新版本（新增 95 条精选词条 + 22 组动态正则）
词库总规模升级至 **5,989 条精确词条 + 634 组动态正则**，完整覆盖 `2.40.0` 全新特性与交互文案：
- **双模式浏览器 (`Workspace Browser` vs `Local Chrome`) 与标签页静音控制**：完整汉化隔离工作区浏览器、本地 `Chrome` 标签页接入与分屏视图说明、实时观看 (`Watch live`) 及标签页静音/取消静音 (`Mute Tab` / `Unmute Tab`)；
- **新版模型选择器与模式/思考强度重构**：完整汉化 `Mode`、`Choose model for ...`、`About thinking effort`、`Out of quota · resets in ...` 与 `Banked resets vault`（存量重置券金库）；
- **排队消息拖拽重排、插件跨端热生效与 Swarm 入口**：完整汉化排队消息顺序调整 (`Reorder`)、消息立即发送策略提示、插件在下一条消息生效并跨桌面/远程自动同步文案以及 `Open the Swarm UI`；
- **团队项目邀请收件箱与企业策略提示**：完整汉化项目邀请接受/拒绝卡片（`1 invite` / `Accept invitation` / `Invited by @...`）、各类会话操作失败提示及企业管理员策略文案；
- **同步验证 `2.40.0` 双重主进程钩子、`language_server` 中文标题补丁、固定证书重签与 `Gemini.app` 内嵌注入 100% 通过**，同步更新远程控制浏览器扩展包与油猴脚本至 `v4.7.0`。

---

## v4.6.0 (2026-12-08)

### ✨ 全面适配 Antigravity `2.39.0` 大版本更新（新增 377 条精选词条 + 80 组动态正则）
词库总规模提升至 **5,894 条精确词条 + 612 组动态正则**，全面覆盖 `2.39.0`（`+489 KB` 前端新增）全部核心新特性：
- **引导式模型选择与推荐思考强度 (`Guided model selection`)**：完整汉化自动推荐思考深度开关、手动切换提示及会话模型选择器文案；
- **远程 MCP 服务器 URL 直连与 OAuth 认证 (`Your MCP servers`)**：完整汉化通过 URL 添加远程 MCP 服务器、OAuth 登录、连接状态（`Connected` / `Expired` / `Not signed in`）与凭据重连交互；
- **电脑实时视图、操控步骤回放与原生隐私护盾 (`Computer view` / `Computer steps`)**：完整汉化电脑实时预览流、步骤回放记录、密码框/隐私规则自动遮挡提示（`Window hidden for privacy`）与「由我亲自输入 (`I’ll enter it`)」交接交互；
- **多方案切换 (`Your plans` / `Select plan`) 与 5 小时额度限额提醒**：完整汉化个人免费版、Google One、`Gemini Enterprise`、`Gemini platform API` 按量付费选项及 5 小时配额重置提示；
- **会话暂缓 (`Snooze`)、置顶整个项目、侧边栏团队智能体与话题路由**：完整汉化 `Snooze` / `Wake now`、`Pin Entire Project`、侧边栏团队智能体筛选、消息引用回复、话题路由及细粒度权限保存规则（`Save rule to always allow ...`）；
- **外观表情动画 (`Agent emotes`)、Git Amend 修订提交与内置浏览器串流视口 (`Streamed browser viewport`)**：完整汉化所有新增交互与错误提示，同步更新远程控制浏览器扩展包与油猴脚本至 `v4.6.0`。

---

## v4.5.1 (2026-12-05)

### 🎨 深度全量补齐（新增 433 条精确词条 + 179 组动态正则）
- **全面深度扫描 `Antigravity 2.38.0` 完整前端包 (`main.js`)，补齐所有设置页、侧边栏与弹窗遗漏文案**：
  - **模型配置与订阅卡片**：补齐 `You are subscribed to the best Google AI plan.`、`Available AI credits: N`、编排器设置说明（`Orchestrator Settings` / `Orchestrator Model` / `Model selection`）、`API Keys` 内联超链接拆分句（`your Google AI Studio key` + `to use Gemini models at API pricing for chats on this computer.`）以及存量重置券 (`Banked Resets`) 剩余数量与到期提示；
  - **侧边栏与列表动态标签**：补齐 `Show N More`、`Show all (N)`、`Show more (N)`、`Show submitted (N)`、`Reset (N)`、`Add (N)` 等动态计数按钮及各类搜索空状态提示（`No settings/sites/messages match “...”`）；
  - **浏览器、环境凭据、快捷键、语音、电脑操控与项目信任**：补齐浏览器错误页与 `Chrome` 远程调试/Cookie 导入提示、网络密钥与环境变量说明、快捷键录制与冲突提示、27 种听写语言名称、电脑操控 (`Computer Use`) 系统权限引导与敏感操作确认卡片、项目受限模式及自动化配置全套文案；
- **词库三层源码全量回写同步**：将 `v4.3.0 ~ v4.5.0` 的 615 条精确词条与 15 组正则完整回写至 `dict/src/`，词库编译管线 (`npm run build:dict`) 现输出 **5,517 条精确词条 + 532 组动态正则**，100% 通过四重质量门禁。
- **同步更新远程控制浏览器扩展包 (`antigravity-remote-zh-extension.zip`)、油猴脚本与 `Gemini.app` 内嵌补丁至 `v4.5.1`**。

---

## v4.5.0 (2026-12-05)

### ✨ 新增功能与版本适配 (Features & Compatibility)
- **全面适配 Antigravity `2.38.0` 大版本更新（新增 261 条精选中文词条，词库总数达 5,084 条 + 353 条动态正则）**：
  - **自带 Google AI Studio API 密钥直连 (`API Keys`)**：完整汉化设置中的 `API Keys` 表单、密钥显示/隐藏、删除与重置提示；
  - **存量额度重置券 (`Banked Resets`)**：完整汉化重置券计数、确认弹窗、立即恢复 100% 配额提示及家庭组权限说明；
  - **内置浏览器导入 Chrome 会话 Cookie & 下载白名单**：完整汉化 `Import from Chrome`、Chrome 配置文件选择、按网站勾选导入、`Browser File Downloads` 及 `Approved Sites` 全部文案；
  - **电脑操控 (`Computer Use`) 按应用权限与敏感操作确认卡片**：完整汉化 `Computer use: app permissions`、`Device Control and Data Access`、敏感操作弹窗与「由我亲自接管 (`Take over myself`)」交互；
  - **技能上传管理、工作区信任模式与节日彩蛋**：完整汉化 `Add Skill` / `Upload to Remote`、`Restricted Mode`、`Hide name and email` 以及 `Seasonal touches`（飘雪节日彩蛋开关）。
- **整合 Windows 官方更新后无感自动续汉化机制 & 主进程钩子加固**：
  - 集成 Windows 端 `patchUpdaterFile` 更新前守护自检与静默重汉化后自动拉起中文客户端逻辑；
  - 强化 `patchUtilsFile`（支持 `getHubWebContents(win)`、`did-navigate-in-page` 与去重防重入标记 `__agyI18nHooked`）；
  - 修复 `core/gemini-hub-patch.py` 在词库持续扩容时的内嵌 ZIP 空间自适应精简机制，确保 `Gemini.app` 补丁在词库突破 5,000 条后依然严格字节对齐无报错。
- **验证 `2.38.0` 双重主进程注入钩子与 macOS 固定证书签名 100% 稳定通过**，同步更新远程控制浏览器扩展包与油猴脚本至 `v4.5.0`。

---

## v4.4.0 (2026-12-01)

### ✨ 新增功能与版本适配 (Features & Compatibility)
- **全面适配 Antigravity `2.37.0` 最新版本（新增 20 条专属中文词条）**：
  - 完整汉化 `2.37.0` 新增的 **对话内配置/编辑远程自动化**（`Set up remote automation in chat` / `Edit in chat`）、**消息引用块与线程链接复制**（`Quoted message` / `Copy thread link` / `Remove your reaction`）、**沙盒预览异常提示**（`Sandbox is not running` / `Too many queued sandbox preview requests`）以及 **AI 订阅额度与方案提示**（`Starter Quota` / `Higher limits on AI Pro` / `Upgrade to AI Ultra`）；
  - 实测确认 `2.37.0` 的 `dist/utils.js` (`AGY-I18N-UTILS`) 与 `dist/main.js` (`AGY-I18N-MAIN-WC`) 双重主进程注入钩子 100% 命中，且 macOS 固定开发者证书重签与 `TCC` 权限跨版本无损保留。
- **同步更新远程控制网页扩展（`browser-extension/antigravity-remote-zh-extension.zip`）与油猴脚本至 `v4.4.0`**。

---

## v4.3.0 (2026-11-30)

### ✨ 新增功能与跨版本适配 (Features & Compatibility)
- **全面适配 Antigravity `2.32.x` ~ `2.36.0` 主进程底层架构重构（彻底解决 `2.34.0+` 掉汉化问题）**：
  - 升级 [`cli.js`](./cli.js) 的 `patchUtilsFile`，完整兼容 `2.34.0+` 引入的 `loadHubWindowUrl(win, url, ...)` 与 `WebContentsView` (`hubContents`) 窗口加载链路，同时保留对旧版 `win.loadURL` 的向后兼容；
  - 在 `patchMainFile` 中新增 Electron 主进程全局 `app.on('web-contents-created')` 双重兜底注入钩子（精准匹配本地 `127.0.0.1`/`localhost` 与官方 `antigravity.google(.com)` 视图，绝不干扰内置浏览器访问外部网页），即使官方未来再次重构 `utils.js` 也能自动生效。
- **全面补齐 Antigravity `2.32.1` ~ `2.36.0` 最新界面词库（累计新增 450+ 精选中文词条）**：
  - **`2.32.x`**：多智能体实时监控画布（`All agents`、`Filter agents`、暂停/恢复智能体）、隐私遮挡提示、`SSH` 主机直连管理、云端克隆到本地及快捷键增强；
  - **`2.33.0`**：插件合集套件（`Bundles` / 添加与审查套件）、内置浏览器浏览数据与按网站管理 Cookie、宿主麦克风流式语音听写与诊断、随手问一键插入主会话；
  - **`2.34.0`**：自定义侧边栏与筛选排序、编排器与执行器双模型架构（`Orchestrator Model` / `Executor Model`）、对话内联权限审批卡片与细粒度沙盒规则、常规设置（`Interface Layout`、`Queued messages` 等）；
  - **`2.35.1`**：侧边栏收件箱模式（`Inbox Mode` / 已解决 / 运行中分区）、跨项目移动会话、随手问转为独立新会话、自定义智能体创建与语音听写多语言优先级；
  - **`2.36.0`**：网络密钥（`Network Secrets`）与环境变量安全管理中心（含 `.env` 批量解析与允许域名白名单）、右侧辅助面板悬浮输入框、会话内与全局设置搜索、表情回应、线程回复及独立 `Git Worktree` 会话分支。
- **同步更新远程控制网页扩展与油猴脚本至 `v4.3.0`**，并将「每次更新汉化自动同步递增版本号、中文更新日志与 GitHub Release」写入技能规范。

---

## v4.2.0 (2026-11-12)

### 🛡️ 核心修复与加固 (Fixes & Hardening)
- **macOS `language_server` 独立原子重签与启动探针熔断机制 (`signMacBinaryAtomic`)**：
  - 根治 macOS (Apple Silicon `arm64`) 下原地修改 `Contents/Resources/bin/language_server` 且未被外层 `codesign --deep` 覆盖导致的 `Language server exited unexpectedly (code=null, signal=SIGKILL)` 启动报错；
  - 所有二进制更新一律先写入独立临时文件（分配全新 `inode`，绝不污染正在运行进程的内存映射页），显式保留 `<key>com.apple.security.cs.allow-jit</key><true/>` 权限声明与 `0755` 可执行权限；
  - 替换前强制执行 `codesign --verify` 签名校验与 `spawnSync(tmpBinPath, ['--help'])` 真实内核启动探针测试，通过后才执行 `fs.renameSync` 原子替换，并按「先签内部 `language_server`，再签外层 `Antigravity.app`」顺序同步更新 `CodeResources` 封条。
- **清理 macOS `.app` 包内冗余残留与停用后台轮询守护 (`cleanMacBundleStrayFiles`)**：
  - 将 `language_server` 备份迁移至 `.app` 包外安全目录 (`~/.gemini/antigravity-chinese-backup/`)，彻底避免包内冗余文件破坏 `Antigravity.app` 整体签名校验，并在 macOS 下停用 `apply-staged` 后台轮询进程。
- **左侧会话列表标题精准词典映射与生命周期防抖 (`syncConversationTitles`)**：
  - 仅对精选词典中明确收录的描述性英文标题执行中文映射与持久化，严禁调用在线机翻强行音译英文专有名词或项目名称（如 `Claude Cage`、`VMRack VPS` 等保持英文原样）；
  - 新增运行时热重载生命周期清理机制（自动销毁旧实例的 `MutationObserver`、定时器与事件监听），彻底消除多实例并发导致的文本跳动。

---

## v4.1.0 (2026-11-12)

### ✨ 新增功能 (Features)
- **macOS 固定证书签名与 TCC 权限跨版本永久保留 (`resolveMacSigningIdentity`)**：
  - 自动探测本机钥匙串中的开发者代码签名证书（如 `Apple Development` / `Developer ID`），优先使用固定证书对 `Antigravity.app` 及所有 `Helper` 进程签名；
  - 将系统 `TCC` 权限校验规则从每次升级必变的临时哈希（`cdhash`）升级为固定证书身份校验，彻底解决客户端升级并重签汉化后「**完全磁盘访问权限**」（如从微信直接拖拽图片提示 `无效的媒体文件`）与「**辅助功能**」（如 `agent-desktop` 无障碍控制）失效的问题；
  - 支持环境变量 `AGY_CODESIGN_IDENTITY` 自定义签名身份，并在无证书环境下自动平滑回退至 `Ad-hoc (-)` 签名。
- **全面适配 Antigravity `2.29.x` ~ `2.31.0` 最新版本（新增 700+ 词条与动态正则）**：
  - 完整汉化 `2.30.0` / `2.31.0` 新增的 **协调器 (`Coordinators` / `New Coordinator`)**、**随手问 (`Ask /btw` 侧边快速问答浮窗)**、**语音转录摘要 (`Voice Transcript Summary`)**、**无障碍模式 (`Accessibility Mode`)**、**通知增强 (`Notifications`)** 以及 **云端工作区 (`Cloud Workspaces`)** 全部界面文案。
- **CDP 词库纪元热重载引擎 (`__AGY_HOT_RELOAD_DICT__`)**：
  - 在 [`core/i18n-runtime.js`](./core/i18n-runtime.js) 中引入 `engineEpoch` 纪元属性隔离与 `requestAnimationFrame` 队列去重，热更新词库时无需刷新窗口即可立即重扫并替换已渲染 DOM 节点。
- **Gemini 桌面版内嵌 Antigravity 联动汉化 (`core/gemini-hub-patch.py`)**：
  - 支持在 macOS 下自动检测并为 `Gemini.app` 内嵌的 `agy` 二进制资源包同步注入中文界面。

---

## v4.0.0 (2026-10-15)

### ✨ 新增功能 (Features)
- **标准 Antigravity Skill 封装**：新增根目录 [`SKILL.md`](./SKILL.md) 及插件内嵌技能定义，支持智能体自动识别并执行安装、更新、诊断、自愈启动与还原工作流。
- **macOS & Windows 双平台编号一键脚本**：
  - 新增 [`macOS/`](./macOS) 与 [`Windows/`](./Windows) 专属目录，按 `1-安装更新`、`2-检查状态`、`3-自愈启动`、`4-卸载还原` 编号排序，开箱即用。
  - 1 号脚本内置 GitHub 云端词库增量同步引擎，自动拉取新增词条并保护本地定制逻辑。
- **macOS `ElectronAsarIntegrity` 签名自愈引擎**：打包 `app.asar` 后自动计算 Header SHA256 并写入 `Info.plist`，配合 `codesign --force --deep --preserve-metadata=entitlements --sign -` 彻底解决 macOS 客户端修改后闪退问题。
- **CDP 0.1 秒实时热挂载**：自动读取 `DevToolsActivePort` 向正在运行的桌面版窗口实时注入中文界面，无需重启客户端即可生效。

### 🛡️ 核心优化与修复 (Optimizations & Fixes)
- **原版思考保护边界 (`isThinkingContentBoundary`)**：在 [`core/i18n-runtime.js`](./core/i18n-runtime.js) 中将思考折叠框内容区（`div[role="group"]`）设为受保护边界，仅汉化「思考中... / 已思考 XX 秒」标题按钮，彻底杜绝静态词典对原生思考过程的逐词硬翻。
- **无损中文输出规范 (`AGENTS.md`)**：清理 3 倍重复规则注入与多余钩子，仅保留全局插件内唯一一份 [`AGENTS.md`](./plugins/chinese-toolkit/rules/AGENTS.md)——内部推理（`Thinking`）保持原版自然状态，所有面向用户的输出与工具状态提示（`toolAction` / `toolSummary`）100% 使用简体中文。
- **`app.asar` 体积瘦身 75%**：改为始终从官方纯净备份 `app.asar.bak` 解包，配合 `--unpack-dir` 与单源 `agy-i18n-bundle.js` 注入，将打包体积从 `19.1 MB` 降至 `4.8 MB`。
