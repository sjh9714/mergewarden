# MergeWarden

[![Release](https://img.shields.io/github/v/release/sjh9714/mergewarden?label=release)](https://github.com/sjh9714/mergewarden/releases)
[![CI](https://github.com/sjh9714/mergewarden/actions/workflows/ci.yml/badge.svg)](https://github.com/sjh9714/mergewarden/actions/workflows/ci.yml)
[![Deploy Web](https://github.com/sjh9714/mergewarden/actions/workflows/pages.yml/badge.svg)](https://github.com/sjh9714/mergewarden/actions/workflows/pages.yml)
[![GitHub Stars](https://img.shields.io/github/stars/sjh9714/mergewarden?style=flat)](https://github.com/sjh9714/mergewarden/stargazers)
[![License](https://img.shields.io/github/license/sjh9714/mergewarden)](LICENSE)

**Deterministic PR review queue and security-boundary checker for GitHub maintainers.**

Paste any public GitHub repository or pull request. MergeWarden surfaces missing review context, workflow privilege escalations, agent control-plane edits, prompt-injection paths, and package install scripts. No checkout. No login. No AI.

[**Try Live Web App ↗**](https://sjh9714.github.io/mergewarden/) · [Getting Started](docs/getting-started.md) · [Documentation](docs/README.md) · [简体中文](README.zh-CN.md)

![MergeWarden public review queue](docs/assets/hero-queue.png)

## Review a public repository

Open [**sjh9714.github.io/mergewarden**](https://sjh9714.github.io/mergewarden/) and paste `owner/repository` or a full GitHub repository URL.

The browser reads the latest 30 open pull request summaries, excludes trusted repository roles, base-repository branches, and known maintenance automation, then loads details for up to 10 external pull requests. Rows are ordered by deterministic facts a maintainer checks before reading code:

| Fact             | What it means                                                                 |
| ---------------- | ----------------------------------------------------------------------------- |
| No linked issue  | The body has no issue number, issue URL, or closing keyword                   |
| Thin description | The body has fewer than 80 characters of prose                                |
| Template unused  | The repository has a visible PR template structure that the body did not keep |
| Oversized        | The change exceeds 50 files or 1,500 changed lines                            |

First contribution is shown purely as context and never used as a score. MergeWarden never labels a contribution as spam, low quality, or AI generated, and never auto-closes, labels, scores, or comments on a pull request.

For a larger authenticated queue without cloning, use the CLI:

```bash
GH_TOKEN=... npx --yes mergewarden@0.10.4 triage owner/repository
```

## Run the detailed PR risk scan

Every queue row links directly to the detailed scan, or you can paste any pull request URL or `owner/repository#number` on the same page. It evaluates four deterministic security boundaries:

| Check                   | What deserves review                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------ |
| Workflow permissions    | A workflow gains write access, uses a dangerous trigger, or depends on a moving Action reference |
| Agent instructions      | A PR changes `AGENTS.md`, `CLAUDE.md`, `.mcp.json`, or another file that steers coding agents    |
| Untrusted prompt inputs | Pull request text reaches an agent prompt in a workflow                                          |
| Install scripts         | A package manifest adds or changes install-time lifecycle code                                   |

![MergeWarden detailed PR risk scan](docs/assets/scan-preview.png)

Run the same scan from a terminal without cloning the target repository:

```bash
npx --yes mergewarden@0.10.4 scan https://github.com/owner/repository/pull/123
```

See the [configuration reference](docs/configuration.md) for every deterministic rule and severity option.

## Add the Action

The Action automates the detailed PR risk scan on incoming pull requests. It does not reorder the review queue.

Create `.github/workflows/mergewarden.yml`:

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

`comment: auto` stays quiet when there is nothing actionable and updates one comment when a finding deserves review. Existing Action defaults are unchanged.

For an immutable install, pin the release commit SHA directly. MergeWarden does not publish or recommend a mutable `v0` tag.

```yaml
- uses: sjh9714/mergewarden@d63b4fc8c09c540375f039ecd30d2fce56abf31f
```

## Safety boundaries

```mermaid
flowchart LR
  PR["GitHub PR Metadata & Diff<br/>(untrusted head · read-only API)"] --> Fetch["Minimal Read-Only Fetch<br/>exact base commit policy & templates"]
  subgraph Boundary["Zero-Checkout Trust Boundary"]
    Fetch --> Rules["Deterministic Rule Engine<br/>no checkout · no code exec · no LLM"]
  end
  Rules --> Out["Review Queue & Actionable Findings<br/>explicit incomplete state on gaps"]
```

- **Direct browser access, zero telemetry**: The web app talks directly to the public GitHub API with no backend and stores nothing.
- **Minimal read-only fetches**: The queue reads metadata and templates at each PR's exact base commit. The detailed scan reads only the files required by deterministic rules.
- **No checkout**: MergeWarden does not execute pull-request code in the web app, CLI, or Action.
- **Anti-tamper policy loading**: Policy comes from the exact base commit, never the untrusted PR head.
- **Deterministic, zero LLM**: Analysis never calls a language model. Same PR produces identical findings.
- **Explicit incomplete evidence**: Missing files, rate limits, or browser sample caps (30 summaries / 10 external PR details) are reported as incomplete and never presented as a pass.

Read the [security model](docs/security-model.md) and [evidence model](docs/evidence-model.md) for the full trust boundary.

## Evidence and advanced interfaces

| Surface       | Purpose                                                              | Reference                                                                               |
| ------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Web App       | Zero-login public review queue & interactive PR risk scan            | [Live App ↗](https://sjh9714.github.io/mergewarden/) · [Guide](docs/getting-started.md) |
| CLI           | Authenticated `triage` queues and terminal `scan` without cloning    | [CLI Reference](docs/cli.md) · [Triage CLI](docs/triage.md)                             |
| GitHub Action | Automated PR security-boundary check with quiet `comment: auto` mode | [Action Reference](docs/action-reference.md) · [Config](docs/configuration.md)          |
| MCP Server    | Pre-PR `check_change_scope` verification for local coding agents     | [`packages/mcp/README.md`](packages/mcp/README.md)                                      |

- **Experimental status**: Review-time savings and repeat maintainer use have not yet been demonstrated. Product expansion is on hold; see the [roadmap and evidence limits](docs/roadmap.md).
- **Queue measurement**: [Does triage help?](docs/study/does-triage-help.md) records the existing queue study and its main limit (it measured row discrimination, not whether maintainers save time).
- **Full documentation**: Explore the [documentation index](docs/README.md) for coding-tool integrations (`Claude Code`, `Copilot`, `Codex`, `Cursor`), rule references, and reproducible studies.

## Contributing

```bash
pnpm install --frozen-lockfile
pnpm build
pnpm test
pnpm typecheck
pnpm lint
pnpm format:check
```

Every new rule needs a passing fixture, a failing fixture, and a report snapshot. See the [contribution guide](CONTRIBUTING.md).

## License

[MIT](LICENSE)
