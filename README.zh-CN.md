# MergeWarden

[![Release](https://img.shields.io/github/v/release/sjh9714/mergewarden?label=release)](https://github.com/sjh9714/mergewarden/releases)
[![CI](https://github.com/sjh9714/mergewarden/actions/workflows/ci.yml/badge.svg)](https://github.com/sjh9714/mergewarden/actions/workflows/ci.yml)
[![MergeWarden](https://github.com/sjh9714/mergewarden/actions/workflows/mergewarden.yml/badge.svg)](https://github.com/sjh9714/mergewarden/actions/workflows/mergewarden.yml)
[![GitHub Stars](https://img.shields.io/github/stars/sjh9714/mergewarden?style=flat)](https://github.com/sjh9714/mergewarden/stargazers)
[![License](https://img.shields.io/github/license/sjh9714/mergewarden)](LICENSE)

**面向 GitHub 维护者的确定性 PR 审查队列与安全边界检查工具。**

粘贴任意公开 GitHub 仓库或 PR。MergeWarden 会识别缺少审查背景的 PR、工作流权限提升、智能体控制文件改动、提示词注入路径以及包安装脚本。不检出代码，不需要登录，也不使用 AI。

[**打开在线 Web 工具 ↗**](https://sjh9714.github.io/mergewarden/) · [快速上手](docs/getting-started.md) · [文档索引](docs/README.md) · [English](README.md)

![MergeWarden 公开审查队列](docs/assets/hero-queue.png)

## 查看公开仓库的审查队列

打开 [**sjh9714.github.io/mergewarden**](https://sjh9714.github.io/mergewarden/) 并粘贴 `owner/repository` 或完整 GitHub 仓库 URL。

浏览器读取最近 30 个开放 PR 摘要，排除可信仓库角色、base 仓库分支及已知维护机器人，然后读取最多 10 个外部 PR 详情，并按确定性背景事实排序：

| 事实           | 含义                                     |
| -------------- | ---------------------------------------- |
| 没有关联 issue | 正文没有 issue 编号、URL 或关闭关键词    |
| 描述过短       | 正文中的有效说明少于 80 个字符           |
| 未使用模板     | 仓库有可见的 PR 模板结构，但正文没有保留 |
| 改动过大       | 超过 50 个文件或 1,500 行改动            |

首次贡献仅作为背景信息展示，绝不参与评分。MergeWarden 不会将贡献标记为垃圾、低质量或 AI 生成，也不会自动关闭、加标签、评分或评论。

需要更大的已认证队列且不想克隆仓库时，请使用 CLI：

```bash
GH_TOKEN=... npx --yes mergewarden@0.10.4 triage owner/repository
```

## 运行详细 PR 风险检查

每个队列条目都可直接跳转到详细检查，也可在同一页面直接粘贴 PR URL 或 `owner/repository#number`。详细检查覆盖四类安全边界：

| 检查             | 需要复核的改动                                             |
| ---------------- | ---------------------------------------------------------- |
| 工作流权限       | 工作流获得写权限、使用危险触发器或引用可移动的 Action 版本 |
| 智能体指令       | PR 修改 `AGENTS.md`、`CLAUDE.md`、`.mcp.json` 等控制文件   |
| 不可信提示词输入 | PR 文本进入工作流中的智能体提示词                          |
| 安装脚本         | 包清单新增或修改安装阶段的生命周期脚本                     |

![MergeWarden 详细 PR 风险检查](docs/assets/scan-preview.png)

不用克隆目标仓库也能从终端运行同一检查：

```bash
npx --yes mergewarden@0.10.4 scan https://github.com/owner/repository/pull/123
```

完整规则与严重级别配置见[配置参考](docs/configuration.md)。

## 添加 Action

Action 自动运行详细 PR 风险检查，不会自动排序审查队列。

新建 `.github/workflows/mergewarden.yml`：

```yaml
name: MergeWarden PR Risk Check

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  mergewarden:
    runs-on: ubuntu-latest
    steps:
      - uses: sjh9714/mergewarden@v0.10.4
        with:
          comment: auto
```

`comment: auto` 在没有可操作结果时保持安静，发现风险时仅更新同一条评论。现有 Action 默认行为保持不变。

如需不可变安装，请直接固定发布提交 SHA（MergeWarden 不发布也不推荐使用可变 `v0` 标签）：

```yaml
- uses: sjh9714/mergewarden@d63b4fc8c09c540375f039ecd30d2fce56abf31f
```

## 安全边界

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/trust-boundary-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/trust-boundary-light.png" />
  <img alt="MergeWarden 零检出信任边界与数据隔离流程" src="docs/assets/trust-boundary-light.png" />
</picture>

- **浏览器直连，无遥测**：网页端直接访问公开 GitHub API，无后端且不保存任何目标数据。
- **最小化只读拉取**：队列仅读取元数据及每个 PR 准确 base commit 上的模板；详细检查只读取触发规则所需文件。
- **零检出、不执行代码**：网页端、CLI 与 Action 均不会检出或执行 PR 代码。
- **防篡改策略加载**：策略配置始终来自准确的 base commit SHA，绝不信任 PR head 中的策略文件。
- **确定性规则，零大模型调用**：分析全程不调用大模型，同一 PR 始终产生一致结果。
- **证据不完整绝不静默通过**：缺失文件、速率限制或采样上限（30 条摘要 / 10 个外部 PR 详情）均明确标记为不完整。

完整说明见[安全模型](docs/security-model.md)与[证据模型](docs/evidence-model.md)。

## 证据与高级接口

| 入口          | 用途                                                  | 文档                                                                                   |
| ------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Web 应用      | 零登录公开审查队列与交互式 PR 风险检查                | [在线体验 ↗](https://sjh9714.github.io/mergewarden/) · [指南](docs/getting-started.md) |
| CLI           | 无需克隆即可运行带认证的 `triage` 队列与 `scan` 检查  | [CLI 参考](docs/cli.md) · [Triage CLI](docs/triage.md)                                 |
| GitHub Action | 自动化 PR 安全边界检查，支持静默 `comment: auto`      | [Action 参考](docs/action-reference.md) · [配置](docs/configuration.md)                |
| MCP Server    | 在创建 PR 前为本地编码智能体提供 `check_change_scope` | [`packages/mcp/README.md`](packages/mcp/README.md)                                     |

- **实验性状态**：目前尚未证明能节省维护者审查时间或带来持续使用，产品扩展已暂停，详见[路线图与证据限制](docs/roadmap.md)。
- **队列评估研究**：[Triage 是否有帮助](docs/study/does-triage-help.md)记录了现有测量结果及局限性（验证了条目区分度，但未证明时间节省）。
- **完整文档**：更多编码工具集成（`Claude Code`、`Copilot`、`Codex`、`Cursor`）、规则文档与可复现研究请见[文档索引](docs/README.md)。

## 参与贡献

```bash
pnpm install --frozen-lockfile
pnpm build
pnpm test
pnpm typecheck
pnpm lint
pnpm format:check
```

每条新规则都需要通过样例、失败样例和报告快照。详情见[贡献指南](CONTRIBUTING.md)。

## 许可证

[MIT](LICENSE)
