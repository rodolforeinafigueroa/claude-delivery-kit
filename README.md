# claude-delivery-kit

A small [Claude Code](https://code.claude.com) plugin for disciplined, AI-native software delivery: let coding agents move fast, but with clear specs, recorded decisions, and human approval gates where mistakes are expensive.

## Skills

| Skill | Use it when | What it does |
| --- | --- | --- |
| `spec-first` | Building a feature or a non-trivial change | Writes a one-screen spec, stops for approval, then implements in small tested steps with a second gate before anything hard to undo |
| `adr` | A technical decision with trade-offs is made | Records it as a numbered Architecture Decision Record with options, decision and consequences |
| `data-migration` | Moving or backfilling data between stores or schemas | Plan, idempotent batched code, dry run, rehearsal, reconciliation and rollback |

Claude picks a skill automatically when the task matches, or you can call one directly, for example `/delivery-kit:spec-first`.

## Install

```bash
claude plugin marketplace add rodolforeinafigueroa/claude-delivery-kit
claude plugin install delivery-kit@rodolforeina-plugins
```

Or inside a Claude Code session:

```
/plugin marketplace add rodolforeinafigueroa/claude-delivery-kit
/plugin install delivery-kit@rodolforeina-plugins
```

## Why

These come from leading backend teams that use coding agents every day. The pattern that works: the agent drafts, a human approves the direction, the agent executes in small verifiable steps, and nothing irreversible happens without a second look.

## Layout

```
.claude-plugin/marketplace.json
plugins/delivery-kit/
  .claude-plugin/plugin.json
  skills/
    spec-first/SKILL.md
    adr/SKILL.md
    data-migration/SKILL.md
```

## Contributing

Issues and pull requests are welcome. Keep skills short, generic and free of any company-specific details.

## License

MIT
