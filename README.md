# vendor-tech-revenue

A Coze Agent Skill for mapping vendor/company revenue into a technology taxonomy framework.

## What it does

Given a company name and a technology taxonomy framework, this skill:

1. Researches the company's public financials and disclosures (annual reports, filings, IR decks)
2. Maps disclosed revenue into the user's framework nodes by half-year (H1/H2)
3. Outputs Excel-pasteable TSV with columns: Year, Half Year, Vendor, Vendor Technology, Technology Group, Technology Category, Technology, Revenue CNY$M, Revenue USD$M
4. Includes live FX rates, source citations, and confidence tags

## Technology Taxonomy

Default hierarchy (user can provide a subset):

```
Hardware
├── Devices (Mobile Phone, Personal Computing Device, Wearable, Peripheral)
├── Infrastructure (Server, Storage, Network Equipment, Security Hardware)
└── IaaS

IT Services
├── Managed Services
├── Project Oriented
└── Support Services

Software
├── Application Development & Deployment
├── Applications
└── System Infrastructure Software
```

## Usage

This skill runs as a Coze Agent Skill. Trigger it by:
- Mentioning `vendor-tech-revenue` by name
- Providing a company name + domain framework nodes to fill

### Example

```
帮我查找中兴通讯（ZTE）的收入，映射到以下框架节点：
- Hardware > Infrastructure > Server
- Hardware > Infrastructure > Network Equipment
- Software > System Infrastructure Software
```

## Output Format

Tab-separated values (TSV) ready for direct paste into Excel:

```
Year	Half Year	Vendor	Vendor Technology	Technology Group	Technology Category	Technology	Revenue CNY$M	Revenue USD$M
2023	H1	ZTE	ZTE Server	Hardware	Infrastructure	Server	10292.48	1513.82
```

## Confidence Tags

| Tag | Meaning |
|-----|---------|
| `reported` | Explicitly disclosed for that scope |
| `derived` | Arithmetic from disclosed figures |
| `allocated` | Split from a parent segment with stated weights |
| `estimated` | Inference (mix, peer, commentary) |

## File Structure

```
├── SKILL.md       # Skill definition and execution rules
├── examples.md    # Usage examples
└── README.md      # This file
```

## Installation

### On Coze Platform

1. Go to Coze → My Skills → Import
2. Upload this folder as a `.zip` or point to the GitHub repo
3. The skill will be available to your agents

### Manual

Copy `SKILL.md` and `examples.md` into your agent's skill directory.

## License

MIT
