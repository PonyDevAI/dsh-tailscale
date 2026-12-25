# CHANGELOG

## 0.2.12 — 2026-12-25

### 变更
- `engines.dsh` 上界放宽为 `<0.5.0-0`（`>=0.2.0-rc.2 <0.5.0-0`），纳入 DSH 0.4 系列；按 0.4.0-alpha.1 升级指南与源码核对，本版无代码改动。

## 0.2.11 — 2026-12-24

### 变更
- 插件图标改用 **Tailscale 官方标志**（官方 `tailscale/tailscale` 仓库 `client/web/src/assets/icons/tailscale-icon.svg` 的 3×3 圆点几何，BSD-3-Clause，© Tailscale Inc.，按 36×36 重绘）；README 补充图标署名与商标说明。

## 0.2.10 — 2026-12-24

### 变更
- 插件管理页显示元数据：新增 `locale/zh.json` / `locale/en.json` 的 `meta.title`、`meta.description` 与 `icon.svg`（36×36），package.json 导出 `./locale/*.json` / `./icon` 并加入 `files`。此前插件页只显示包名，无图标与描述。标题：中文「Tailscale 远程入口」/ English「Tailscale remote access」。

## 0.2.9 — 2026-12-19

### 修复
- **DSH 0.3 兼容**：自挂 HTTP 路由改为 `register({ auth: 'required' })` 声明式鉴权。0.3 起 `connection.admit()` 会访问 `connection.authentication` 子服务，未注入该服务的 fiber 调用会抛 `cannot get property "connection.authentication" without inject`，导致前缀路由全部 400（前端表现为「加载失败」/空数据）。
- handler 内的 `admit()` 保留为 0.2.x 兜底：仅在命中该注入错误时回落到声明式鉴权；admit 的其它异常仍返回 500 `tailscale/admit-failed`，行为不变。
- `engines.dsh` 放宽为 `>=0.2.0-rc.2 <0.4.0-0`（在 0.3.0-rc.4 上实测路由 200/401 正常）。

## 0.2.8 — 2026-10-26

### 变更
- 插件 `name` 对齐 PonyDev 插件约定：由包名 `@ponydev/dsh-tailscale` 改为短名 `dsh-tailscale`（与 `dsh-im` / `dsh-phone` / `dsh-system-hud` / `dsh-model-usage` 一致）；`ctx.tailscale.describe().name` 同步。
- npm 包名、bundle patch 的 `name` 引用与客户端 ModuleLoader id 不变，安装/加载方式不受影响。

## 0.2.7 — 2026-10-26

### 变更
- 隐私清理：文档、fixtures 与冒烟测试里的真实 tailnet 域名、CGNAT IP、设备序列号、本机绝对路径与真实设备规模统一替换为示例值
- 新增 `scripts/check-privacy.mjs` 隐私门禁，接入 `npm run check`、CI 与 release workflow
- npm `files` 的 `docs` 收紧为 `docs/*.md`，不再把 docs 截图打包进发布物
- 截图：删除含真实在线数/设备信息的设置页与设备清单图，只保留不含真实数据的 `02-header` / `04-update`，README 与 DESIGN 同步

## 0.2.6 — 2026-10-24

### 修复
- 设置页头部版式对齐 dsh-model-usage：标题 + 版本 + 操作按钮在同一行（按钮右对齐），描述改为独立一行；不再出现按钮被挤到第二行或描述折行。

## 0.2.5 — 2026-10-24

### 新增
- 设置页头部补齐操作按钮组：**GitHub**、**问题反馈**、**检查更新**，与「刷新」一起右对齐排布；窄宽度时自动换行（对齐 dsh-model-usage 的交互）。
- 更新检查的版本号改为每次读取 package.json（本地 bump 后无需重启宿主）。

### 变更
- 设置页描述文案缩短，避免和按钮组挤在一起。

## 0.2.4 — 2026-10-24

### 变更
- 设置导航项改名并换图标：名称由「远程访问」改为 **Tailscale**，图标使用 Tailscale mark（深色圆角方块 + 九点）；DSH 设置导航图标没有插件扩展字段，这里通过给导航行注入 mark 并隐藏默认齿轮实现，升级不兼容时自动退回默认图标、功能不受影响。

## 0.2.3 — 2026-10-24

### 修复
- 头部图标不再继承按钮的“次要灰”状态：mark 固定品牌色（浅色主题近黑底白点 / 深色主题近白底黑点），未选中、hover、选中观感一致；悬停不再改变图标颜色。

## 0.2.2 — 2026-10-24

### 变更
- 会话头部图标改为 Tailscale 官方风格 mark（深色圆角方块 + 3×3 九点），在线状态仍由右下角圆点表示；比原来的“六个点”更容易辨认。

## 0.2.1 — 2026-10-24

### 新增
- 远程入口和登录链接都支持**本地二维码**：手机扫一下即可打开（入口二维码给已登录设备，登录链接二维码用于首次登录/新设备；二维码在浏览器本地生成，不含任何外部请求）。
- 验证 npm Trusted Publisher（OIDC）自动发布链路：tag `v0.2.1` 由 GitHub Actions 直接发布，无需本地 2FA。

## 0.2.0 — 2026-10-24

### 新增
- 统一系统 Tailscale 向导：检测 → 自动安装（brew 优先，官方 pkg + 系统授权回退）→ 启动 → 登录（AuthURL 本地二维码 / auth key）→ 配置 hostname，全部在「设置 → 远程访问」内完成。
- 设置页新增安装卡（含安装进度日志轮询）、Tailscale 登录卡（本地二维码 + auth key）、节点 hostname 卡（二次确认）。
- 会话头部 Tailscale 图标：绿/红/灰状态点、悬停摘要、30 秒轮询（页面隐藏暂停）、点击直达「设置 → 远程访问」。
- 检查更新：设置页标题右侧显示当前版本，一键对比 npm 最新版并给出升级命令（10 分钟缓存）。
- 新增 RPC：`setup` / `install` / `start` / `auth-url` / `login` / `hostname` / `update-check` / `status`；`summary()` 与 `snapshot()` 带 setup 信息。
- 发布物料：CI、Release（tag 触发 + npm Trusted Publishing）、AGENTS/CONTRIBUTING/RELEASE、i18n 与 release-notes 脚本、UI 截图。

### 修复
- HMR 重载竞态：旧实例的异步 dispose 可能撤掉新实例的入口；状态文件记录 `instanceId`，旧实例不再撤销他人路由与 trustedHosts。
- 入口漂移自愈：自动发布后 1.2s 校验重建 + 60s 低频自愈，覆盖外部 `serve reset`、Tailscale 重启等场景。
- App Store 版 Tailscale CLI 在无 `TERM` 环境下的"假成功"（stdout 报 GUI 失败、exit 0）：子进程补 `TERM` 并校验版本输出。
- 发布失败不再留孤路由：创建/认领后若状态写入或信任桥失败会回滚；撤回失败会如实上抛，不静默留下指向已退出进程的路由。

### 安全
- auth key 只走 0600 临时文件 + `tailscale up --auth-key=file:`，不出现在进程参数、日志、状态文件；错误信息做 `tskey-***` 正则脱敏。
- 二维码由 vendored MIT `qrcode-generator` 在浏览器本地生成，AuthURL / 登录链接不出本机。
- `/tailscale/*` 全部经过 `connection.admit()`；不启用 Funnel；不改系统节点身份除非用户显式二次确认。

## 0.1.1 — 2026-10-24

### 新增
- 会话头部 Tailscale 图标（在线/离线状态点、打开设置）。
- `POST /tailscale/status` 轻量状态端点。

### 修复
- HMR 重载竞态与入口漂移（见 0.2.0 修复项）。

## 0.1.0 — 2026-10-24

### 新增
- 远程入口：`tailscale serve` 四态认领（absent/exact/stale/conflict）、运行期 trustedHosts、登录链接、退出只撤自己那条路由。
- `ctx.tailscale` 服务：`status/devices/device/publication/health/snapshot/publish/unpublish/loginUrl/probe/subscribe`。
- 设备感知与初始设置页（状态/入口/设备/诊断）。
