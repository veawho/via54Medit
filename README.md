<!-- via54Lab-brand-header:start -->
<div align="center">
  <img src="./assets/via54-icon-128.png?v=70" alt="via54Medit" width="64" height="64" />
  <br/>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/via54lab-mark-dark.svg?v=71" />
    <img src="./assets/via54lab-mark.svg?v=71" alt="54" height="36" />
  </picture>
  <p><strong>via54Medit</strong></p>
</div>
<!-- via54Lab-brand-header:end -->

<!-- via54Lab-growth-cta:start -->
<p align="center">
  <a href="https://via54.net/index/project-via54medit.html"><strong>🚀 项目详情页</strong></a> · 
  <a href="https://via54.net/index/blog/sciforge-vs-elicit-consensus-ai-scientist.html"><strong>📖 双源审计横评</strong></a> · 
  <a href="https://via54.net/mcp"><strong>🔌 MCP Index</strong></a> · 
  <a href="https://via54.net/index/services.html?utm_source=github&utm_medium=readme&utm_campaign=via54Medit"><strong>🛠️ 私有化部署 / 定制开发评估（30秒测算）</strong></a>
</p>
<p align="center"><sub>Want this running behind your firewall in 2–4 weeks? — <a href="https://via54.net/index/services.html?utm_source=github&utm_medium=readme&utm_campaign=via54Medit">get a 30s estimate &amp; full source code delivery on via54.net</a>.</sub></p>
<!-- via54Lab-growth-cta:end -->

<!-- via54Lab-tagline:start -->
> **用大白话搜三大医学库，自动去重、评级、出稿，一步到位。**
>
> *Search three medical databases in plain words. Graded, deduped, ready to cite.*
<!-- via54Lab-tagline:end -->

<div align="center">

# via54Medit

> **🌐 语言 / Language**: 本文为双语版本 (This file is bilingual) · [🇨🇳 中文版](./README.zh-CN.md) · [🇺🇸 English](./README_EN.md)

[![CI](https://github.com/veawho/via54Medit/actions/workflows/ci.yml/badge.svg)](https://github.com/veawho/via54Medit/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/veawho/via54Medit?include_prereleases&color=blue)](https://github.com/veawho/via54Medit/releases)
[![License: MIT OR SAL](https://img.shields.io/badge/license-MIT%20OR%20SAL-blue.svg)](LICENSING.md)
[![via54Lab SAL optional](https://img.shields.io/badge/SAL-Anti--Claude--Code-crimson.svg)](LICENSE-SAL)

**面向循证医学 (EBM) 的多源文献检索、PICO 抽取、GRADE 评级与证据融合引擎**
**Multi-source medical literature retrieval, PICO extraction, GRADE grading & evidence fusion engine for Evidence-Based Medicine (EBM)**

</div>

---

## 📌 定位与核心价值 / Positioning & Core Value

`via54Medit` 是面向临床循证、系统综述与医药决策的多源学术文献检索与融合系统：

- **自然语言提问**：输入临床问题，自动分发调度 **3 个文献源（PubMed + OpenAlex + Semantic Scholar）**（蚂蚁阿福 antfu 已剥离，无需 Chrome CDP）；
- **去重与语义融合**：SimHash 汉明距离去重，结合被引量、时效性、FWCI 与多源重合度加权排序；
- **智能抽取与评级**：**DeepSeek 默认驱动**（`--llm deepseek`，deepseek-flash）的 PICO 要素抽取与 GRADE 证据质量评级；
- **引用与版式**：L0-L6 证据推理架构，引文真伪校验（cite/citation/anno2ppt），Office 版式渲染与 PPT 引用卡片导出；
- **团队协同与人效度量**：解耦 `telemetry` 模块，Token 账单对齐 + 实时用量采集（medit / DeepSeek-cli / mmx-cli 全通道）→ 飞书多维表格自动同步与周一校验。

`via54Medit` is a multi-source academic retrieval & fusion system for clinical evidence, systematic reviews, and pharma decisions:

- **Natural-language queries** dispatch to **3 sources (PubMed + OpenAlex + Semantic Scholar)** — the Antfu RAG source has been **removed** (no Chrome CDP required);
- **Deduplication & semantic fusion**: SimHash Hamming-distance dedup with weighted ranking (citations / recency / FWCI / multi-source overlap);
- **LLM-driven extraction & grading** default to **DeepSeek** (`--llm deepseek`, model `deepseek-flash`) for PICO extraction and GRADE rating;
- **Citation & layout pipeline**: L0–L6 evidence reasoning, citation authenticity checks (cite / citation / anno2ppt), Office-fidelity rendering and PPT citation cards;
- **Team collaboration & productivity telemetry**: a decoupled `telemetry` module with token billing alignment and real-time usage collection (medit / DeepSeek-cli / mmx-cli) synced to Feishu Bitable with Monday finalization.

> ℹ️ **2026-10 架构变更 / Architecture changes (2026-10)**:
> - 默认 LLM → **DeepSeek**（`--llm deepseek`，模型 deepseek-flash；PPT/文献/highlight/视觉统一走 DeepSeek）—— Default LLM is now **DeepSeek**.
> - **hermes 已剥离**：`--llm hermes` 不再可用，config 无 hermes 段 —— **hermes removed** (`--llm hermes` unavailable).
> - **antfu（蚂蚁阿福）已剥离**：源路由 4→3，`medit antfu` 命令注销 —— **antfu removed** (4→3 sources).
> - 新增 **飞书/豆包工作伙伴**（workmate）一步部署 + 跨平台（Windows / macOS / Linux）—— New **Doubao Work workmate** package: one-step deploy, cross-platform.

---

## 🚀 跨平台安装与部署 / Cross-platform Installation

支持 **Windows (amd64/arm64)**、**macOS (Apple Silicon / Intel)**、**Linux (amd64/arm64)**，纯 Go 静态编译（`CGO_ENABLED=0`），零系统动态库依赖。
Supports Windows, macOS (Apple Silicon / Intel), Linux — pure-Go static binaries (`CGO_ENABLED=0`), no system dynamic-library dependencies.

### 方式 A: 包管理器 / Package managers

```powershell
# Windows (Scoop)
scoop bucket add veawho https://github.com/veawho/scoop-bucket
scoop install medit
```

```bash
# macOS / Linux (Homebrew)
brew install veawho/tap/medit
```

### 方式 B: 预编译包 / Prebuilt binaries

前往 [GitHub Releases](https://github.com/veawho/via54Medit/releases) 下载对应平台二进制（`.zip` / `.tar.gz`），解压后加入 `PATH`。
Download platform binaries from GitHub Releases, extract and add to `PATH`.

### 方式 C: 源码编译 / Build from source

```bash
git clone https://github.com/veawho/via54Medit.git
cd via54Medit
make build        # 输出至 bin/medit 与 bin/medit-mcp
```

---

## 🤖 飞书/豆包工作伙伴（Workmate）— 一步部署 · 跨平台

via54Medit 的全部能力已封装为 **豆包工作伙伴「循证医学助手 Medit」**（个人自定义伙伴）：

- **一步完成**：豆包/飞书工作 →「插件·技能·伙伴 → 工作伙伴 → 从本地导入」安装包 → 召唤伙伴，在对话中回复 **DeepSeek API Key** 即完成全部部署；
- **跨平台**：`deploy_medit.py` / `deepseek.py` / `usage_collector.py` / `monday_finalize.py` / `create_sched.py` 均为 Python 跨平台；medit 引擎按平台分发（Windows `medit.exe` / macOS `medit-arm64`·`medit-amd64`）；定时任务 Windows schtasks / macOS·Linux crontab；
- **自动部署**：依赖（Python/FFmpeg/PaddleOCR/配置）、DeepSeek CLI、lark-cli 飞书账号绑定、多维表格绑定、实时用量采集（5 分钟）+ 周一校验（10:30）全部自动。

The full capability set is packaged as the Doubao Work **workmate "循证医学助手 Medit"**:

- **One step**: Doubao/Feishu Work →「Plugins·Skills·Workmates → Workmates → Import from local」→ summon the workmate and reply with your **DeepSeek API Key** in the chat — deployment finishes automatically;
- **Cross-platform**: all engine scripts are Python (Windows / macOS / Linux); the Go engine ships per-platform (Windows `medit.exe`, macOS `medit-arm64`/`medit-amd64`); schedulers use schtasks on Windows and crontab on macOS/Linux;
- **Auto-deploy**: dependencies, DeepSeek CLI, lark-cli account binding, Bitable binding, 5-min usage collection and Monday 10:30 finalization are all set up automatically.

详情见 [`workmate/README-workmate.md`](./workmate/README-workmate.md)，安装包见 **Release v5.4.51**（`via54medit-workmate-installer-v5.4.51.zip` + `via54medit-skill-v5.4.51.zip`）。
See [`workmate/README-workmate.md`](./workmate/README-workmate.md); installers live in **Release v5.4.51**.

---

## 🛠️ 新设备一键就绪与自愈 / Bootstrap & Doctor

```bash
# 1. 深度扫描 + 按平台自动补齐缺口 + 渲染自检 + 全量测试
python3 scripts/bootstrap_device.py

# 2. 仅深度扫描（只报不改）
python3 scripts/deploy_scan.py --check

# 3. 预演安装命令（不落地修改）
python3 scripts/bootstrap_device.py --dry-run

# 4. Go 侧部署自检
medit doctor
```

---

## 💻 CLI 常用子命令 / Common CLI Commands

```bash
# 循证检索与分析 / Evidence retrieval & analysis
medit ask "晚期肝细胞癌一线系统治疗进展"              # 3 源并发检索 + DeepSeek 证据摘要
medit pico "阿替利珠单抗联合贝伐珠单抗治疗晚期肝癌"     # PICO 四要素抽取（--llm deepseek）
medit grade evidence_package.json                    # GRADE 证据质量评级
medit systematic "你的临床问题/干预对比"              # PICO→检索→去重→归纳→GRADE→存档

# 直查文献源 / Direct source queries
medit pubmed search "Nivolumab HCC"
medit openalex search "Immunotherapy Hepatocellular"
medit s2 search "Atezolizumab Bevacizumab"

# DeepSeek CLI（跨平台）/ DeepSeek CLI (cross-platform)
python bin/deepseek.py chat "问题"                   # chat
python bin/deepseek.py vision 图片.png "描述图片"      # vision（图像理解）
python bin/deepseek.py models / balance

# 医学策略策划与合规 / Medical strategy & compliance
medit medplan run --instruction "上市医学策略" --name DrugX --indication "HCC"

# 系统自检与版本 / Health & version
medit doctor
medit version
```

> LLM provider：`--llm deepseek`（默认，推荐）| `openai` | `glm`（hermes 已剥离）。

---

## 🤖 AI Agent 与 MCP 接入 / MCP Integration

内置标准 Stdio MCP 服务器（`bin/medit-mcp`，运行 `make build` 生成），共 8 个 Tool：4 个核心医学检索与评级 Tool（3 源）+ 4 个 HLO 工具：
Built-in Stdio MCP server (`bin/medit-mcp`, built via `make build`) exposing 8 tools: 4 core medical retrieval & grading tools (3 sources) plus 4 HLO tools:

* 核心检索与评级：`medit_ask` / `medit_pico` / `medit_grade` / `medit_anno2ppt`
* HLO 工具：`medit_hlo_ask`（一句话自然语言入口，14 意图路由）/ `medit_hlo_truth`（HLO 字段真值表查询，160 Row DOI + Author ground truth）/ `medit_hlo_audit`（32 Producer 白名单 PDF 真伪审计，179 PDF 分类）/ `medit_hlo_corr`（自然语言修正入库，写 SQLite 并更新 MEMORY.md）

> [!IMPORTANT]
> **HLO 的 4 个工具依赖仓库外资源，克隆后必须先配置，否则调用即失败**：需外部 Python 脚本 `hlo_nlu_v2.py`（查找顺序 `$HLO_DIR/hlo_nlu_v2.py` → `$HOME/HLO_design/hlo_nlu_v2.py` → `./hlo_nlu_v2.py`；解释器优先 `$HLO_PYTHON`，否则回落系统 `python3.11`），以及由该脚本自管的 SQLite 库与真值表 `$VIA54_LIT_TRUTH_PATH`（默认 `~/.via54medit/cache/lit_truth.json`）。注意 `~/.via54medit/` 属 HLO 侧，与 medit 自身的 `~/.medit/` 相互独立。

```json
{
  "mcpServers": {
    "medit": { "command": "medit-mcp", "args": [] }
  }
}
```

---

## 📊 监控度量与飞书同步 / Telemetry & Feishu Sync (`medit-telemetry`)

解耦的效能收益与大模型 Token 账单追踪模块，支持守护进程、定时巡检与飞书多维表格直推：

- **跨平台 Python 一键部署**：`python telemetry/deploy.py --silent`
- **实时多源用量采集（v2.3）**：`usage_collector.py` 每 5 分钟增量采集 medit 引擎 + DeepSeek-cli + mmx-cli 的 token/耗时 → 飞书「实时使用明细」；周一 10:30 `monday_finalize` 校验并标记「最终修订 / 已校验-最终」
- 人效收益核算（检索/下载/高亮工时折算）、Token 账单对齐、告警（Alert）通道

A decoupled productivity & token-billing module with daemon, scheduled checks, and Feishu Bitable push:

- **Cross-platform one-step**: `python telemetry/deploy.py --silent`
- **Real-time multi-source usage collection (v2.3)**: `usage_collector.py` incrementally collects tokens/elapsed time from the medit engine + DeepSeek-cli + mmx-cli every 5 min into Feishu "实时使用明细"; Mondays 10:30 `monday_finalize` validates and marks "最终修订 / 已校验-最终"
- Productivity-hour accounting, token-billing alignment, and Feishu alert channel

完整指南详见 / Full guide: [docs/TELEMETRY_DEPLOY.md](docs/TELEMETRY_DEPLOY.md)。

---

## 🧪 自动化测试 / Automated Tests

```bash
make test        # Go 竞态测试 (go test -race)
make test-py     # Python 测试（遥测、仓库卫生、LLM 记账、部署扫描器）
```

---

## 🧹 完全卸载与环境清理 / Uninstallation & System Cleanup (v5.4.52)

若需要从当前系统中完全卸载已部署的 `via54Medit`（含终止常驻后台、注销计划任务、删除自启动、清理 `~/.via54medit` 与 `~/.medit` 数据、清理工作伙伴及本地仓库），可直接运行内置的一键卸载脚本。
详见 [README-uninstall.md](./README-uninstall.md)。

To completely uninstall deployed `via54Medit` components from your system (including daemons, scheduled tasks, autostart scripts, `~/.via54medit`, `~/.medit`, partner workspaces, and local repository), run the uninstaller directly. See [README-uninstall.md](./README-uninstall.md).

```powershell
# Windows PowerShell (全量卸载 + 清理本地仓库)
powershell -ExecutionPolicy Bypass -File uninstall.ps1 -CleanRepo
```

```bash
# 跨平台 Python 3 / Cross-platform Python 3
python uninstall.py --clean-repo
```

```bash
# macOS / Linux Shell
chmod +x uninstall.sh && ./uninstall.sh --clean-repo
```

---

## 📄 开源许可与规范 / License & Conduct

- **双授权 / Dual license**：默认 [MIT](LICENSE)（全仓库）；亦可选择 [via54Lab SAL v1.0（Anti-Claude-Code）](LICENSE-SAL)。选择规则见 [LICENSING.md](LICENSING.md)
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) · [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [CITATION.cff](CITATION.cff)

<!-- via54Lab-brand-footer:start -->
<br/>
---
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/via54lab-lockup-horizontal-dark.svg?v=71" />
    <img src="./assets/via54lab-lockup-horizontal.svg?v=71" alt="via54Lab · Scalable Automation Lab" height="30" />
  </picture>
  <p><sub><a href="https://via54.net/index/">via54Lab · Scalable Automation Lab</a> · Brand Protocol v7.1 (D4)</sub></p>
</div>
<!-- via54Lab-brand-footer:end -->

<!-- via54-license-policy -->
## License / 许可协议

本项目采用 **双授权（dual licensing）**，可任选其一：

- **MIT License（默认）**：OSI 认可许可证，全文见 [LICENSE](./LICENSE)。允许商业使用、修改、分发、再许可，仅需保留版权与许可声明；选择本协议不受下方排除条款约束。
- **via54Lab Source-Available Copyleft License v1.0（Anti-Claude-Code Edition）**：`LicenseRef-via54Lab-SAL-Copyleft-NoClaudeCode-1.0`，全文见 [LICENSE-SAL](./LICENSE-SAL) 与 [NOTICE](./NOTICE)。明文禁止 **Anthropic, PBC**、**Claude Code**（CLI / IDE / Cloud / SDK）及任何 Anthropic 爬虫/模型（`ClaudeBot` / `Claude-SearchBot` / `Claude-Web` / `Claude-User` / `anthropic-ai`）读取、索引、修改、提交或用于训练；违者授权立即自动终止。

除在分发或部署时明确声明采用 SAL 外，默认按 MIT 协议使用。详见 [LICENSING.md](./LICENSING.md)。