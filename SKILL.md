---
name: vendor-tech-revenue
description: Given a company name and a technology taxonomy framework, research public filings/financial reports, map disclosed revenue into the user's framework nodes by half-year, and output Excel-pasteable TSV (Year, Half Year, Vendor, Vendor Technology, Technology Group, Technology Category, Technology, Revenue CNY$M, Revenue USD$M) with sources and live FX. Use when the user mentions vendor-tech-revenue, vendor revenue mapping, company tech revenue to framework, or asks to map a vendor like ZTE/Huawei into Hardware/Devices/Server-style taxonomy rows for Excel.
---

# Vendor Tech Revenue Mapping

## When to apply

Apply immediately when the user:
- Mentions this skill by name (`vendor-tech-revenue`)
- Gives a **company name + domain framework** and wants half-year revenue mapped into that framework
- Asks for Excel-ready rows in the schema below

## Core flow (strict)

1. User provides **company name** + **domain framework** (which nodes to fill for this company)
2. Research that company's public financials and disclosures
3. Map revenue into the user's framework labels (do not invent new taxonomy nodes)
4. Output **Excel TSV only** in the fixed column order — no separate "split into HW/SW/Services" research step; those columns come from the framework itself

## Required inputs

Ask only for what's missing:

1. **Vendor / company name**
2. **Framework for this company** — which Technology Group / Category / Technology rows to produce (subset or full tree)
3. **Time range** — default: last 3–5 years, both H1 and H2 when available
4. Optional: FX preference, parent vs brand entity, Vendor Technology naming

If the user only names a leaf (e.g. "Server"), infer parent Group/Category from the default taxonomy below and state the assumption.

## Default taxonomy (reference)

User may pass a company-specific subset. Use **exact** labels from the user when given. Default hierarchy:

```
Technology Group
└── Technology Category
    └── Technology

Hardware
├── Devices
│   ├── Mobile Phone
│   ├── Personal Computing Device
│   ├── Wearable Device
│   └── Peripheral
├── Infrastructure
│   ├── Server
│   ├── Storage
│   ├── Network Equipment
│   └── Security Hardware
└── IaaS
    └── IaaS

IT Services
├── Managed Services
│   └── Managed Services
├── Project Oriented
│   └── Project Oriented
└── Support Services
    └── Support Services

Software
├── Application Development & Deployment
│   └── Application Development & Deployment
├── Applications
│   └── Applications
└── System Infrastructure Software
    └── System Infrastructure Software
```

When Category has no deeper product split in the user's framework, set **Technology** = Category name (as above for IaaS / IT Services / Software leaves).

Example mapped row:
`Technology Group=Hardware`, `Technology Category=Infrastructure`, `Technology=Server`

## Output schema (strict)

Column order:

Year | Half Year | Vendor | Vendor Technology | Technology Group | Technology Category | Technology | Revenue CNY$M | Revenue USD$M

Rules:
- **Half Year**: `H1` or `H2` only
- **Vendor**: brand/entity for the row
- **Vendor Technology**: vendor's product/line name (e.g. `xFusion Server`)
- **Technology Group / Category / Technology**: **only** labels from the user's framework (or the default taxonomy if they pointed at a known node)
- **Revenue**: millions, 2 decimal places

Example:
```
2023	H1	xFusion	xFusion Server	Hardware	Infrastructure	Server	10292.48	1513.82
```

## Delivery format (Excel-first)

Primary output: **TSV** (tab-separated, with header) for paste into Excel at A1.

```
Year	Half Year	Vendor	Vendor Technology	Technology Group	Technology Category	Technology	Revenue CNY$M	Revenue USD$M
2023	H1	xFusion	xFusion Server	Hardware	Infrastructure	Server	10292.48	1513.82
```

After the TSV, briefly include:
1. FX rate, timestamp, source URL
2. Source & method notes per figure
3. Gaps / confidence

Do not make the user re-type cells.

## Workflow

```
Progress:
- [ ] 1. Lock company + framework nodes + years/halves
- [ ] 2. Pull official filings / IR disclosures
- [ ] 3. Extract revenue facts relevant to those nodes
- [ ] 4. Map filing segments → framework (Group / Category / Technology)
- [ ] 5. Live FX; emit TSV + sources
```

### 1. Research sources (prefer official)

1. Annual / interim / quarterly reports, 20-F / 6-K, investor decks
2. Exchange filings (SSE, SZSE, HKEX, SEC)
3. Official IR segment notes
4. Secondary sources only to locate primaries — verify against primary

### 2. H1 / H2

- Prefer disclosed half-year figures
- Else `H2 = FY − H1` (`derived_h2`) or `H1/H2` from quarters (`derived_quarters`)
- Always state derivation

### 3. Map filing → user framework

Goal: for each requested framework leaf (Technology under its Category/Group), produce revenue rows by half-year.

Mapping rules:
- Match disclosed segment/product names to the **closest user framework node**
- One row = one framework Technology × Half Year (with its parent Category + Group filled)
- Only output nodes the user asked for (unless they requested the full tree)
- Keep **Vendor Technology** as the company's own naming when known
- Do **not** invent framework labels; do **not** add extra Group/Category values outside the provided framework

If a parent segment covers multiple Technologies (e.g. "computing products" → Server + Storage), allocate with explicit weights and method tags — never present allocation as audited fact.

### 4. Estimation & confidence

| Tag | Meaning |
|-----|---------|
| `reported` | Explicitly disclosed for that scope |
| `derived` | Arithmetic from disclosed figures |
| `allocated` | Split from a parent segment with stated weights |
| `estimated` | Inference (mix, peer, commentary) |

For `allocated` / `estimated`: give formula/ratio + confidence `high` / `medium` / `low`.  
Prefer omitting unsupported rows over fake precision.

### 5. FX

1. Fetch live USD/CNY (spot or PBOC mid) at run time
2. Record rate, time, URL
3. `USD$M = CNY$M / rate` or `CNY$M = USD$M * rate`; round to 2 decimals
4. One consistent spot rate for the whole table unless user asks for period averages

## Response structure

1. One-line summary (company + framework nodes + periods)
2. **TSV** (copy-ready)
3. FX used
4. Compact source/method notes
5. Gaps

## Anti-patterns

- Do not run a separate "must split all revenue into HW/SW/Services" step outside the user's framework
- Do not rename user's framework labels
- Do not ship Markdown-only tables without TSV
- Do not hide estimates as reported
- Do not skip primary source citations when used

## Additional resources

- For usage examples, see [examples.md](examples.md)
