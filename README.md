# opendesign

[![Hermes](https://img.shields.io/badge/Hermes-%E2%89%A5%201.1.0-6e56cf?style=flat-square)](https://github.com/NousResearch/hermes-agent)
![version](https://img.shields.io/badge/version-0.4.0-2f81f7?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-3fb950?style=flat-square)

把 OpenDesign Cloud 的套餐模型网关接进 Hermes（provider id：`opendesign`）。模型列表、上下文窗口与图片模态取自账户套餐的 `/v1/models` 的 metadata（输出预算仅展示，请求不发 `max_tokens`）；支持流式聊天、`reasoning_effort` 思考强度与图片输入（eco 族模型按实测校正支持识图）。

## 安装

```bash
hermes plugins install linkaixiang4883/opendesign --enable
```

需要 Hermes `>=1.1.0`。

## 配置

- API key：`OPENDESIGN_API_KEY`（以 `sk-amr-` 开头的运行时 key，不是控制台 cookie 或 controlKey）；写进 `$HERMES_HOME/.env`，或用 `hermes auth add opendesign`。
- 可选：`OPENDESIGN_BASE_URL` 覆盖默认网关（目录能力补全只对默认 base_url 生效）。
- 选择：安装后重启桌面 App 或 `hermes gateway run`；在 `hermes model` 里选 provider `opendesign`，再按套餐选模型。
- 套餐用量可在安装 [`opencode-go-usage`](https://github.com/linkaixiang4883/opencode-go-usage) 后从桌面状态栏查看。

## 数据

模型目录只缓存在内存里，无插件状态文件；不写插件安装目录。

## 文档

- [AGENT-INSTALL.md](AGENT-INSTALL.md)：安装、依赖与验收
- [CHANGELOG.md](CHANGELOG.md)：版本变更
