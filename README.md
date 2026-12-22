<!-- markdownlint-disable MD033 MD041 -->

<div align="center">

<img alt="openwiki-skill" src="./static/openwiki-skill-lockup.png" width="620">

### The self-maintaining wiki, as agent skills.

[![skills.sh](https://skills.sh/b/JHSeo-git/openwiki-skill)](https://skills.sh/JHSeo-git/openwiki-skill)

</div>

Write, maintain, and answer from OpenWiki wikis — repository documentation in `openwiki/` and a personal knowledge wiki in `~/.openwiki/wiki` — a port of [langchain-ai/openwiki](https://github.com/langchain-ai/openwiki) v0.11.0 for coding agents like Claude Code and Codex.

The upstream CLI drives an LLM through provider APIs. This port drops that plumbing: your coding agent already *is* the LLM, with filesystem and git tools attached, so it executes the same workflow directly — the upstream system prompts are reproduced verbatim inside the skills, with harness differences marked `[adapted]`. No API key, no runtime, no configuration.

**openwiki-skill gives you:**

- **Agent-written repo docs that stay accurate** — a bounded planner fixes the page set, one worker writes each page and records its material Claims against `repo://` evidence, and updates revisit exactly the pages whose evidence moved, each evaluated against the last commit it was actually verified against rather than one wiki-wide baseline. Clean no-ops when nothing relevant changed; a run that stops early leaves its finished pages committable and flags the rest as still owed.
- **A personal knowledge wiki** fed by read-only MCP/source tools, web search, and repository manifests. Personal runs are shell-free, including bookkeeping; use native file and clock tools, and configure connector authentication outside ingestion.
- **Wiki-first Q&A** that answers from either wiki, citing pages and their inline source references. With upstream's optional MCP retrieval tools connected, it can search linked repository workspaces and read the exact relevant sections; without them it reads the selected wiki's Markdown directly.
- **Open Knowledge Format** ([OKF v0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)) output: YAML front matter on every concept page (only `type` required; producer extensions preserved), code-owned `generated` provenance stamped on every body change, per-page `sources` evidence projected from the run's Claims, an evidence-backed concept graph, deterministically generated `index.md` per directory (root bundle metadata preserved across updates), and automatic normalization of non-compliant pages — wikis stay interoperable with the upstream CLI, so either tool can continue a wiki the other started.
- **Validated rendering after every run** — broken Mermaid fences degrade to text fences instead of breaking the page, and broken internal links or heading anchors are stamped in place for the next update to repair.
- **Multilingual wikis** (BCP-47): the output language persists in run metadata, index headings localize, and switching it rewrites every page in the new language. A request naming no identifiable language stops the run instead of quietly producing an English wiki.
- **`.openwikiignore`** — a gitignore-style read boundary for repository runs: matching paths are never read, scanned, or documented.
- **Keyless scheduled updates** via local cron or a cloud routine under your subscription, plus CI templates for the API-key route.

## Quick start

```sh
npx skills add JHSeo-git/openwiki-skill
```

Or manually: copy `skills/openwiki/`, `skills/openwiki-personal/`, `skills/openwiki-ask/`, and `skills/mermaid-diagrams/` into your agent's skills directory, e.g. `~/.claude/skills/` for Claude Code. (If you installed the `migrate-wiki-to-okf` skill from v0.2.0, remove it — upstream 0.2.1 replaced it with an automatic normalization pass inside the wiki skills.)

Then ask your agent:

> Generate documentation for this repository

The first run initializes `openwiki/`: a `quickstart.md` entrypoint with a task-routing table, focused section pages under a repository-specific hierarchy, the upstream marker snippet (`<!-- OPENWIKI:START/END -->`) in root `AGENTS.md` and an existing `CLAUDE.md`, and run metadata in `openwiki/.last-update.json`. Keep it current by asking "Update the wiki" — or schedule it (see [Automation](#automation)). Since upstream v0.4.0 an **init regenerates the wiki from scratch**, keeping only a user-authored `openwiki/INSTRUCTIONS.md`; reach for update to preserve existing pages.

## Skills

| Skill | What it does |
|---|---|
| [`openwiki`](skills/openwiki/SKILL.md) | Generate (init, regenerating from scratch) or surgically refresh (update) a repo's `openwiki/` wiki — upstream's code mode, as a plan → page-queue → finalize lifecycle. Auto-detects the mode; manages the marker snippet in root `AGENTS.md` and an existing `CLAUDE.md`. |
| [`openwiki-personal`](skills/openwiki-personal/SKILL.md) | Build or maintain the personal knowledge wiki at `~/.openwiki/wiki` — upstream's personal mode. Per-source wiring guidance: [`references/connectors.md`](skills/openwiki-personal/references/connectors.md). |
| [`openwiki-ask`](skills/openwiki-ask/SKILL.md) | Answer questions from either wiki, wiki-first, citing pages. |
| [`mermaid-diagrams`](skills/mermaid-diagrams/SKILL.md) | Diagram-type choices and Mermaid syntax-safety rules the wiki skills consult when embedding diagrams — upstream's bundled skill. |

## Use

- "Update the wiki" → a planner scopes the work from the git range since the last documented commit plus any page whose cited evidence moved, then one worker per page revises it; no-ops cleanly (early git check + evidence preflight) when nothing relevant changed.
- "Document only src/auth.ts" → a scoped update preserves unrelated page framing and architecture, revising requested coverage and affected links/navigation; quickstart is included only when requested or its routing changes. A deliberately focused update can defer unrelated evidence repairs; the run stays interrupted until a later full update reconciles that debt. Language rewrites and deterministic finalization still apply.
- "Initialize the wiki in docs/" → uses `docs/` instead of `openwiki/` and records it in `.openwiki.json` at the repository root; commit that file, and later runs follow it. A directory holding files OpenWiki does not manage is refused. This does not move a wiki: an existing `openwiki/` stays where it is, and you remove it yourself.
- "Rebuild the wiki but keep the page paths" → regenerates every page in place. Paths are kept automatically when the source, the brief, and the request are unchanged; set `OPENWIKI_PRESERVE_LAYOUT` to `true` or `false` to decide it yourself.
- "Migrate the wiki to OKF" → just run an update: every run starts by normalizing non-compliant pages (minimal `type`/`title` front matter flagged `openwiki_generated: true`, bodies untouched), then enriches the flagged pages it works on.
- "Switch the wiki to Korean" → an update that queues every existing page for a rewrite in the new language (front matter titles/descriptions included, code identifiers untouched), localizes index headings, and persists the language so later runs keep writing in it.
- "Fold our LangSmith traces into the wiki" → a repo update run following [`references/runtime-evidence.md`](skills/openwiki/references/runtime-evidence.md): anomaly-weighted trace sampling synthesized into a `runtime-behavior.md` page plus the code pages it concerns.
- "How does X work?" → `openwiki-ask` retrieves relevant wiki sections when the question needs repository context, citing pages and their inline source references. Linked-workspace searches keep each result's repository identity; ambiguous workspace choices are resolved with the user. Wikis are not preloaded at task startup.
- "Set up my personal wiki" / "pull today's Slack into my wiki" → `openwiki-personal` initializes or source-updates `~/.openwiki/wiki`.
- Steer either wiki with a brief: a user-authored `openwiki/INSTRUCTIONS.md` (repo) or `~/.openwiki/INSTRUCTIONS.md` (personal) is read into every run as the "Wiki brief"; the skills read it but never rewrite it.

## Ignoring paths

Create a `.openwikiignore` file in the repository root to keep doc runs from reading or describing private, generated, or irrelevant paths. The syntax supports comments, blank lines, `*` and `**` globs, directory rules, and `!` negation:

```gitignore
secrets/
*.log
!logs/keep.log
```

This is a read boundary: ignored paths are never read, scanned, or reproduced in the generated docs, and while rules are active the run does not use git history at all. It does not guarantee a topic will never be mentioned, since the agent may still infer an ignored area from other allowed evidence such as tests, the README, or commit messages.

## Automation

[skills/openwiki/references/automation.md](skills/openwiki/references/automation.md) covers keyless scheduled updates (local cron or a cloud routine under your subscription — no API key), a scoped permission allowlist for headless runs, CI templates (GitHub Actions PR flow, GitLab MR flow, Bitbucket Pipelines PR flow — CI needs `ANTHROPIC_API_KEY` or a `claude setup-token` token; all clone full history and all open the PR even when the run fails, so a partial update's finished pages can be merged as the next run's starting point), and a Codex headless note.

## Upstream

The current sync targets upstream v0.11.0, including v0.10.0. A repository can keep its wiki outside `openwiki/` through `.openwiki.json`, page paths stay put when nothing that shapes them changed, links are written from the repository root and converted to relative ones at the end, and every submitted Claim cites line ranges. Pages follow OKF v0.3. Native MCP tools, model-call budgets, and provider changes remain upstream-owned.

Upstream 0.6.0 can run native page workers in parallel. This port follows upstream's host-agent skill, which still processes one page at a time, with quickstart last. It does not implement the native worker pool, MCP server, or `openwiki link` registry. The personal-mode shell restriction is a skill rule here; unattended hosts should also disable shell tools. Existing CLI-only personal sources need a read-only connector.

System prompt, workflow, and metadata semantics derive from [langchain-ai/openwiki](https://github.com/langchain-ai/openwiki) (MIT). Pinned commit and sync procedure: [UPSTREAM.md](UPSTREAM.md). Releases track upstream versions in lockstep — what each sync ported is in [CHANGELOG.md](CHANGELOG.md) and the [GitHub Releases](https://github.com/JHSeo-git/openwiki-skill/releases). The `openwiki-ask` skill and the keyless automation angle were inspired by [jatinmayekar/openwiki-for-claude-code](https://github.com/jatinmayekar/openwiki-for-claude-code) (MIT).

## License

[MIT](LICENSE)
