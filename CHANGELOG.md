# Changelog

> 说明：本仓库的版本号（v1.x）是**文档与工具包**的迭代号。文中的"插件规范 2.2"是**插件格式规范**的版本，与 Anulus 应用版本、与本仓库版本号都是独立体系，互不推导。

## v1.4.0 (2026-11-28)

### 插件规范 2.2（增补，代际不变）

- **版本号**：插件规范与 NexusScript 由 2.1 升为 2.2（代际不变，`2.x` 清单仍全部可装）；宿主 `spec.rs`、示例、文档与 axbuild 模板同步
- **网页插件（`type "remote"`）**：新增不打包的插件形态——在 APP「插件管理 → 添加网页插件」登记名称、网址、描述、图标与所需权限即可，本地只保存 `.ns`，页面代码托管在作者服务器
- **SDK 与桥自动注入**：插件窗口加载完成后由宿主注入 `axplugin-sdk.js` 与消息桥；页面已自带 `window.AX` 时跳过注入；只在 `entry` 所在域名注入，跨域导航后不再注入
- **权限两段式**：导入时勾选的权限写入 `.ns`；首次调用未勾选的能力时宿主弹一次确认，允许后补写 `.ns` 并立即授权（本地插件仍为"打包即声明"）
- **地址校验**：仅接受 http / https，拒绝 localhost、私有网段与黑名单域名，http 给出明文传输警告

### 文档

- `01-插件格式规范.md`：§1 改为「插件格式（打包与非打包）」并新增 §1.1「网页插件」；§2.4 `entry` 约束补 remote 情形；§9 版本表与变更摘要更新为 2.2
- `02-打包教程.md` / `03-架构设计.md` / `04-API参考.md`：规范版本号同步为 2.2，补网页插件说明
- README（中 / 英）：分发形态由"两种"改为"三种"，当前规范改为 v2.2
- `samples/hello-plugin/plugin.ns`、`samples/axplugin-sdk.js`：规范版本号与注释同步为 2.2
- `tools/axbuild`：`SPEC_VERSION`、模板与工具说明同步为 2.2

## v1.3.0 (2026-11-15)

### 插件规范 2.1（增补，代际不变）

- **页面方向**：清单新增 `orientation` 字段（`portrait` / `landscape` / `auto` / `app`，缺省 `app` 跟随 APP）；新增运行时动作 `orientation.set`（只影响插件自己的窗口，不改用户设置）
- **多窗口模型**：外部导入的插件与小程序**一律单开独立窗口**，`surfaces.page` 的 `mode` 不再改变窗口形态；每个插件一个窗口，重复启动只聚焦，不再开第二个
- **插件互联（两项新权限）**：`plugin_info`（读取已安装插件/小程序清单，只读 id/名称/版本/作者/类型/target/enabled，不含图标与用户数据）、`plugin_launch`（链式启动其他插件/小程序，可附带启动载荷说明"为什么启动"）
- **新增动作与事件**：`plugin.info` / `plugin.launch` / `plugin.takeLaunch` / `plugin.launchRespond`；事件 `launch` / `launch_response`；载荷上限 64KB，链式启动按通道限频（5 次/分、50 次/天、300 次/月）
- **桌面快捷方式**：插件/小程序设置页可将自身添加到桌面（Android 8.0+），点击直接从桌面打开独立窗口

### 文档

- `01-插件格式规范.md`：字段表加 `orientation`；§2.7 槽位说明改为独立窗口；§7 新增 §7.4「插件互联（清单 / 链式启动 / IPC）」；§8 安全模型与 §8.1 残余风险按多窗口表述更新
- `04-API参考.md`：元数据表 / 权限表 / API 表 / 事件表补全新增项；新增「插件互联（清单 / 链式启动 / IPC）」小节；§6 槽位说明改为独立窗口

### 示例

- `samples/axplugin-sdk.js`：新增 `AX.setOrientation()` / `AX.followAppOrientation()` 与 `AX.plugins.{list,launch,onLaunch,respondLaunch,onLaunchResponse}`；移除已废弃的 `AX.surface.close()`（内嵌动画壳路径已移除）
- `samples/hello-plugin/plugin.ns`：补 `orientation` 与 `plugin_info` / `plugin_launch` 的注释示例（默认不开启）

## v1.2.0 (2026-11-01)

### 插件规范 2.1

- **版本体系分离**：插件规范版本（`2.1`）与 NexusScript（`2.1`）正式引入，与应用版本彻底解耦——两者标识的分别是"清单内容代际"和"App 迭代版次"，不是同一条数轴上的快慢；清单新增 `nsVersion` 字段，省略视为当前代际，同代内次版本不设限（`2.0`～`2.9` 都能装），只有代际不在宿主已实现集合内（如 `3.x`）才拒绝
- **清单字段补全**：`capabilities`（宿主能力面，未声明即拒绝）、`system`（借用系统权限组）、`surfaces`（宿主槽位）、`permissions.ai.expose`（对外工具契约）成为正式字段；`permissions.ai.functions` 仅作兼容保留
- **`id` 约束统一**：放开点号（反向域名可用）、强制全小写、≤128 字节、禁 `..` 与首尾点；文档与安装扫描器、打包工具改为一套口径（此前"文档要带点、扫描器不许带点"互相打架，导致照文档写的插件装不上）
- **系统权限键名统一**：`mic` → `microphone`、`geo` → `location`（旧键作为别名仍可解析）；新增媒体库 `images` / `video` 说明；明确系统权限写在顶层 `system [ ]` 而**不是** `permissions` 块里
- **契约对账**：新增 §2.9，说明 `AX.aiFunction` 与 `expose`、`AX.call` 与 `capabilities` 的一致性检查，以及工具 / 权限集合变更时的用户重确认流程

### 文档

- `01-插件格式规范.md`：新增 §2.5–§2.9（能力面 / 系统权限 / 槽位 / 多文件合并 / 契约对账）；§9 版本与兼容性重写为"三套版本号 + 兼容规则 + 变更摘要"
- `02-打包教程.md`：模板升级为 v2.1（含 `nsVersion` / `capabilities` / `system` / `surfaces`）；字段表补全；新增 §3.5「打包前的契约检查」
- `03-架构设计.md`：权限体系改为"三处声明"对照表（`capabilities` / `permissions` / `system`），补变更重确认与契约对账
- `04-API参考.md`：字段表补全并修正 `type` 取值（只有 `local` / `remote`，WASM 不是 type）；权限表修正 `office`（此前误标为"已移除"，实际已恢复为可用能力）；新增 `schedule` / `vcs` 权限与动作、`capabilities` / `tianshu.call` 动作；办公入口改为 `surfaces.office_entry`（原 `office { }` 顶层字段为旧写法）；示例改用 `expose`
- `README.md` / `README.zh-CN.md`：标注当前插件规范版本与版本体系分离

### 工具与示例

- `tools/axbuild`：版本号 1.0.0 → 1.2.0；模板升级为 v2.1 五段结构；`id` 校验收紧为宿主同口径（小写 / 点 / 禁 `..`）；`new` 与 `pack` 生成前统一校验；`info` 输出插件规范版本与容器版本
- `samples/hello-plugin/plugin.ns`：升级为 v2.1 写法（含 `nsVersion` / `capabilities` / `system` / `surfaces`）
- `samples/axplugin-sdk.js`：新增 `AX.capabilities()` 与 `AX.tianshu.call()` 封装；`AX.aiFunction` 注释改为 `permissions.ai.expose` 口径

## v1.1.0 (2026-09-30)

### 文档
- 格式规范新增 §2.4「清单字段约束」：安装扫描器强制执行的字段硬约束（`name` ≤ 40 字、`author` ≤ 30 字、`description` 兜底 ≤ 2000 字符等）
- 说明 `description`（应用介绍）上限由 200 字放宽至 2000 字符兜底：英文 200 字符（含空格）不够写；安装确认页介绍区改为内部滚动展示，长介绍不再影响安装
- README（中/英）新增「安装时安全扫描」特性说明：结构校验、未知权限拒绝、恶意启发式检测、风险红字、高危禁装
- SDK 新增插件对外 AI 接口（`AX.aiApi.*` / `AX.onAiApiRequest`）与语言识别（`AX.env.getLanguage()`），详见 `docs/04-API参考.md`

## v1.0.0 (2026-08-18)

### 初始发布
- 插件格式规范：NS 元数据语言、.axext 明文格式、.axex 加密格式（AES-256-GCM + 可选 Ed25519 签名）
- 打包工具 axbuild（Rust CLI）：keypair / new / pack / info 命令
- 开发文档：格式规范、打包教程、架构设计、API 参考
- 示例项目：hello-plugin 最小示例 + axplugin-sdk.js 参考 SDK
- CI/CD：GitHub Actions 构建与冒烟测试
- Issue/PR 模板、贡献指南、安全政策

### Bug 修复
- 修复 NS 解析器引号键名宽容处理不生效的问题（strip_quotes 辅助函数）
- 统一 SDK 心跳间隔为 3 秒，与 API 参考文档一致
- SDK 事件回调错误不再静默吞掉，改为 console.warn 提示
- 添加 plugin_id 字符集校验，防止非法 ID 生成无效包