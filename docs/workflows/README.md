# 这个目录为什么还有 workflow

GitHub 只认 `.github/workflows/*.yml`，而写入该目录需要带 **`workflow` scope** 的凭据。
本仓的 5 条 workflow 最初是作为「模板」放在这里的（见 commit a02040a 的说明）。

## 已激活（2026-12-12）

以下 3 条已移入 `.github/workflows/`，都是**纯测试/校验门禁**，无外部副作用：

| workflow | 作用 |
|---|---|
| `accuracy-gate.yml` | `npm ci` → build → test → 精度阈值检查（≥0.8） |
| `api-matrix.yml` | `matrix --check`（矩阵有效性与回归） |
| `compat-scan.yml` | `scan fixtures/sample-project`（扫描冒烟） |

激活前已在本地逐条跑通：
`matrix --check` exit 0、`scan` exit 0、`accuracy` exit 0、`npm test` 27 passed。

## 仍待维护者决定（保留在本目录）

| workflow | 为什么还没启用 |
|---|---|
| `ohpm-suggest.yml` | **定时任务**（schedule）：会周期性生成替换建议，可能创建 PR；需要确认运行频率、是否需要 secrets、以及仓库是否允许 Actions 创建 PR |
| `release.yml` | **发布流程**（`push: tags` / `release`）：会走 npm 发布路径，需要 `NPM_TOKEN` 与发布策略确认 |

启用方式：把对应文件移到 `.github/workflows/` 并确认所需 secrets / 仓库权限。
