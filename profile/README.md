<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="维科集团数智中心 — Veken Group Digital Intelligence Center" src="./assets/hero-light.svg" width="100%">
</picture>

### 维科集团数智中心 · Enterprise AI Infrastructure

[Website](https://www.veken.com) • [MCP Gateway](https://github.com/veken-group/mcp-gateway) • [LLM Gateway](https://github.com/veken-group/llm-gateway) • [Contributing](https://github.com/veken-group/.github/blob/main/CONTRIBUTING.md)

**为企业级 AI 落地构建统一、可观测的算力与工具基础设施**

Digital Intelligence Center of [Veken Group](https://www.veken.com) (est. 1905, Ningbo, China)

</div>

---

> [!NOTE]
> 维科集团始创于 1905 年，聚焦新能源、新材料与现代制造。数智中心秉持开源与开放标准，将生产验证过的 AI 网关、工具治理与可观测工程底座持续沉淀并对外共享。

---

### Quick Start

```shell
# Veken MCP Gateway — 集团 MCP 工具统一入口
git clone https://github.com/veken-group/mcp-gateway.git && cd mcp-gateway
cp backend/configs/config.example.toml backend/configs/config.default.toml
pnpm install && pnpm wire && pnpm dev

# CloseAI LLM Gateway — 企业级大模型算力网关（Docker Compose 一键拉起）
git clone https://github.com/veken-group/llm-gateway.git && cd llm-gateway
cp .env.example .env && docker compose up -d --build
```

**[MCP Gateway Docs →](https://github.com/veken-group/mcp-gateway#readme)** · **[LLM Gateway Deploy →](https://github.com/veken-group/llm-gateway/blob/main/deploy/README.md)**

---

### What We Build · 核心能力

**AI Gateways & Routing**

- [Veken MCP Gateway](https://github.com/veken-group/mcp-gateway) — 统一 `/mcp` 与场景化虚拟入口 `/mcp/{slug}`，自动同步上游 MCP Server 工具目录与健康探测
- [CloseAI LLM Gateway](https://github.com/veken-group/llm-gateway) — Go 控制面 + Bifrost OSS 数据面，支持 OpenAI / Anthropic 协议转发、Virtual Key 鉴权与配额治理

**Observability & Governance**

- 原生接入 OpenTelemetry，覆盖 Traces、Metrics 与结构化调用审计日志
- 面向企业内部多业务团队的细粒度权限计算、生命周期管理与高可靠运行保障

---

### Projects · 开源项目

| Repository | Description |
| :--- | :--- |
| **[mcp-gateway](https://github.com/veken-group/mcp-gateway)** | 集团 MCP 工具统一网关 — 上游 Server 自动同步、场景化虚拟入口 `/mcp/{slug}`、健康监测与 OTel 全链路观测（Go · Nuxt） |
| **[llm-gateway](https://github.com/veken-group/llm-gateway)** | 企业级大模型算力网关管理平台（CloseAI）— Go 控制面 + Bifrost 数据面，支持 OpenAI / Anthropic 转发、Virtual Key 鉴权与流量可观测（Go · Nuxt） |

<details>
  <summary><strong>Engineering Stack &amp; Architecture Details</strong></summary>
  <br/>
  <ul>
    <li><strong>Backend &amp; Control Plane</strong> — Go 1.26, Chi, GORM, PostgreSQL 17, SQLite</li>
    <li><strong>Data Plane &amp; Protocols</strong> — Model Context Protocol (MCP), Bifrost OSS, OpenAI &amp; Anthropic APIs</li>
    <li><strong>Frontend &amp; Console</strong> — Nuxt 4, Vue, TypeScript, Tailwind CSS, @nuxt/ui</li>
    <li><strong>Observability &amp; Ops</strong> — OpenTelemetry (Traces / Metrics / Logs), Docker Compose, Nginx</li>
  </ul>
</details>

---

### Community & Governance · 协作与规范

**Connect:** [veken.com](https://www.veken.com) · [GitHub Organization](https://github.com/veken-group)

**Contribute:** [Contributing Guide](https://github.com/veken-group/.github/blob/main/CONTRIBUTING.md) · [Security Policy](https://github.com/veken-group/.github/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/veken-group/.github/blob/main/CODE_OF_CONDUCT.md)

---

<sub>Veken Group Digital Intelligence Center · Est. 1905 · Ningbo, China</sub>
