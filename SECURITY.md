# Security Policy / 安全策略

Reports are accepted in **English or Chinese**.

报告接受**英文或中文**。

## Supported versions / 支持的版本

Only the latest release is supported.

只支持最新发布版本。

## Reporting a vulnerability / 报告漏洞

**Do not open a public issue for security vulnerabilities.**

**不要为安全漏洞开公开 issue。**

Use GitHub's private vulnerability reporting:

改用 GitHub 的私密漏洞报告功能：

1. Open the **Security** tab of this repository. / 进入本仓库的 **Security** 标签页。
2. Click **Report a vulnerability**. / 点击 **Report a vulnerability**。

This keeps the report private until a fix is available.

这样在修复发布前，报告将保持私密。

> **Note:** This is a hobby project maintained in spare time. While security reports are taken seriously, **response time is not guaranteed**.

> **注意：** 这是一个利用业余时间维护的兴趣项目。安全报告会被认真对待，但**不承诺响应时间**。

## Scope / 范围

Emberyn stores admin credentials and passkey material in SQLite and serves a public blog with an admin API over the network.
Security-sensitive areas include, but are not limited to:

Emberyn 在 SQLite 中保存管理员凭据与通行密钥材料，并通过网络提供公开博客与管理 API。
安全敏感面包括但不限于：

- **Credential storage** — the admin password hash, JWT signing secret, optional static admin token, TOTP secrets and recovery codes, and WebAuthn passkey credentials are stored in environment variables, `.env`, or the SQLite database.

  凭据存储 — 管理员密码哈希、JWT 签名密钥、可选静态管理员令牌、TOTP 密钥与恢复码以及 WebAuthn 通行密钥凭据保存在环境变量、`.env` 或 SQLite 数据库中。
- **Authentication and sessions** — password login, HS256 JWT issuance, TOTP two-factor verification, WebAuthn passkey login, and the `/api/admin/*` endpoints they protect.

  认证与会话 — 密码登录、HS256 JWT 签发、TOTP 双因素验证、WebAuthn 通行密钥登录及其保护的 `/api/admin/*` 接口。
- **Media storage and serving** — uploads to the local media directory or a configured S3-compatible bucket, and public media delivery.

  媒体存储与分发 — 上传到本地媒体目录或已配置的 S3 兼容存储桶，以及公开媒体分发。
- **Config and database handling** — reading, writing and migrating the SQLite database, environment configuration, and static export output.

  配置与数据库处理 — SQLite 数据库的读写与迁移、环境配置以及静态导出输出。
- **Request boundary** — split public/admin CORS and Origin checks, client IP rate limiting, and trust-proxy handling.

  请求边界 — 公开域与管理域分离的 CORS 与 Origin 校验、客户端 IP 限流及受信代理处理。
- **Network calls** — HTTPS requests to a configured S3-compatible endpoint.

  网络请求 — 到已配置 S3 兼容端点的 HTTPS 请求。

## Out of scope / 不在范围内

- Vulnerabilities in S3-compatible storage providers, SQLite, reverse proxies, or external clients (report upstream).

  S3 兼容存储服务、SQLite、反向代理或外部客户端的漏洞（向上游报告）。
- Issues requiring physical access to the host. / 需要物理访问主机的问题。
- Running Emberyn with over-privileged credentials or weak secrets on an untrusted host.

  在不受控主机上使用过高权限凭据或弱密钥运行 Emberyn。

## Disclaimer / 免责声明

This software is provided "as is", without warranty of any kind.
Any commercial entity using this software is solely responsible for its own compliance with applicable laws and regulations, including the EU Cyber Resilience Act (CRA).

本软件按“原样”提供，不附带任何形式的担保。
任何使用本软件的商业实体，须自行负责遵守适用的法律法规，包括欧盟《网络弹性法案》（CRA）。
