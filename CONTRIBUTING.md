# 贡献指南 · Contributing Guide

感谢关注 **维科集团数智中心（Veken Group Digital Intelligence Center）** 的开源与工程项目。无论是问题反馈、文档改进还是功能提交，都欢迎通过标准协作流程参与。

Thank you for your interest in contributing to **Veken Group Digital Intelligence Center** repositories. Issues, documentation improvements, and pull requests are welcome.

## 提交问题 · Reporting Issues

1. 提交前请先检索已有 Issues，避免重复报告。
2. 报告 Bug 时，请尽量提供：复现步骤、预期行为、实际行为、运行环境（版本 / 系统）与关键日志。
3. 提交功能建议时，请说明使用场景与期望解决的实际问题。
4. 若涉及安全漏洞，**请勿**在公开 Issue 中披露，请遵循 [SECURITY.md](./SECURITY.md) 的流程。

## 代码贡献流程 · Pull Request Workflow

1. Fork 目标仓库并基于默认分支（通常为 `main`）创建独立工作分支，例如 `feat/short-topic` 或 `fix/short-topic`。
2. 保持改动聚焦，避免在同一 PR 中混入无关重构。
3. 遵循目标仓库既有的代码规范与目录约定：
   - Go 项目：保持 `gofmt` 整洁，运行 `go test ./...`。
   - TypeScript / Nuxt 项目：通过对应的 lint、typecheck 与构建检查。
4. 提交信息建议使用清晰的 Conventional Commits 格式（如 `feat: ...`、`fix: ...`、`docs: ...`、`refactor: ...`）。
5. 发起 PR 时简要说明变更背景、实现方案以及已执行的验证步骤。

## 审查与合并 · Review Expectations

- 所有 PR 均需经过仓库维护者代码审查并满足对应检查要求。
- 请在审查讨论中及时响应反馈，保持沟通客观、聚焦技术本身。
- 参与协作即表示同意遵守 [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)。

---

*For repository-specific setup instructions, please refer to the `README.md` of each individual repository.*
