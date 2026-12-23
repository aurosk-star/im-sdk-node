# @aurosk-star/im-sdk-node（Node.js / TypeScript）

[![CI](https://img.shields.io/github/actions/workflow/status/aurosk-star/im-sdk-node/ci.yml?branch=main&label=CI)](https://github.com/aurosk-star/im-sdk-node/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/aurosk-star/im-sdk-node?label=release&color=orange)](https://github.com/aurosk-star/im-sdk-node/releases)
[![Downloads](https://img.shields.io/github/downloads/aurosk-star/im-sdk-node/total?label=downloads&color=blue)](https://github.com/aurosk-star/im-sdk-node/releases)
[![npm version](https://img.shields.io/npm/v/@aurosk-star/im-sdk-node.svg)](https://www.npmjs.com/package/@aurosk-star/im-sdk-node)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

[aurosk-IM](https://github.com/aurosk-star/aurosk-im) 服务端 API（`/api/im/v1`）的 Node.js/TypeScript SDK，零运行时依赖，要求 Node.js >= 18。

## 安装

```bash
npm install @aurosk-star/im-sdk-node
# 或直接从仓库安装
npm install github:aurosk-star/im-sdk-node
```

## 使用

```ts
import { IMClient, IMError } from '@aurosk-star/im-sdk-node';

const im = new IMClient({
  baseURL: 'http://127.0.0.1:8081',
  appID: process.env.IM_APP_ID!,
  appKey: process.env.IM_APP_KEY!,
  timeoutMs: 10_000, // 可选，默认 10s
  retries: 2,        // 可选，幂等请求失败重试次数，默认 2
});

// 同步用户资料
await im.upsertUser('1001', { nickname: '张三', avatar: 'https://cdn/a.png', status: 'active' });

// 签发客户端连接 token
const { token, expires_at } = await im.issueToken('1001');

// 强制登出 / 吊销 token
await im.revokeToken('1001');

// 发送系统消息（可带幂等键）
await im.sendSystemMessage(
  { from_uid: 'system', to_uid: '1001', type: 'text', content: '欢迎使用 IM' },
  { idempotencyKey: 'welcome-1001' }
);

// 实时通知推送，返回是否已投递（离线返回 false）
const delivered = await im.push('1001', { type: 'like', post_id: 123 });

// 拉黑 / 禁言同步
await im.setBlock('1001', '1002');
await im.deleteBlock('1001', '1002');
await im.setMute('1001', { muted_until: '2026-01-03T00:00:00Z', reason: '违规发言' });
await im.deleteMute('1001');

// 限流配置
const cfg = await im.getRateLimitConfig(); // { per_minute, per_day }
await im.updateRateLimitConfig({ per_minute: 30, per_day: 500 });

// 事件拉取（用于异步消费 / 对账）
const { events, next_cursor, has_more } = await im.pullEvents({ after: 0, limit: 100 });

// 健康检查（2xx 即健康）
await im.health();
```

## 接口清单

| 方法 | 服务端接口 |
|---|---|
| `upsertUser(uid, profile)` | `PUT /api/im/v1/users/{uid}` |
| `issueToken(uid)` | `POST /api/im/v1/users/{uid}/token` |
| `revokeToken(uid)` | `POST /api/im/v1/users/{uid}/logout` |
| `sendSystemMessage(req, { idempotencyKey })` | `POST /api/im/v1/messages/system` |
| `push(uid, payload)` | `POST /api/im/v1/push` |
| `setBlock(blocker, blocked)` | `PUT /api/im/v1/blocks/{blocker}/{blocked}` |
| `deleteBlock(blocker, blocked)` | `DELETE /api/im/v1/blocks/{blocker}/{blocked}` |
| `setMute(uid, { muted_until, reason })` | `PUT /api/im/v1/mutes/{uid}` |
| `deleteMute(uid)` | `DELETE /api/im/v1/mutes/{uid}` |
| `getRateLimitConfig()` | `GET /api/im/v1/config/rate-limit` |
| `updateRateLimitConfig(cfg)` | `PUT /api/im/v1/config/rate-limit` |
| `pullEvents({ after, limit })` | `GET /api/im/v1/events?after=&limit=` |
| `health()` | `GET /api/im/v1/health` |

## 错误处理

所有错误统一抛出 `IMError`：

- `status`：HTTP 状态码，网络错误/超时为 `0`
- `code`：业务码（响应包中的 `code`），非业务错误为 `-1`
- `body`：原始响应体
- `retryable`：是否适合重试（`status === 0 || 429 || >= 500`）

重试策略：`GET` / `PUT` / `DELETE` 以及带 `Idempotency-Key` 的 `POST` 自动重试（指数退避）；普通 `POST` 不重试，避免重复写入。

## 开发与测试

```bash
npm ci          # 按 package-lock.json 安装依赖
npm run build   # 编译到 dist/
npm test        # 编译并运行 node --test
```

## 生产包与发布

```bash
npm pack        # 生成 aurosk-star-im-sdk-node-1.0.0.tgz（prepack 自动编译）
```

- GitHub Release 附件提供生产包 `im-sdk-node-1.0.0.tgz` 与 `SHA256SUMS`。
- 发布 npm 需配置 `NPM_TOKEN` 后执行 `npm publish --access public`；CI 在 `v*` 标签触发 Release 流程。
- 当前版本 `1.0.0`，遵循语义化版本。
