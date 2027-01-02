# opendesign 安装指导（写给 agent 执行）

> 你是执行安装的 agent：按 §2 → §3 → §5 顺序执行；§5 每条都要真跑并贴出真实输出。卡住就问用户，不要猜、不要绕过。
> 下文 `$HH` = Hermes 主目录（`HH="$(dirname "$(hermes config path)")"`）；`$VENV` = `$HH/hermes-agent/venv/Scripts/python.exe`（Windows）或 `$HH/hermes-agent/venv/bin/python`（macOS/Linux）。

| 项 | 值 |
|---|---|
| 包版本 | `0.4.0`（sha256 见附录 A） |
| 安装目标 | `<HERMES_HOME>/plugins/opendesign/`（旧布局 `plugins/model-providers/opendesign/` 必须清掉，只能留一份） |
| 插件身份 | `kind: model-provider`，`requires_hermes: ">=1.1.0"`，注册 provider `opendesign` |
| 需要人做的事 | 把 key 填进 `$HH/.env`（或 `hermes auth add opendesign`）；重启承载进程 |
| 数据 | 无状态文件、不写插件目录（模型目录只在内存缓存） |

## 1. 概述

OpenDesign Cloud 的**文本模型 provider**（base `https://amr-link.open-design.ai/v1`，只接 chat completions）。模型列表、上下文窗口与输出上限取自账户套餐的 `/v1/models`；离线时用内置 16 条快照兜底。支持流式、`reasoning_effort` 思考强度与图片输入（eco 族模型按实测校正支持识图）。

边界：不改 Hermes 源码 / `config.yaml` / `auth.json`；不建库、不写状态、不发遥测；不接 `/responses` 与 `/messages`；不发 `max_tokens`（输出上限交服务端）。**账号测试约定**：验收只对 `deepseek-v4.1-flash` / `deepseek-v4.1-flash-eco` 发真实推理请求，其他模型只读目录、不发请求。

## 2. 前置条件

- Hermes `>=1.1.0`（SDK；`hermes --version`）。
- `git` 可用（可手工复制）。
- API key：在 <https://open-design.ai/cloud/api-keys> 申请，以 `sk-amr-` 开头（运行时 key，**不是**控制台 cookie / controlKey）；让用户自己写进 `$HH/.env` 的 `OPENDESIGN_API_KEY`，或自己执行 `hermes auth add opendesign`。
- 确认没有旧布局重复安装：`ls -d "$HH/plugins/opendesign" "$HH/plugins/model-providers/opendesign" 2>/dev/null` 只应命中 `plugins/opendesign`。

## 3. 安装

```bash
hermes plugins install linkaixiang4883/opendesign --enable
```

- 本地源码（仓库根）：`hermes plugins install "file://$PWD" --enable`（Windows 用 `file://<盘符>:/<路径>`（`file://` 后保留两斜杠））。
- 离线：复制本目录到 `$HH/plugins/opendesign/`（排除 `.git` / `data` / `__pycache__`）。
- 请用户重启承载进程（桌面 App 整进程重开；或 gateway / dashboard）；agent 不要替用户杀进程或重启。`.env` 的 key 也在重启后生效。

## 4. 使用

- `hermes model` → 选 `OpenDesign Cloud` → 按套餐选模型；
- 直接跑：`hermes -z "只回复：连接成功" --provider opendesign -m deepseek-v4.1-flash`；
- `config.yaml`：`model.provider: opendesign` 且 `model.default: <模型 id>`。

## 5. 验收

### 5.1 门禁与选择器

```bash
hermes plugins validate "$HH/plugins/opendesign" --require-sdk   # 期望 Validation passed.；不应有 private core imports 警告
hermes plugins doctor opendesign                   # 期望 provider(s): opendesign
hermes model                                       # 出现 OpenDesign Cloud 这一行
```

### 5.2 离线单测与实时探测

```bash
PYTHONPATH= "$VENV" "$HH/plugins/opendesign/tests/test_profile.py"   # OK: 17 cases, FAILED: none
PYTHONPATH= "$VENV" "$HH/plugins/opendesign/tests/test_metadata.py"  # OK: 7 cases, FAILED: none
"$VENV" "$HH/plugins/opendesign/tests/probe_live.py" --case models   # status=200；count 以实时目录为准
```

无 key 时 probe 会打印 `key present: no` + `SKIP(no key)` 并退出 0 —— 这**不算通过**，报告里要写 `SKIP(no key)`。可选 `--case tool_image` 验证带图 tool 消息。

### 5.3 真请求

```bash
hermes -z "只回复：连接成功" --provider opendesign -m deepseek-v4.1-flash
# 期望输出「连接成功」，无 401
```

## 6. 故障对照

| 症状 | 处理 |
|---|---|
| `401 missing_api_key` | 核对当前 `$HH/.env` 的 `OPENDESIGN_API_KEY`、`hermes auth list`、改完是否重启 |
| `402` / 额度耗尽 | 看控制台额度；不要反复重试 |
| `404` 模型不存在 | 以 `hermes model` 实际列表为准；URL 不要重复写 `/v1` |
| `429` | 限流，稍后再试 |
| 回复为空 / 只有思考 | 调小思考档或换模型；`minimax-m3.1-flash` 没有 `none` |
| 发图报错 | `deepseek-v4-pro` / `hy4-preview` 不收图；单请求体 > 50 MiB 会被拒 |
| `doctor` 找不到插件 | 检查是否装在旧布局或没装成；只保留 `plugins/opendesign/` |

## 7. 更新 / 卸载

```bash
hermes plugins update opendesign
```

停用：把 `model.provider` 切回别的 provider；卸载：删 `$HH/plugins/opendesign/`（并清旧布局残留）、`hermes auth remove opendesign`、删 `.env` 里的 `OPENDESIGN_API_KEY` 行。本插件不建数据目录。

## 8. 红线

1. 不索取 key、不代填明文、不回显。
2. 不改 Hermes 源码 / `config.yaml` / `auth.json`；不改插件源码（哈希对不上）。
3. 不替用户重启桌面 App / gateway / dashboard。
4. 不装两份（扁平与旧布局只能留一个）。
5. 没 key 写 `SKIP(no key)`；不伪造输出。

---

## 附录 A：文件清单与校验和

安装完在插件目录下应恰好是这 11 个文件（含仓库根 `README.md` / `LICENSE` / `.gitignore` / `.gitattributes`） + 两份文档 `AGENT-INSTALL.md`、`CHANGELOG.md`（文档不参与校验；`__pycache__/` 是运行期产物）：

| 文件 | 字节 | sha256 |
|---|---|---|
| `__init__.py` | 23156 | `a6c4b09699c26f502da86548dfbf88463e200fa77a07f1975f7e1f9d69aedda5` |
| `plugin.yaml` | 719 | `57e798c1175807e95178b1fa514661277f89791fae15e9e2773a25b5d70fe317` |
| `tests/test_profile.py` | 17900 | `f782ce17831042c737e90b2f564551865348b418365178ebe1434b044d79c862` |
| `tests/test_metadata.py` | 5323 | `4c5f579c47580b66e13a75a52bf8e2aff47e45b9138b16e8a5761cd432fb611e` |
| `tests/probe_live.py` | 10233 | `56192bc96df757f6c9992c01d2cb82a323902a57da4addf54f171a3cb3c45cd9` |
| `tests/fixtures/models.json` | 7542 | `8b98d7dea7efc36c02a52f446b9bd6dac2425b6f5e4b942fa9cc795fc962f2de` |
| `README.md` | 1580 | `81d29d10c7ec3190ffe9b254322e9ea6198ee7f62f94a1b9ce042e0d97fcf832` |
| `LICENSE` | 1072 | `fabba658a257662ac24e4dcd12ef5aa7fe947b81595098efd6f88242dc730de9` |
| `.gitignore` | 73 | `e1c067a59d37b185cca7a72105cee017f7c201052f07a0b38737eb3892d8b412` |
| `.gitattributes` | 125 | `61aad4d332ad86cf49f25e2bcc9b5b9cac06b5e60115b3b15530a672a68248cd` |
| `AGENTS.md` | 4032 | `e55c883067aed84ca260089bce4fc4fbc47cdb876147dc20d0af3cf0e662265e` |

自查（LF 口径；Windows 上用 git-bash）：

```bash
cd "<插件目录>" && find . -type f -not -name 'AGENT-INSTALL.md' -not -name 'CHANGELOG.md' -not -path '*__pycache__*' -print0 | xargs -0 sha256sum | sort
```

> `tests/fixtures/models.json` 是 2026-11-15 真 key 抓取、2026-12-30 增补 `-1214` 两条的 16 模型快照，已随插件分发（离线兜底用）。

---
