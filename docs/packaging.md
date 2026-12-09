# Portable packaging and validation

The canonical format is [Agent Plugins 1.0.0](https://agent-plugins.org/specification).
Skills follow the [Agent Skills specification](https://agentskills.io/specification).
These primary references were checked on **2026-10-08**.

## Package and client boundaries

`plugin.json` identifies `emberbsd-development`; its `$schema` declares the
Agent Plugins format version. The package's release version is a separate
field. Each of the nine task skills lives in `skills/<name>/`.
Each directory contains its own `SKILL.md`, references, metadata, and icon.

This repository also supplies optional client metadata:

| Location | Purpose |
| --- | --- |
| `plugin.json` core fields | Portable package identity, release and description |
| `skills/*/SKILL.md` and supporting files | Portable Agent Skills content |
| `plugin.json` → `extensions.com.openai` | OpenAI client presentation |
| `skills/*/agents/openai.yaml` | Codex skill presentation |
| `.agents/plugins/marketplace.json` | Catalog for Codex's marketplace loader |
| `.claude-plugin/marketplace.json` | Catalog for the ZCode and Claude Code marketplace loaders |
| `.claude-plugin/plugin.json` | Plugin manifest for ZCode and Claude Code; exposes `skills/` |
| `.grok-plugin/marketplace.json` | Catalog for the Grok Build marketplace loader; clones the repository URL |
| `assets/emberbsd-logo.png` | Codex plugin icons and the ZCode/Claude Code catalog icon |
| `skills/*/assets/emberbsd-logo.png` | Bundled Codex skill icons, including standalone skill installs |

Client metadata does not define the skill's workflow. A client uses the
extensions it understands. The shared package does not need a second manifest
or copies of skills for each development environment.

The standards define package contents; installation and distribution are
client-managed. Follow the [general loading instructions](../README.md#use-in-your-development-environment)
and the chosen client's documentation. The fixed `skills/` path inside a
plugin is not a universal system-wide installation directory. A compatible
client listing does not establish that this particular package was tested in
that client. Record actual client names, versions and checks separately.

## Add a skill

1. Put the skill in `skills/<name>/SKILL.md` with its required YAML name and
   description. Keep the name aligned with its directory.
2. Keep supporting references, scripts and assets with that skill. References
   must work when the package is installed outside a project checkout.
3. Add client presentation metadata only where useful. Keep the common
   instructions independent of a client's invocation syntax and private tools.
4. Update the README and package version, then run the checks below.

Keep this repository as the canonical editable source.
Install or refresh from these canonical sources. Preserve users' application instructions.
Retain the MIT notice when redistributing the package or a standalone skill.

## Add tools when implemented

A future portable MCP integration belongs in root `mcp.json`, using the
[matching schema](https://agent-plugins.org/schemas/1.0.0/mcp.schema.json).
Document the actual server, transport, installation requirements and checks.
This release has no MCP configuration or server. A manifest does not supply
missing SDK commands, board access or a device runtime.

Client-specific app mappings or tool behavior belong in the relevant client
adapter. Keep credentials out of the package. Adding a skill does not authorize
unrelated device operations.

## Checks and evidence

Run `ruby scripts/check-package.rb` from the repository root. It checks this
package's identity, JSON catalog, skill metadata, icon assets and bundled
references using Ruby's standard library. It checks all bundled Markdown links
inside each owning skill, including deep references, and enforces the prose limits
in [the authoring rules](skill-writing.md). Run `ruby scripts/test-check-package.rb`
for negative fixtures and parser regressions. It is a consistency check, not a full implementation
of either specification's validator.

When Codex is available, also run `ruby scripts/check-package.rb --codex` and
record `codex --version`. This uses a temporary profile and command-line
marketplace configuration, so an installed release cannot mask the candidate.
It also checks native plugin and skill icon paths through an isolated app-server
`plugin/read` request. It does not register or install the package in saved settings
or prove desktop icon rendering.
When Grok Build is available, also run `ruby scripts/check-package.rb --grok`
and record `grok --version`. It uses a temporary `GROK_HOME` and a local copy
of the Grok catalog that clones this checkout. Commit the candidate first.
Grok installs the committed `HEAD`, not uncommitted files. The check compares
the installed version and the skills that `grok inspect --json` loads.
The [Codex guide](codex.md) describes that adapter. Record equivalent evidence
before claiming another client's installation or behavior has been tested.

Select the narrow skill directly from its description. Use the repository selector only when ownership is unclear. Install one complete skill directory in isolation
and verify that its links, metadata, and icon remain usable.

After installing in a test environment, exercise the [behavioral scenarios](../tests/scenarios.md).
Run `python3 -B skills/emberbsd-prebuild-sdk/tests/test_launcher.py` for launcher transport checks.
Package discovery and launcher fixtures do not prove that an assistant satisfies the scenarios.
Git history keeps earlier check results; this document describes only current checks.

Maintain the reusable rules in the skill's bundled
[maintenance reference](../skills/emberbsd-maintain-skills/references/skill-changes.md).
Update commands and compatibility cases when a verified change invalidates them.
Do not copy machine-local build logs, private network addresses or credentials
into published examples or prompts.
