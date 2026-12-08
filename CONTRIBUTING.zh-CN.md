# 为 KumoPixel Studio 贡献

[English](CONTRIBUTING.md) · 中文

感谢你有兴趣参与贡献！

## 开始之前

- 先搜索已有的 Issue 和 Pull Request，避免重复。
- 如果是较大的改动，请先开 Issue 讨论方案，再动手写代码。
- 如果是安全漏洞，**不要**公开提 Issue，请阅读 [SECURITY.md](SECURITY.md)。

## 仓库结构

| 仓库 | 用途 |
| --- | --- |
| [`web`](https://github.com/kumopixel-studio/web) | Vue 3 + Vite 前端 |
| [`api`](https://github.com/kumopixel-studio/api) | Go 后端 |
| [`.github`](https://github.com/kumopixel-studio/.github) | 组织主页与社区文件 |

每个仓库都有自己的 README 和开发说明。不确定从哪里开始时，先看对应仓库的 README。

## 开发环境

通用要求：

- **前端：** Node.js 20+ 和 pnpm 9+
- **后端：** Go 1.22+
- **格式化：** 前端用 Prettier + ESLint，Go 用 `gofmt`

推送前请运行相关检查：

```bash
# 前端
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test:unit -- --run

# 后端
go vet ./...
go test ./...
```

## 分支与提交

- 从 `main` 切分支：`feat/short-description`、`fix/short-description`、`docs/short-description`。
- 使用 [Conventional Commits](https://www.conventionalcommits.org/)：
  - `feat: add project filter`
  - `fix: handle empty response`
  - `docs: update deployment guide`
  - `chore: bump dependencies`
- 提交尽量聚焦，一个提交只做一件事。

## Pull Request

- PR 尽量小而聚焦。
- 关联对应的 Issue，例如：`Closes #123`。
- UI 改动请附截图或短 GIF。
- 请求评审前确保 CI 通过。
- 合并需要一位维护者批准。
- 行为发生变化时，同步更新文档。

## 代码风格

- 前端：ESLint + Prettier，严格 TypeScript。
- 后端：`gofmt`、`go vet`，非平凡逻辑要有测试。
- 命名优先表达清楚，注释只解释不明显的设计原因。

## 许可证

参与贡献即表示你同意：你的贡献按所在仓库的许可证进行授权。