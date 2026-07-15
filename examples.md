# Examples

## Example 1: Company + framework subset

**User:** vendor-tech-revenue  
Company: xFusion (via Huawei/ZTE context as needed)  
Framework this run:
- Hardware > Infrastructure > Server
- Hardware > Infrastructure > Storage  
Years: 2022–2024

**Agent:** Research filings → map only Server and Storage → TSV with Group/Category/Technology from framework → FX + sources.

**Sample TSV:**
```
Year	Half Year	Vendor	Vendor Technology	Technology Group	Technology Category	Technology	Revenue CNY$M	Revenue USD$M
2023	H1	xFusion	xFusion Server	Hardware	Infrastructure	Server	10292.48	1513.82
2023	H1	xFusion	xFusion Storage	Hardware	Infrastructure	Storage	3200.00	470.50
```

## Example 2: Broader company framework

**User:** ZTE, use this framework for this company:
- Hardware > Devices > Mobile Phone
- Hardware > Infrastructure > Network Equipment
- Hardware > Infrastructure > Server
- IT Services > Support Services > Support Services
- Software > System Infrastructure Software > System Infrastructure Software

**Agent:** Map only those five leaves; do not invent other nodes.

## Example 3: Excel paste

Copy the fenced TSV → paste into Excel A1 → each field lands in its own column.
