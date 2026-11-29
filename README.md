# dsh-compat

给 DeepSeek Harness（dsh）的插件生态补三样上游没有的东西：**菜单/弹层可读性**、**移动端性能**、以及**「这个插件在你这台机器上到底能不能加载」的可见性**。

> **先说清楚一件事**：本插件早期的核心功能是「坏插件不连坐白屏」的 **L2 加载器隔离补丁**。从 dsh `0.2.2-rc.3` 起，上游已自己内建了逐条目隔离，**这个补丁现在默认不再打**（判为 `retired`）。所以**今天装它，主要买的不是 L2**，而是下面标 ✅ 的那几项。详见 [关于 L2：它现在为什么是空转的](#关于-l2它现在为什么是空转的)。

## 它现在提供什么

| 你遇到的症状 | 组件 | 当前状态 |
|---|---|---|
| 弹出菜单/下拉是半透明的，看不清 | **L3 · 菜单不透明**（`css/opaque.css`） | ✅ 生效中——上游 `0.2.3-alpha.2` 仍是半透明（浅色 70% / 深色 64% 不透明度 + `blur(40px)`），本插件用 `!important` 锁成实色并关掉模糊 |
| 手机上 UI 动画卡顿 | **L3 · 触屏性能**（`css/perf.css`） | ✅ 生效中——仅 `pointer: coarse` 设备，关弹层模糊、动画时长归零 |
| 想知道当前装的插件到底能不能加载 | **插件页「兼容性」tab** | ✅ 生效中——插件管理页逐条列出判定与原因，详情页还有角标与展开段落 |
| 装插件前想体检一下 | **L4 doctor** | ✅ 生效中——`node bin/doctor.mjs`，静态检查平台声明与依赖可达性，支持 `--json` |
| 装了个坏插件导致整页白屏 | **L2 加载器隔离补丁** | ⚠️ **已退役**（上游自己做了）；只在旧宿主（≤ `0.2.2-rc.1`）上仍然生效 |
| 老 WebView 缺 `crypto.randomUUID` / `AbortSignal.any` | **L3 · polyfills** | 🟡 兜底——只补缺失，现代环境等于 no-op |

## 关于 L2：它现在为什么是空转的

dsh `0.2.2-rc.3` 起，`dsh-client-modules` 已经内建了 **`start()` 逐条目 catch**：单个插件加载失败只被记录并隔离，不再拖垮整页；本补丁针对的 B2 目标（audit 前清 FAILED 条目）也已迁出该包。所以本插件把目标登记为 **`retired`**（退役）：命中就不再写任何字节。

**保留它的意义是「哨兵」，不是「打补丁」**：

- 上游哪天又把这块改回「失败即连坐」，`patch.mjs --check` / `selfcheck.mjs` / 兼容性 tab 会立刻报 **`drift`**，而不是等你页面白屏了才发现；
- 旧宿主（仍在跑 `0.2.2-rc.1`）装同一份插件时，补丁照旧可打（manifest 保留着 rc.1 的 pristine/patched 锚点）。

判据是两级的（避免上游一改字节就误报）：

1. **哈希快路径**：`retired.sha256` 是数组，已知版本的字节命中即退役；
2. **结构判据**：`retired.signature` —— `must` 里的特征全部出现、`mustNot` 里的特征一个都不出现。比如 `0.2.3-alpha.2` 重构了 `client.js` 的字节但语义没变，靠这条认出来。

特征缺失一律回 `drift`，**不做猜测**。

想看当前状态：

```bash
node bin/patch.mjs --check     # 一行就能看出 retired / patched / drift
```

## 安装

**环境要求**：dsh ≥ 0.2.1-rc.3（官方版即可；[termux-dsh](https://github.com/Starsky16/termux-dsh) 已归档，2026-11-21）；Node ≥ 24.2。

**从插件市场安装**：在 dsh 的插件市场搜索 `dsh-compat`（已收录），或按下面任一方式装。

三种方式任选其一（装完即生效，无需手工改配置）：

```bash
# ① 一行命令直装（推荐，自动跟随 GitHub 仓库）
dsh plugin --profile <你的profile名> add https://github.com/Starsky16/dsh-compat.git

# ② 锁定版本：从 https://github.com/Starsky16/dsh-compat/releases 下载 .tgz 后
dsh plugin --profile <你的profile名> add ./dsh-compat-0.1.8.tgz

# ③ 本地开发：clone 后指向目录
git clone https://github.com/Starsky16/dsh-compat.git
dsh plugin --profile <你的profile名> add ./dsh-compat
```

**体检工具（doctor）单独用**，不用装进 profile：

```bash
git clone https://github.com/Starsky16/dsh-compat.git
node dsh-compat/bin/doctor.mjs        # 逐个报告 profile 里插件的体检结果
```

## 各平台支持情况

| 平台 | L2 隔离补丁 | L3 垫片 | L4 体检 |
|---|---|---|---|
| **Linux（DSHBox / 源码 / npm 全局装 dsh）** | 自动探测宿主树；新版本通常 `retired`（无需打） | ✅ | ✅ |
| **Termux**（[termux-dsh](https://github.com/Starsky16/termux-dsh)，已归档） | ✅ 旧宿主可打 | ✅ | ✅ |
| **Linux / macOS 桌面** | 自动探测，没找到相关组件就静默跳过 | ✅ | ✅ |
| **Windows 桌面** | ❌ 不支持（官方 dsh 的核心文件打包在 app.asar 内，不可修改） | ✅ | ✅ |

装完重启 dsh 即生效。

## 常见问题

**装完没有效果？** 重启 dsh（插件在启动时注入）。Termux 用户确认用的是 termux-dsh 的 dsh。

**「兼容性」tab 显示不可用怎么办？** 那是 doctor 的静态判定：按行里给出的缺失项处理（多半是该插件依赖的 client 半区在当前 dsh 版本里不存在，等插件作者适配或换版本）。命令行的等价用法：`node bin/doctor.mjs`。

**L2 那行显示 `retired` 正常吗？** 正常，这是**期望状态**——说明上游已内建隔离，不需要本插件打补丁。只有 `drift` 才需要看一眼：那表示上游又改动了这块代码、而特征判据没能确认，去 `CONTRIBUTING.md` 的 L2 章节按流程重新判定。

**想关掉某个功能？** 环境变量 `DSH_COMPAT_DISABLE_L2_SELFCHECK=1` 关闭补丁自检；L3 的弹层修复与性能开关随插件启停，卸载插件即全部还原（若在旧宿主上打过补丁，用 `bin/patch.mjs --revert` 撤销）。

**菜单还是半透明的？** 0.1.3 起 L3 会把菜单材质**锁定为不透明**（不再跟随宿主主题，也没有开关）；如果仍是半透明，说明新版没加载——重启 dsh，并确认 profile 里的 dsh-compat 是 0.1.3 及以上。

**插件本身有 bug？** 本仓只管「装得上、崩了不连坐」，不修插件业务逻辑——那要找插件作者。

---

更多文档：

- **[CONTRIBUTING.md](CONTRIBUTING.md)** —— 补丁机制原理、doctor 判据、兼容性 tab、环境变量开关、仓库结构、参与开发
- [docs/compat.md](docs/compat.md) —— 各环境兼容性覆盖矩阵（已验证 / 未验证 / 不支持）
- [docs/spike-loader-isolation.md](docs/spike-loader-isolation.md) —— 加载器机制勘察报告

## AI 辅助声明

本仓库的代码与文档在 AI 辅助下编写，经人工审阅与测试。

## License

MIT，见 `LICENSE`。上游与第三方归属见 `NOTICE`。
