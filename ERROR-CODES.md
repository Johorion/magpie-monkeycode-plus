# 错误码与 HTTP 状态约定

插件出错时统一返回：

```json
{ "error": { "message": "...", "type": "...", "code": "...", "status": 404 } }
```

`code` 是稳定词表，调用方按它分支；`message` 经过脱敏，保留接口原文摘要，不包含完整 token / Cookie。`status` 决定宿主行为。

- 401 登录类响应带 `X-Magpie-Sign-In: expired`（由宿主标记该账号需重新登录）；其它 401 带 `X-Magpie-Sign-In: kept`。
- 404 只用于模型不存在或无权限（宿主只搁置该模型）；不支持的端点返回 501。
- 5xx 只表示服务端/网络故障，不用于参数错误或模型权限。
- 流式响应已经开始（HTTP 200）后出错，只能发一条 SSE 错误帧，随后以 `data: [DONE]` 结束。

| code | 典型 HTTP | 含义 |
|---|---|---|
| `sign_in_required` | 401 | 尚未登录或缺少登录态 |
| `session_expired` | 401 | 登录态已过期或被拒绝，需要重新登录 |
| `audit_blocked` | 403 | 内容审核或账号风控拦截；不判登录失效 |
| `invalid_request` | 400 | 请求参数不合法 |
| `model_not_found` | 404 | 模型不存在或当前账号无权限 |
| `concurrency_conflict` | 409 | 并发冲突，可稍后重试 |
| `rate_limited` | 429 | 被限流或处于本地冷却期，遵守 `Retry-After` |
| `upstream_unavailable` | 503 | 接口暂时不可用 |
| `upstream_timeout` | 504 | 接口超时 |
| `upstream_error` | 502 | 接口返回错误；余额不足 / 账号未激活被包装成 400 时改判 402 且状态保持 `kept` |
| `internal_error` | 500 | 插件内部错误 |
| `not_implemented` | 501 | 不支持的端点或功能 |
