# Cross-Border Transfer Check

A checklist that maps cross-border personal data transfers for Malaysian businesses, covering what moves, where, to whom, why, and safeguards.

## What it does

Malaysian businesses routinely move personal data outside the country without noticing: a cloud
CRM hosted abroad, an overseas support team, a group HR system, or a vendor storing backups in
another region. Teams often treat it as a footnote to the contract.

## When to use

**Use when:**
- A tool, vendor, or team outside Malaysia will access or store personal data.
- Someone asks whether data can be sent to an overseas recipient.
- Reviewing a cloud hosting region or an offshore support arrangement.

**Do not use when:**
- The task is general outreach consent. Use `pdpa-outreach-check`.
- The task is reviewing a full processor contract. Use `processor-agreement-checklist`.
- An incident has happened. Use `pdpa-breach-response`.

Trigger phrases: "can we send this data overseas", "our CRM is hosted abroad", "is an overseas
transfer allowed".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/cross-border-transfer-check` | `.claude/skills/cross-border-transfer-check` |
| OpenAI Codex | `~/.agents/skills/cross-border-transfer-check` | `.agents/skills/cross-border-transfer-check` |
| OpenCode | `~/.config/opencode/skills/cross-border-transfer-check` | `.opencode/skills/cross-border-transfer-check` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/cross-border-transfer-check.git ~/.claude/skills/cross-border-transfer-check
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/cross-border-transfer-check.git ~/.agents/skills/cross-border-transfer-check
```

Older Codex builds read `~/.codex/skills/cross-border-transfer-check` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/cross-border-transfer-check.git ~/.config/opencode/skills/cross-border-transfer-check
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: Transfer Summary; Data Classification; Destination and Recipient; Mechanism
and Safeguards; Onward Transfers; Questions for a Qualified Professional; Disclaimer and
Verification; Escalation.

```
Not legal advice. This is an advisory transfer checklist, not a legal opinion.
It does not decide whether the transfer is lawful and does not certify compliance.
Prepared on 2026-12-06. Official pages change and may block automated checks; a human must verify the current requirement and effective date before acting.
Official source: https://www.pdp.gov.my
```

Worked example (fictional): Selera Nusantara Sdn Bhd, a Shah Alam F&B franchisor, stores loyalty
member names, phone numbers, and emails in a cloud CRM hosted outside Malaysia. The checklist
records the transfer, classifies contact data, notes the purpose, marks the mechanism as unclear,
asks whether the vendor uses sub-processors, and lists questions for a lawyer. It does not say
whether the transfer is allowed.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 96.4) on 2026-12-06.

## Regional notes

Malaysia-first: the Personal Data Protection Act and the Personal Data Protection Department
guidance are the reference, at https://www.pdp.gov.my. The skill does not quote thresholds,
conditions, or penalties for transfers. Whether a transfer is permitted is a legal question.
Every output keeps the "Not legal advice" block, the source date, the
official URL, questions for a professional, and an escalation rule. It never declares a transfer
lawful or unlawful.

**Data-handling note:** do not accept client personal data in the prompt. Ask for data categories
and destination details, and redact names, emails, phone numbers, IC numbers, and addresses
before sharing a document.

**Portability notes (SEA):** transfer rules, adequacy lists, and regulators differ by country.
Keep the mapping method; replace the official source and legal questions per market.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
