# Hermes Proactive Companion

[Releases](https://github.com/Jane84894/hermes-proactive-companion/releases) · [GitHub Actions](https://github.com/Jane84894/hermes-proactive-companion/actions)

GitHub Actions runs the test suite on Python 3.11 and builds a wheel and source distribution. To install a release, download the wheel and run `python -m pip install /path/to/hermes_proactive_companion-VERSION-py3-none-any.whl`. A pushed `v*` tag publishes the packages with SHA-256 checksums.

A self-hosted companion service that adds context-aware proactive conversation to an existing [Hermes Agent](https://github.com/NousResearch/hermes-agent) installation. Hermes remains responsible for model access and messaging transport; this project adds structured memory, follow-up candidates, social timing rules, and auditable delivery controls.

## Features

- Read-only ingestion from the configured Hermes SessionDB and allowlisted messaging account.
- Private SQLite storage for extracted memories, topics, follow-up events, preferences, and action state.
- MiMo-compatible structured extraction and short, grounded draft generation.
- Social gates for quiet hours, daily caps, cooldowns, busy/pause controls, and ignored messages.
- Shadow mode for reviewing drafts before sending, with optional live delivery through an allowlisted Hermes CLI target.
- Idempotent ingestion and dispatch records, terminal handling for ambiguous delivery, and private database backups.
- Optional GitHub and HTTPS RSS discovery for configured interests.

## Safety defaults

The example configuration uses `mode = "shadow"` and `outbound_delivery_enabled = false`. Keep these defaults while checking the imported data and generated drafts. Live delivery requires both `mode = "live"` and `outbound_delivery_enabled = true`; it sends only to the account allowlisted by the Hermes environment. Configure real credentials outside this repository. Never commit `.env`, `config.toml`, `persona.toml`, or SQLite data files.

## Quick start

1. Install and configure Hermes Agent, including its messaging transport and allowlisted target.
2. Install this package in the Python environment used by Hermes:

   ```sh
   python3 -m pip install -e .
   ```

3. Create private runtime configuration files:

   ```sh
   mkdir -p ~/.hermes/companion/data
   cp config.example.toml ~/.hermes/companion/config.toml
   cp persona.example.toml ~/.hermes/companion/persona.toml
   chmod 700 ~/.hermes/companion ~/.hermes/companion/data
   chmod 600 ~/.hermes/companion/config.toml ~/.hermes/companion/persona.toml
   ```

4. Review the paths in `~/.hermes/companion/config.toml`. By default, the service reads `~/.hermes/state.db`, `~/.hermes/.env`, and Hermes' installed CLI. The `.env` file must contain the model provider credentials expected by your Hermes setup.
   For a long companion style prompt, set `[persona].instructions` in `persona.toml` to a TOML multiline string (up to 20,000 characters). It is injected as trusted local style guidance while the companion's truthfulness and grounding rules remain in force.
5. Check the configuration and database, then run the test suite:

   ```sh
   hermes-companion --config ~/.hermes/companion/config.toml doctor
   PYTHONPATH=src python3 -m unittest discover -s tests -v
   ```

6. Start with shadow mode and review generated drafts with `hermes-companion ... reviews`. Use the systemd units in `deploy/` if you want a persistent service and scheduled backups.

## Proactive frequency

The example policy allows up to eight messages per day, requires at least 45 minutes between proactive messages, applies a 30-minute cooldown after user activity, and allows a light-chat fallback after six hours without user activity when no open event or topic candidate exists. Quiet hours default to 23:30–08:30 in `Asia/Shanghai`. These are limits and eligibility rules, not a fixed sending schedule; candidate quality, user controls, and delivery checks still apply.

The companion also accepts user controls through the configured chat: `少找我聊天`, `先别主动联系我`, `恢复主动联系`, and `我最近很忙`. See the source and operations guide for details.

## Operations

```sh
systemctl --user status hermes-companion
hermes-companion --config ~/.hermes/companion/config.toml status
hermes-companion --config ~/.hermes/companion/config.toml pause
hermes-companion --config ~/.hermes/companion/config.toml resume
```

Use `memories`, `search`, `related`, `correct`, `forget`, and `export` to manage structured memory. Use `thoughts list`, `thoughts search`, `thoughts delay`, `thoughts complete`, and `thoughts cancel` to manage follow-up intentions. `export` excludes raw inbox/outbox payloads and credentials. Operational diagnosis and database recovery steps are in [`docs/troubleshooting.md`](docs/troubleshooting.md).

## Development

The storage layer and tests use the Python standard library. Model calls use the OpenAI-compatible SDK (`openai>=2.24,<3`).

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

The synthetic quality cases in `eval/companion-quality-v1.json` exercise deterministic candidate selection and suppression. Passing those fixtures does not establish natural-language draft quality; use human review before enabling live delivery.

## 中文版

[发行版本](https://github.com/Jane84894/hermes-proactive-companion/releases) · [GitHub Actions](https://github.com/Jane84894/hermes-proactive-companion/actions)

GitHub Actions 会在 Python 3.11 上运行测试套件，并构建 wheel 和源代码分发包。安装某个发行版时，请下载 wheel 并运行 `python -m pip install /path/to/hermes_proactive_companion-VERSION-py3-none-any.whl`。推送 `v*` 标签后会发布软件包及其 SHA-256 校验和。

这是一个自托管的陪伴服务，可为现有的 [Hermes Agent](https://github.com/NousResearch/hermes-agent) 安装添加结合上下文的主动对话能力。模型访问和消息传输仍由 Hermes 负责；本项目提供结构化记忆、跟进候选事项、社交时机规则，以及可审计的发送控制。

### 功能

- 从已配置的 Hermes SessionDB 和允许列表中的消息账号只读导入数据。
- 使用私有 SQLite 数据库存储提取出的记忆、话题、跟进事件、偏好和操作状态。
- 兼容 MiMo 的结构化信息提取，以及简短、有依据的草稿生成。
- 提供社交规则控制，包括安静时段、每日上限、冷却时间、忙碌/暂停控制，以及忽略消息。
- 提供影子模式，可在发送前审核草稿；也可选择通过允许列表中的 Hermes CLI 目标进行实时发送。
- 导入和发送记录具备幂等性；对结果不明确的发送作终态处理，并提供私有数据库备份。
- 可选地通过 GitHub 和 HTTPS RSS 搜索已配置兴趣相关的内容。

### 安全默认值

示例配置使用 `mode = "shadow"` 和 `outbound_delivery_enabled = false`。检查导入的数据和生成的草稿时，请保持这些默认值。实时发送必须同时设置 `mode = "live"` 和 `outbound_delivery_enabled = true`；消息只会发送到 Hermes 环境允许列表中的账号。请在本仓库之外配置真实凭据。切勿提交 `.env`、`config.toml`、`persona.toml` 或 SQLite 数据文件。

### 快速开始

1. 安装并配置 Hermes Agent，包括其消息传输方式和允许列表中的目标账号。
2. 在 Hermes 使用的 Python 环境中安装本软件包：

   ```sh
   python3 -m pip install -e .
   ```

3. 创建权限受限的运行时配置文件：

   ```sh
   mkdir -p ~/.hermes/companion/data
   cp config.example.toml ~/.hermes/companion/config.toml
   cp persona.example.toml ~/.hermes/companion/persona.toml
   chmod 700 ~/.hermes/companion ~/.hermes/companion/data
   chmod 600 ~/.hermes/companion/config.toml ~/.hermes/companion/persona.toml
   ```

4. 检查 `~/.hermes/companion/config.toml` 中的路径。默认情况下，服务会读取 `~/.hermes/state.db`、`~/.hermes/.env` 以及已安装的 Hermes CLI。`.env` 文件必须包含 Hermes 配置所需的模型提供商凭据。
   如果需要较长的陪伴风格提示词，可在 `persona.toml` 中将 `[persona].instructions` 设置为 TOML 多行字符串（最多 20,000 个字符）。该内容会作为可信的本地风格指导注入，同时陪伴服务仍会遵守真实性和依据充分的规则。
5. 检查配置和数据库，然后运行测试套件：

   ```sh
   hermes-companion --config ~/.hermes/companion/config.toml doctor
   PYTHONPATH=src python3 -m unittest discover -s tests -v
   ```

6. 从影子模式开始，并使用 `hermes-companion ... reviews` 审核生成的草稿。如需运行持久服务并定期备份，可使用 `deploy/` 中的 systemd unit 文件。

### 主动联系频率

示例策略每天最多允许发送八条消息；两次主动消息之间至少间隔 45 分钟；用户活动后会进入 30 分钟冷却期；若用户连续六小时没有活动，且不存在未完成事件或话题候选事项，则允许使用轻量闲聊作为后备。安静时段默认为 `Asia/Shanghai` 时区的 23:30–08:30。这些是限制和发送资格规则，并非固定发送日程；候选内容质量、用户控制和发送检查仍然有效。

陪伴服务也支持用户在已配置的聊天中发送以下控制指令：`少找我聊天`、`先别主动联系我`、`恢复主动联系` 和 `我最近很忙`。详情请参阅源码和运维指南。

### 运维

```sh
systemctl --user status hermes-companion
hermes-companion --config ~/.hermes/companion/config.toml status
hermes-companion --config ~/.hermes/companion/config.toml pause
hermes-companion --config ~/.hermes/companion/config.toml resume
```

使用 `memories`、`search`、`related`、`correct`、`forget` 和 `export` 管理结构化记忆。使用 `thoughts list`、`thoughts search`、`thoughts delay`、`thoughts complete` 和 `thoughts cancel` 管理跟进意图。`export` 不包含原始收件箱/发件箱负载和凭据。运维诊断和数据库恢复步骤请参阅 [`docs/troubleshooting.md`](docs/troubleshooting.md)。

### 开发

存储层和测试使用 Python 标准库。模型调用使用兼容 OpenAI 的 SDK（`openai>=2.24,<3`）。

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

`eval/companion-quality-v1.json` 中的合成质量用例用于测试确定性的候选事项选择和抑制逻辑。通过这些测试样例并不代表自然语言草稿质量已得到保证；启用实时发送前，请先进行人工审核。
