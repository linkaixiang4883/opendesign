# opendesign

Hermes Agent 插件。**本目录就是插件根**（仓库根 = 插件根）。

## Layout

`__init__.py`：单 provider；静态模型表 + `/v1/models` 元数据兜底；`tests/`。

## Commands

```bash
VENV="${HERMES_HOME}/hermes-agent/venv/Scripts/python.exe"
PYTHONPATH= "$VENV" tests/test_profile.py
PYTHONPATH= "$VENV" tests/test_metadata.py
hermes plugins validate . --require-sdk
```

## 实现要点

- 只接 chat completions；不发 `max_tokens`；上下文走 `get_model_context_length()`（step 0d）。
- 未登记模型不发 `reasoning_effort`；429/额度交回 Hermes 内置分类。
- 零私有 core import；`tests/fixtures/models.json` 是 `/models` 快照，静态表必须与它逐项一致（**例外**：eco 族的 `supports_vision` 是人工校准 —— 目录标 `["text"]` 但实测能识图，`VISION_TRUE_PREFIXES` 强制 True；`deepseek-v4.1-flash-1214` / `deepseek-v4.1-flash-eco-1214` 已入静态表）。
- 视觉能力：`_vision_supported()` 是唯一口径 —— 匹配 `VISION_TRUE_PREFIXES`（`deepseek-v4.1-flash-eco*`）→ True，其余按目录 `input_modalities`；`deepseek-v4.1-flash-eco` / `-eco-1214` / `-flash-1214` 都是 True（2026-12-30 实测）。

## 文档与技能

- 文档地图：`README.md`（一句话说明 + 安装）· `AGENT-INSTALL.md`（前置核对 → 安装 → 验收 → 故障对照；附录 A 哈希以它为准）· `CHANGELOG.md`（版本变更；dev 期间只写 `## [Unreleased]`）。
- 先加载技能：`opendesign`（端点矩阵 / 模型表 / 预算规则）；改 `ProviderProfile` 时另加 `hermes-model-provider-plugin`。

## 架构、接口与排障

- **注册面**：单 provider `opendesign`，只接 chat completions 主路径（SDK `plugin.model_provider()`）；模型目录走 `/v1/models` 元数据，静态模型表只作离线兜底（`tests/fixtures/models.json` 是真 key 快照，`tests/test_metadata.py` 守它与静态表逐项一致）。
- **主动不做的事（有判据，别当缺口报）**：不接 `/responses` 与 `/messages` 两个面；不发 `max_tokens`（输出上限交服务端，目录里的 `output_budget` 只观察、不进请求）；未登记模型不发 `reasoning_effort`。
- **错误分类不覆盖**：`classify_api_error` 已于 0.3.2 撤销（判例见主仓 §6.2），429 与额度语义全部交回 Hermes 内置（重试 → 轮换凭据 → fallback）；上下文走 `get_model_context_length()`（step 0d 纯函数），`hostnames` / `models_url` 已声明。回归守卫：`assert PROFILE.classify_api_error is None`。
- 端点矩阵、模型表、预算规则与思考词表以技能 `opendesign` 为准，本节不抄第二份。

## Rules

通道锁定：所有改动（含有关联 issue 的）一律走本地开发流程（§3），不开 PR、不建 worktree；唯一例外站主当次明说开 PR。

- 不改 Hermes 源码；插件能力只走公开插件面。
- 不读取、不打印、不提交任何密钥；key 由用户写 `$HERMES_HOME/.env`，模型 provider 走框架凭据。
- 无状态文件：模型目录缓存只在进程内存，不落盘；不写本仓库。
- 改代码/文档后跑测试 + `hermes plugins validate . --require-sdk`；改插件文件后重算 `AGENT-INSTALL.md` 附录 A 哈希。
- **Git 流程**：稳定分支 `main`、开发分支 `dev`（**仅本地，永不 push**）；不开 PR、不用 worktree、**不打 tag**、不改名/删分支。日常只提交 `dev`；**发版只认用户原话「走git流程发版」** → `merge --squash dev` 到 `main` 一个 release 提交（版本五处同改 + CHANGELOG 转正 + 哈希重算）→ `git diff dev --stat` 验空 → `dev reset --hard main` → 只推 `origin main` 并 `ls-remote` 对账。完整步骤见主仓 `hermes-plugins` 的 `AGENTS.md` §4.0 / §7.4；技能示例不适用本仓，未授权只改 `dev`。
- `CHANGELOG.md` 只在 `## [Unreleased]` 记改动，版本号发布时统一 bump；全仓 LF；不提交 `__pycache__/`、`data/`、`.venv/`。
