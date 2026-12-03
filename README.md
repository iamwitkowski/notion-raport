# notion-raport

A skill for Claude Code and other tools that support the Agent Skills format. It creates or updates structured project documentation in Notion: deployment reports, project notes, audits, specifications, and a task database with a Kanban view.

## Features

- Inspects a project repository without guessing its status.
- Collects information about the technology stack, environments, repository, and project progress.
- Creates or updates a Notion project page.
- Creates a deployment report subpage.
- Migrates selected specifications and audits.
- Tracks tasks in a Notion database rather than scattered subpages.
- Organizes Kanban and table views when the connected Notion integration supports the required operations.
- Avoids copying passwords, tokens, and secrets into Notion.

## Requirements

1. **Claude Code** or another agent environment that supports skills using `SKILL.md`.
2. **Access to the project repository**, either locally or in the environment where the agent runs.
3. **A Notion integration** configured in the agent environment, for example through Notion MCP.
4. The integration must expose the Notion operations needed to search and edit pages. Database creation, view creation, and block reordering depend on the capabilities of the specific integration.

> This skill does not connect to Notion by itself and does not provide workspace access. It instructs the agent how to use the tools you configure separately.

## Installation in Claude Code

### Install globally

```bash
git clone https://github.com/<OWNER>/notion-raport.git ~/.claude/skills/notion-raport
```

Replace `<OWNER>` with the GitHub account or organization that owns the repository.

The skill will be available across the user's projects as:

```text
/notion-raport
```

### Install in a single project

From the root of the project repository:

```bash
mkdir -p .claude/skills
git clone https://github.com/<OWNER>/notion-raport.git .claude/skills/notion-raport
```

The skill will be available in that project. You can commit `.claude/skills/` to the project repository if you want to share it with your team.

### Update

For a global installation:

```bash
git -C ~/.claude/skills/notion-raport pull
```

For a project-level installation:

```bash
git -C .claude/skills/notion-raport pull
```

## Usage

Examples:

```text
/notion-raport LBS
/notion-raport Awaystands
/notion-raport WPKeep without passwords, include the SEO audit
/notion-raport Store XYZ include the product migration and ERP integration status
```

If no parent page is specified, the skill searches Notion for a page named `Projekty` by default. You can specify a different parent page in the command:

```text
/notion-raport LBS place it under the Clients page
```

If multiple matching pages exist, the agent should ask you to choose rather than guessing.

## Notion setup

Configure the Notion integration according to the documentation for your MCP client or agent environment. Grant it only the permissions needed to work with the target pages and databases.

The skill does not assume a fixed set of Notion tool names. The agent should inspect the tools available in the current session and map their capabilities to the operations described in `SKILL.md`.

If the integration cannot create board views or reorder blocks, the agent must report that limitation. It must not pretend the operation succeeded or replace the task database with a list of pages.

## Security

- Do not put passwords, tokens, API keys, or other secrets in Notion.
- Do not copy `.env` file contents into reports.
- Reports may identify environment variable names and where configuration is stored, but must not include secret values.
- Do not expose customer personal data or database dumps.
- Check the Notion integration's permissions before use.

## Repository structure

```text
notion-raport/
├── SKILL.md
├── README.md
├── LICENSE
└── .gitignore
```

## License

MIT. See `LICENSE` for details.
