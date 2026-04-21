# Skill Plugin Marketplace

A secure, self-hosted plugin marketplace for [Claude Code](https://claude.ai/code) Agent Skills. Clone this repository, register the local path in your Claude Code settings, and browse or install skills from your organization's approved catalog.

---

## Overview

This marketplace is a curated collection of Claude Code plugins — reusable skill bundles that extend Claude's capabilities. Because it is hosted in your own Azure Repository, your team retains full control over which plugins are available, reviewed, and approved before anyone can use them.

### Why a Private Marketplace?

| Benefit | Detail |
|---|---|
| **Security** | Every plugin is peer-reviewed before merging to `main`. No external dependencies or surprise updates. |
| **Consistency** | All developers share the same approved skill catalog. |
| **Auditability** | Git history gives a complete record of every plugin addition, update, and removal. |
| **Offline-friendly** | After cloning, the marketplace works without internet access (except plugins that use remote MCP servers). |

---

## Prerequisites

- [Claude Code CLI](https://claude.ai/code) v1.0 or later
- Git
- Azure DevOps access (required only for admins managing the repository)

---

## Quick Start

### 1. Clone the marketplace

```bash
git clone https://your-org@dev.azure.com/your-org/your-project/_git/skill-marketplace
cd skill-marketplace
```

> Replace `your-org` and `your-project` with your actual Azure DevOps organization and project names.

### 2. Register the local path in Claude Code

Open your Claude Code user settings file (`~/.claude/settings.json`) and add an `extraKnownMarketplaces` entry:

```json
{
  "extraKnownMarketplaces": {
    "org-skill-marketplace": {
      "source": "/absolute/path/to/skill-marketplace"
    }
  }
}
```

> **Windows users** — use forward slashes or escaped backslashes in the path:
> `"C:/Users/you/skill-marketplace"` or `"C:\\Users\\you\\skill-marketplace"`

The key (`"org-skill-marketplace"`) must match the `name` field in [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json).

### 3. Browse and install plugins

Or add it directly from the CLI without editing settings:

```bash
claude plugin marketplace add ./skill-marketplace
```

Then list and install:

```bash
claude plugin marketplace list
claude plugin install dev-toolkit@org-skill-marketplace
```

### 4. Keep up to date

```bash
git pull origin main
claude plugin marketplace update org-skill-marketplace
```

---

## Repository Structure

```
skill-marketplace/
├── README.md                                  ← You are here
├── .claude-plugin/
│   └── marketplace.json                       ← Marketplace manifest (the only file Claude Code requires)
├── .gitignore
├── .gitattributes                             ← Line-ending normalization for Azure Repos
├── LICENSE
└── plugins/
    ├── hello-world/                           ← Single-skill example (beginner)
    │   ├── .claude-plugin/
    │   │   └── plugin.json                   ← Plugin manifest
    │   └── skills/
    │       └── hello-world/
    │           └── SKILL.md                  ← Skill instructions
    ├── code-assistant/                        ← Single-skill example (productivity)
    │   ├── .claude-plugin/
    │   │   └── plugin.json
    │   └── skills/
    │       └── code-assistant/
    │           └── SKILL.md
    ├── dev-toolkit/                           ← Five-skill developer bundle
    │   ├── .claude-plugin/
    │   │   └── plugin.json
    │   └── skills/
    │       ├── explain-code/SKILL.md
    │       ├── write-tests/SKILL.md
    │       ├── refactor/SKILL.md
    │       ├── document-code/SKILL.md
    │       └── code-review/SKILL.md
    └── drawio/                                ← Draw.io via MCP App Server
        ├── .claude-plugin/
        │   └── plugin.json                   ← Includes mcpServers config
        └── skills/
            └── drawio/
                └── SKILL.md
```

---

## Plugin Format Specification

Each plugin lives in its own subdirectory under `plugins/` and contains:

| Path | Purpose |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest — Claude Code reads this |
| `skills/<name>/SKILL.md` | One subdirectory + SKILL.md per skill |

### Plugin Manifest (`.claude-plugin/plugin.json`)

```json
{
  "name": "plugin-id",
  "version": "1.0.0",
  "description": "What this plugin does."
}
```

Skills are **auto-discovered** from the `skills/` directory — you do not list them explicitly in `plugin.json`.

#### Manifest Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Unique plugin identifier (kebab-case) |
| `version` | string | Yes | Semantic version (`MAJOR.MINOR.PATCH`) |
| `description` | string | Yes | One-line summary |
| `mcpServers` | object | No | MCP server configurations |

#### MCP Server Configuration

For plugins that connect to an external MCP server, add entries under `mcpServers`:

```json
"mcpServers": {
  "server-name": {
    "type": "http",
    "url": "https://mcp.example.com/mcp"
  }
}
```

Supported transport types:

| Type | When to use |
|---|---|
| `http` | Remote servers reachable over HTTPS (Streamable HTTP) |
| `stdio` | Local servers started as a subprocess |

For `stdio` servers, use `"command"` and `"args"` instead of `"url"`:

```json
"mcpServers": {
  "local-tool": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "my-mcp-server"]
  }
}
```

---

## Skill Format Specification

Each skill is a directory containing a single `SKILL.md` file:

```
skills/
└── my-skill/
    └── SKILL.md
```

The skill name is taken from the **directory name**, not the file. `SKILL.md` contains YAML frontmatter and the instruction body:

```markdown
---
description: One-line description — shown to users and used by Claude for trigger matching.
---

Full skill instructions follow here as free-form Markdown.
```

### Frontmatter Fields

| Field | Required | Description |
|---|---|---|
| `description` | Yes | Plain-language description; the skill's name comes from its directory |

The body of the file is a prompt — write it as clear, unambiguous instructions for Claude to follow when the skill is invoked.

### Writing Effective Skill Instructions

- State the skill's goal in the first sentence.
- Break behavior into numbered steps.
- Specify what output Claude should produce and in what format.
- Describe edge cases and how to handle them.
- Keep instructions focused — one skill, one job.

---

## Available Plugins

| ID | Name | Skills | Tags | Description |
|---|---|---|---|---|
| `hello-world` | Hello World | 1 | example, beginner | Minimal example for learning the plugin format |
| `code-assistant` | Code Assistant | 1 | development, productivity | On-demand code writing and explanation |
| `dev-toolkit` | Developer Toolkit | 5 | development, testing, docs | Explain, test, refactor, document, and review code |
| `drawio` | Draw.io Diagrams | 1 | diagrams, mcp | Create and edit diagrams via the Draw.io MCP server |

---

## Adding Your Own Plugin

1. **Create the directory structure:**

   ```bash
   mkdir -p plugins/my-plugin/.claude-plugin
   mkdir -p plugins/my-plugin/skills/my-skill
   ```

2. **Write your skills** — create `plugins/my-plugin/skills/<skill-name>/SKILL.md` for each skill.

3. **Create the plugin manifest** — `plugins/my-plugin/.claude-plugin/plugin.json`.

4. **Register the plugin** — add an entry to `.claude-plugin/marketplace.json` following the existing format. The `source` field is just the plugin directory name (e.g., `"my-plugin"`) since `pluginRoot` is already set to `./plugins`.

5. **Validate** — run before opening a PR:

   ```bash
   claude plugin validate .
   ```

6. **Open a Pull Request** in Azure DevOps. All changes must be peer-reviewed before merging.

### Naming Conventions

- Plugin IDs and skill names use **kebab-case** (`my-great-plugin`, not `MyGreatPlugin`).
- Plugin directory name must match the `name` field in `.claude-plugin/plugin.json`.
- Skill directory name becomes the slash command (e.g., `skills/code-review/` → `/code-review`).
- `SKILL.md` is always uppercase — Claude Code will not recognize lowercase variants.

### Versioning

Follow [Semantic Versioning](https://semver.org/):

| Change type | Version bump |
|---|---|
| Bug fix or typo correction in skill instructions | PATCH (`1.0.0` → `1.0.1`) |
| New skill added to an existing plugin | MINOR (`1.0.0` → `1.1.0`) |
| Breaking change to skill behavior or manifest structure | MAJOR (`1.0.0` → `2.0.0`) |

Update the `version` field in both `plugin.json` and the `marketplace.json` entry when you bump a version.

---

## Security Model

| Control | How it is enforced |
|---|---|
| Peer review | All changes to `main` require at least one PR approval in Azure DevOps |
| Branch protection | Direct pushes to `main` are disabled; all changes arrive via PR only |
| Signed commits | Recommended — enable GPG or SSH commit signing via Azure DevOps branch policy |
| No secrets in plugins | Never commit API keys, tokens, or credentials — use environment variables and document them in the plugin description |
| MCP server vetting | Any plugin that references a remote MCP server must document its URL and purpose; the team reviews it during PR |
| Dependency pinning | Skills that invoke tools with version flags should pin to a specific version |

### Configuring Branch Protection in Azure DevOps

1. Navigate to **Project Settings → Repositories → Policies**.
2. Select the `skill-marketplace` repository, then click **Branch Policies** for `main`.
3. Enable the following policies:
   - **Require a minimum number of reviewers** — set to 1 (or 2 for production-critical plugins).
   - **Check for comment resolution** — ensures review notes are addressed before merge.
   - **Limit merge types** — enable Squash merge to keep history linear and readable.
4. Optionally enable **Build validation** if you add a CI pipeline that lints plugin JSON.

### What Never Belongs in This Repository

- API keys, bearer tokens, passwords, or any credentials
- Personal access tokens (PATs)
- Private certificates or key files
- Any file matching `*.env`, `*.key`, `*.pem`, `*.p12`, `*.pfx`

If a plugin needs credentials to function, document the required environment variable names in the plugin description and let each user supply their own values.

---

## Azure Repos Setup (First-Time Push)

If you are setting up this marketplace from scratch in a new Azure DevOps repository:

```bash
# From the cloned or initialized local directory
git init
git add .
git commit -m "Initial marketplace scaffold"

# Add the Azure Repos remote
git remote add origin https://your-org@dev.azure.com/your-org/your-project/_git/skill-marketplace

# Push and set tracking
git push -u origin main
```

To verify the remote is set correctly:

```bash
git remote -v
```

---

## Contributing

1. Create a branch from `main`: `git checkout -b add/my-plugin`
2. Add or update your plugin following the format above.
3. Validate all JSON files with `jq`.
4. Commit with a clear message: `git commit -m "add: my-plugin v1.0.0 — short description"`
5. Push and open a Pull Request in Azure DevOps.
6. Address review comments.
7. A maintainer merges after approval.

### PR Description Template

When opening a PR to add or update a plugin, include:

- **What** — plugin name and version
- **Why** — what problem it solves
- **Skills** — list of skills and what each does
- **MCP servers** (if any) — URL, purpose, and link to the server's documentation
- **Testing** — how you verified the skill behaves correctly

---

## License

MIT — see [LICENSE](LICENSE) for details.

Individual plugins may carry their own license; always check the `license` field in each plugin manifest and in `registry.json`.
