# bonkers

Lightweight productivity plugins and skills for analysts working in software development. Built for Claude Code.

## About

bonkers is a personal Claude Code plugin marketplace. Plugins focus on low-friction workspace organisation, activity tracking, and governance — tools that keep analysts oriented in fast-moving development environments without adding process overhead.

Point Claude Code at this marketplace to install plugins directly into your workspace or user profile.

## Plugins

| Plugin | Description |
| ------ | ----------- |
| [wilma](https://github.com/BBDManus/wilma) | Passive workspace maintenance — file index, worklog capture, activity reporting, and governance review for markdown workspaces |

## Getting started

Add this marketplace to Claude Code:

```bash
cc --add-marketplace https://github.com/BBDManus/bonkers-marketplace
```

Then install a plugin:

```bash
cc --install wilma@bonkers
```

Or enable via `settings.json`:

```json
{
  "enabledPlugins": {
    "wilma@bonkers": true
  }
}
```

## Usage

Each plugin ships with a setup skill. After installing wilma, run:

```text
/wilma-setup
```

The wizard configures paths, frontmatter rules, and worklog tracking for your workspace.

## Project structure

```text
bonkers/
├── .claude-plugin/
│   └── marketplace.json   # Plugin registry — add entries here to publish new plugins
└── README.md
```

To register a new plugin, add an entry to `.claude-plugin/marketplace.json` following the marketplace schema.

## Contributing

This is a personal marketplace. To suggest a plugin or report an issue, open a GitHub issue or contact manus@bbd.co.za.

To add a plugin:

1. Fork the repo
2. Add an entry to `.claude-plugin/marketplace.json`
3. Open a pull request with a description of the plugin and a link to its source

## License

Private — personal use only. Not licensed for redistribution.
