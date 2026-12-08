# Contributing to KumoPixel Studio

English · [中文](CONTRIBUTING.zh-CN.md)

Thanks for your interest in contributing!

## Before you start

- Search existing issues and pull requests first.
- For a large change, open an issue before writing code so we can agree on the approach.
- For security issues, **do not** open a public issue. See [SECURITY.md](SECURITY.md).

## Repository layout

| Repository | Purpose |
| --- | --- |
| [`web`](https://github.com/kumopixel-studio/web) | Vue 3 + Vite frontend |
| [`api`](https://github.com/kumopixel-studio/api) | Go backend |
| [`.github`](https://github.com/kumopixel-studio/.github) | Organization profile and community files |

Each repository has its own README with setup instructions. When in doubt, start there.

## Development

Common requirements:

- **Frontend:** Node.js 20+ and pnpm 9+
- **Backend:** Go 1.22+
- **Formatting:** Prettier + ESLint for frontend, `gofmt` for Go

Run the relevant checks before pushing:

```bash
# frontend
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test:unit -- --run

# backend
go vet ./...
go test ./...
```

## Branching and commits

- Branch from `main`: `feat/short-description`, `fix/short-description`, `docs/short-description`.
- Use [Conventional Commits](https://www.conventionalcommits.org/):
  - `feat: add project filter`
  - `fix: handle empty response`
  - `docs: update deployment guide`
  - `chore: bump dependencies`
- Keep commits focused. One logical change per commit is ideal.

## Pull requests

- Keep PRs small and focused.
- Link the related issue, for example: `Closes #123`.
- Include screenshots or a short GIF for UI changes.
- Make sure CI is green before requesting review.
- One maintainer approval is required to merge.
- Update documentation when behavior changes.

## Code style

- Frontend: ESLint + Prettier, strict TypeScript.
- Backend: `gofmt`, `go vet`, and tests for non-trivial logic.
- Prefer clear names over comments; comment only when the reason is not obvious.

## License

By contributing, you agree that your contributions are licensed under the license of the repository you are contributing to.