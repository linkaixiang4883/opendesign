# Changelog — opendesign

本文件记录该插件的所有重要变更。格式参照 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [SemVer](https://semver.org/lang/zh-CN/)；**版本真源是 `plugin.yaml` 的 `version`**，本文件与它同步。
小节标题保持英文（Added / Changed / Fixed / Removed / Security），条目用中文。

## [0.4.0] - 2027-01-02

### Fixed

- `USER_AGENT` 版本串从 0.3.2 更新为 0.3.7；文档修正 SDK 导入说明、输出预算措辞并补 `OPENDESIGN_BASE_URL`。

### Changed

- 迁移到 Python 插件 SDK（`hermes_sdk.Plugin()` + `plugin.model_provider()`）；`requires_hermes` 抬到 `>=1.1.0`。

## [0.3.7] - 2027-01-02

### Changed

- 文档：README / AGENTS / AGENT-INSTALL 精简为可执行 / 用户视角说明（徽章、脱敏、去重复）。

## [0.3.6] - 2026-12-30

### Changed

- 代码注释修正：`_REFRESHED_IDS` 的「不含静态 14 条」改为 16（与静态表一致；无行为变化）。

## [0.3.5] - 2026-12-30

### Added

- 添加 MIT 许可证：仓库根 `LICENSE`，`plugin.yaml` 增加 `license: MIT`。

### Fixed

- `deepseek-v4.1-flash-eco` / `deepseek-v4.1-flash-eco-1214` / `deepseek-v4.1-flash-1214` 的视觉（看图）支持：网关 `/v1/models` 把 eco 族 `architecture.input_modalities` 错标成 `["text"]`（2026-12-30 实测带图直发 → 200 且答对颜色），插件此前按目录写 `supports_vision=False`（`-1214` 两个 id 在抓目录前连静态表都没有 → lookup 为 None），导致 Hermes 把用户附图降级成文字。现在静态表加入 `deepseek-v4.1-flash-1214` / `deepseek-v4.1-flash-eco-1214` 且三个 id 的 `vision=True`；新增 `VISION_TRUE_PREFIXES=("deepseek-v4.1-flash-eco",)`，`_refresh_capabilities` 对匹配前缀的模型（含未来 eco-* 变体）强制 `supports_vision=True`；目录原始值仍保留（测试锁住“目录错、能力表对”）。`tests/fixtures/models.json` 增补两条 -1214 条目（总 16 条）；单测 16→17 / 6→7 例。

## [0.3.4] - 2026-12-13

### Fixed

- 文档：AGENTS 新增「架构、接口与排障」节收纳本插件语义正文（自主仓文档拆分）。

- 文档：纠正状态落点说明（目录缓存只在内存），AGENTS 补文档地图与技能指针。

## [0.3.3] - 2026-12-09

### Changed
- 说明书：上下文口径的理由按现状改写（`hostnames` 已登记 amr-link，不再走 custom-endpoint 的 256k probe-down）。
- 说明书：`doctor` 验收改为按名；picker 期望值按 `tui_desc[:40]` 原样输出修正；附录 A 的文件数与自查命令纳入 `CHANGELOG.md`。
- 目录扁平化（2026-11-16）：`model-providers/opendesign/` → `opendesign/`（落点仍是 `plugins/opendesign/`）。

### Fixed
- `USER_AGENT` 版本号从 `0.2` 升到 `0.3.2`。
- `live_context_length` / `get_model_context_length` 的 docstring 去掉过期理由。
- `probe_live.py` 读 `metadata.context_limit` / `metadata.output_budget`（原按 0.1 时代的顶层字段），`.env` 兜底按平台区分。

### Added
- 新增本 `CHANGELOG.md`。

## [0.3.2] - 2026-11-15

### Removed
- 撤销 `classify_api_error` 覆盖：429 / 额度类错误全部交回 Hermes 内置分类器（`rate_limit` → 原地重试 → 轮换凭据 → fallback）。

## [0.3.1] - 2026-11-15

### Changed
- `supported_reasoning_efforts()` 落地三态契约：`()` = 完全不发、`None` = 保留默认词表；未登记模型由 `None` 改为 `()`。
- 极小窗兜底：窗口 < 65,536 时按 75% 上报。

### Removed
- 收窄后的 429 匹配面（0.3.2 已整体撤销）。

## [0.3.0] - 2026-11-15

### Added
- `hostnames` / `models_url`：`amr-link.open-design.ai` 可被 host→provider 反查与 doctor 探活识别。
- 目录抓取成功后用 `/v1/models` 补 `model_capabilities` 缺失条目；`_PREFERRED_CATALOG` 成为 step 0d 的唯一读源。

### Changed
- 未登记模型运行时不发 `reasoning_effort`。

## [0.2.3] - 2026-11-15

### Changed
- 上下文改走 provider bound `get_model_context_length()`（step 0d）：不依赖凭据与网络。

## [0.2.2] - 2026-11-15

### Changed
- 不再发送 `max_tokens`：输出上限交给服务端；`/models` 的 `output_budget` 只解析出来观察。

## [0.2.1] - 2026-11-15

### Changed
- `get_max_tokens()` 改用 `/models` 的 `output_budget` 原值，去掉 65,536 统一上限。

## [0.2.0] - 2026-11-15

### Changed
- 上下文、输出预算与图片模态改取 `/v1/models` 的 metadata；手写上下文值删除，静态表降级为离线兜底。

### Added
- 真 key 抓取的 `tests/fixtures/models.json` 与 `tests/test_metadata.py`，断言静态表与目录不漂移。

## [0.1.0] - 2026-11-15

### Added
- 首个版本：OpenDesign Cloud 文本模型 provider（`amr-link.open-design.ai/v1`，`OPENDESIGN_API_KEY`），chat completions 主路径，按账户套餐实时拉取 `/v1/models`。
