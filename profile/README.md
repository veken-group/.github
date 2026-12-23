<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png">
  <img alt="VEKEN 维科集团数智中心" src="./assets/banner-light.png" width="460">
</picture>

<br/>

### Build enterprise AI on open infrastructure

[Website](https://www.veken.com) • [MCP Gateway](https://github.com/veken-group/mcp-gateway) • [LLM Gateway](https://github.com/veken-group/llm-gateway) • [Contributing](https://github.com/veken-group/.github/blob/main/CONTRIBUTING.md)

**维科集团数智中心 — 统一、可观测的企业级算力与工具基础设施**

Veken Group · Est. 1905 · Ningbo, China

</div>

---

### Quick Start

```shell
# MCP Gateway
git clone https://github.com/veken-group/mcp-gateway.git
cd mcp-gateway && pnpm install && pnpm wire && pnpm dev

# LLM Gateway (Docker Compose)
git clone https://github.com/veken-group/llm-gateway.git
cd llm-gateway && cp .env.example .env && docker compose up -d --build
```

**[MCP Gateway Docs →](https://github.com/veken-group/mcp-gateway#readme)** · **[LLM Gateway Deploy →](https://github.com/veken-group/llm-gateway/blob/main/deploy/README.md)**

---

### Projects

| Repository | Description |
| --- | --- |
| **[mcp-gateway](https://github.com/veken-group/mcp-gateway)** | 集团 MCP 工具统一网关 — 上游 Server 自动同步、虚拟入口 `/mcp/{slug}`、健康监测与 OTel 可观测 |
| **[llm-gateway](https://github.com/veken-group/llm-gateway)** | 企业级大模型算力网关（CloseAI）— Go 控制面 + Bifrost 数据面，OpenAI / Anthropic 路由与 Virtual Key 治理 |

---

### Community

**Connect:** [Website](https://www.veken.com) · [GitHub](https://github.com/veken-group)

**Contribute:** [Contributing Guide](https://github.com/veken-group/.github/blob/main/CONTRIBUTING.md) · [Security Policy](https://github.com/veken-group/.github/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/veken-group/.github/blob/main/CODE_OF_CONDUCT.md)
