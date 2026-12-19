**English** | [中文](#chinese)

<a id="top"></a>

# wb2api

An unofficial local proxy for Tencent CodeBuddy / WorkBuddy. After signing in with your own subscription, wb2api exposes the service through an OpenAI-compatible API so tools such as Claude Code and Codex CLI can use it.

> This project is not affiliated with Tencent. You must use your own lawful subscription, follow Tencent's terms, and use it only for personal study and research. See [Compliance](#compliance).

![wb2api terminal](docs/screenshots/wb2api-terminal.png)

## What is implemented

- OAuth login, token refresh, and multiple-account rotation
- OpenAI-compatible chat completions, streaming included
- A CLIProxyAPI plugin as the main distribution form
- A small standalone HTTP server for development and debugging
- Conversation and trace header injection, which is required for the upstream shared prompt-cache path

The cache behavior is deliberately documented rather than oversold: shared prefixes can hit the upstream cache after the headers are injected, but user-specific conversation content is not cached by the upstream service. Cache entries also have a TTL, so hits are not guaranteed on every request. Details are in `specs/capture-2026-09-02.md`.

## Use as a CLIProxyAPI plugin

Build the plugin. This step requires Go 1.26+ for the CLIProxyAPI SDK, plus gcc/cgo for `-buildmode=c-shared`. The plugin module pins CLIProxyAPI `v7.2.30`; treat that as the tested host version. If you run a newer host, update the pin, rebuild, and test that combination instead of assuming ABI compatibility.

```bash
cd cmd/plugin
go build -buildmode=c-shared -o workbuddy.so .
cp workbuddy.so <CLIProxyAPI-plugin-dir>/linux/amd64/
```

Enable it in the host `config.yaml`:

```yaml
host: 127.0.0.1
plugins:
  enabled: true
  dir: "/abs/path/to/plugins"
  configs:
    workbuddy:
      enabled: true
auth-dir: "~/.cli-proxy-api"
api-keys:
  - "<your-api-key>"
remote-management:
  secret-key: "<your-management-key>"
```

`api-keys` authenticates proxy clients; `remote-management.secret-key` is the separate key for the host management API. Start the WorkBuddy login through that API:

```bash
curl -H "Authorization: Bearer <your-management-key>" \
  http://127.0.0.1:8317/v0/management/workbuddy-auth-url
```

Open the returned `url` in a browser and finish authorization. Then poll the returned `state` until it reports `ok`:

```bash
curl -H "Authorization: Bearer <your-management-key>" \
  "http://127.0.0.1:8317/v0/management/get-auth-status?state=<state>"
```

After a successful login, credentials are written to `auth-dir`.

Then point your client at the host. Claude Code:

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "<your-api-key>",
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:8317"
  },
  "model": "hy3"
}
```

Codex CLI:

```toml
model = "hy3"
model_provider = "workbuddy"

[model_providers.workbuddy]
name = "workbuddy"
base_url = "http://127.0.0.1:8317/v1"
wire_api = "chat"
```

The examples use the loopback address and CLIProxyAPI's default port 8317. The upstream default host is empty, meaning it binds all interfaces; set `host: 127.0.0.1` if you want local-only access. Use upstream model IDs such as `hy3` or `glm-5.3`. Client setup details belong to CLIProxyAPI; see its official documentation if the host configuration changes.

## Standalone development server

The root module needs Go 1.22 or newer:

```bash
go run ./cmd/server
```

It listens on `127.0.0.1:8787` by default and exposes:

- `POST /v1/chat/completions`
- `GET /v1/models`
- `POST /v1/auth/login`
- `GET /v1/auth/poll?state=...`
- `POST /v1/auth/refresh`

Environment variables: `WB2API_ADDR`, `WB2API_AUTH_DIR` (default `~/.wb2api`), and `WB2API_STRATEGY` (`roundrobin` or `fillfirst`).

## Development checks

```bash
go build ./...
go vet ./...
go test ./...
```

`core/` has no dependency on CLIProxyAPI and can be tested offline with mocked upstream responses. Protocol notes are in `notes/`; captured protocol evidence is in `specs/`.

## Compliance

- Unofficial project: not affiliated with Tencent, not authorized or endorsed by Tencent.
- You must own a lawful subscription and comply with Tencent's service terms and local law.
- For personal study and research only; do not use it commercially, resell it, or expose it as a public service.
- Account restrictions and other usage risks are your own responsibility.
- Released under the [MIT](LICENSE) license; see `NOTICE.md`. This repository does not contain third-party reference code.

---

<a id="chinese"></a>
[English](#top) | **中文**

# wb2api

一个腾讯 CodeBuddy / WorkBuddy 的非官方本地反代。登录你自己的订阅后，wb2api 会把服务包装成 OpenAI 兼容 API，让 Claude Code、Codex CLI 等工具使用。

> 本项目与腾讯无关。必须使用自己的合法订阅，遵守腾讯服务条款，仅限个人学习研究。详见[合规](#合规)。

![wb2api 终端运行截图](docs/screenshots/wb2api-terminal.png)

## 已实现内容

- OAuth 登录、token 刷新和多账号轮转
- OpenAI 兼容 chat completions，支持流式输出
- 以 CLIProxyAPI 插件作为主要分发形态
- 附带独立 HTTP 服务，方便开发和调试
- 注入会话与 trace 头族，这是上游共享 prompt cache 生效的必要条件

缓存行为如实说明：注入头部后，共享前缀可以命中上游缓存；但用户自己的对话内容不会被上游缓存。缓存还有 TTL，因此不是每次请求都会命中。详细证据见 `specs/capture-2026-09-02.md`。

## 作为 CLIProxyAPI 插件使用

先构建插件。CLIProxyAPI SDK 要求 Go 1.26+，`-buildmode=c-shared` 还需要 gcc/cgo。插件模块固定依赖 CLIProxyAPI `v7.2.30`，这也是当前测试过的宿主版本。如果宿主升级，请先更新依赖锁定、重新构建并验证；不要默认 ABI 一定兼容。

```bash
cd cmd/plugin
go build -buildmode=c-shared -o workbuddy.so .
cp workbuddy.so <CLIProxyAPI插件目录>/linux/amd64/
```

在宿主 `config.yaml` 中启用：

```yaml
host: 127.0.0.1
plugins:
  enabled: true
  dir: "/abs/path/to/plugins"
  configs:
    workbuddy:
      enabled: true
auth-dir: "~/.cli-proxy-api"
api-keys:
  - "<你的-api-key>"
remote-management:
  secret-key: "<你的管理密钥>"
```

`api-keys` 用于代理客户端鉴权；`remote-management.secret-key` 是宿主管理 API 的另一把密钥。通过管理 API 启动 WorkBuddy 登录：

```bash
curl -H "Authorization: Bearer <你的管理密钥>" \
  http://127.0.0.1:8317/v0/management/workbuddy-auth-url
```

在浏览器里打开返回的 `url` 并完成授权，然后用返回的 `state` 轮询，直到状态变为 `ok`：

```bash
curl -H "Authorization: Bearer <你的管理密钥>" \
  "http://127.0.0.1:8317/v0/management/get-auth-status?state=<state>"
```

登录成功后，凭据会写入 `auth-dir`。

然后配置客户端。Claude Code：

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "<你的-api-key>",
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:8317"
  },
  "model": "hy3"
}
```

Codex CLI：

```toml
model = "hy3"
model_provider = "workbuddy"

[model_providers.workbuddy]
name = "workbuddy"
base_url = "http://127.0.0.1:8317/v1"
wire_api = "chat"
```

示例使用 loopback 地址和 CLIProxyAPI 默认端口 8317。上游默认 host 为空，也就是会绑定所有网络接口；如果只想本机访问，请显式设置 `host: 127.0.0.1`。模型名使用上游模型 id，例如 `hy3`、`glm-5.3`。宿主自身的接入细节以 CLIProxyAPI 官方文档为准。

## 独立开发服务

根模块需要 Go 1.22 或更高版本：

```bash
go run ./cmd/server
```

默认监听 `127.0.0.1:8787`，提供：

- `POST /v1/chat/completions`
- `GET /v1/models`
- `POST /v1/auth/login`
- `GET /v1/auth/poll?state=...`
- `POST /v1/auth/refresh`

可用环境变量：`WB2API_ADDR`、`WB2API_AUTH_DIR`（默认 `~/.wb2api`）、`WB2API_STRATEGY`（`roundrobin` 或 `fillfirst`）。

## 开发检查

```bash
go build ./...
go vet ./...
go test ./...
```

`core/` 不依赖 CLIProxyAPI，可以用 mock 上游离线测试。协议笔记在 `notes/`，抓包证据在 `specs/`。

<a id="合规"></a>

## 合规

- 非官方项目：与腾讯无关，未获授权，也没有官方背书。
- 必须拥有合法订阅，并遵守腾讯服务条款和当地法律。
- 仅限个人学习研究；不要用于商业用途、转售或公开服务。
- 账号风控等使用风险由使用者自行承担。
- 以 [MIT](LICENSE) 发布，另见 `NOTICE.md`；仓库不包含第三方参考代码。
