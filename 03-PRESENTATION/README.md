[Home](../Readme.md) > **03-PRESENTATION**

# 03-PRESENTATION — AMTRON Tech City Pilot & Smart Drainage Deck

This directory contains the stakeholder presentation outline and supporting pilot specification tailored for **AMTRON / Tech City (Azara, Guwahati)** leadership and the **Digital Design & 3D Printing Center of Excellence (3DPCOE)**.

## Documents & Presentation Deliverables in This Folder

| File | Purpose |
|---|---|
| [Smart_Drainage_Guwahati_AMTRON_Pilot.pptx](./Smart_Drainage_Guwahati_AMTRON_Pilot.pptx) | **14-slide Canva-importable `.pptx` deck** (Clean White + Assam Teal/Emerald theme) with embedded maps, PoC hardware photos, AI product/holographic-table renders, lean pilot BOM tables & speaker notes. |
| [Smart_Drainage_Guwahati_AMTRON_Pilot.pdf](./Smart_Drainage_Guwahati_AMTRON_Pilot.pdf) | Rendered **14-slide PDF** ready for instant sharing or presentation. |
| [presentation_outline.md](./presentation_outline.md) | **14-slide Marp-ready Markdown deck** covering all 6 core topics (`01` Problem through `06` Expected Outcomes), plain-language walkthrough, **3D Holographic Table** visualization flow, lean pilot pricing, speaker notes, and Q&A backup slides. |
| [pilot_bom_and_architecture.md](./pilot_bom_and_architecture.md) | Rechecked itemized **Pilot Bill of Materials (BOM)** (Tier 1 Controlled Simulation `₹48,000` & Tier 2 Campus Pilot `₹1,70,000` leveraging the existing **3D Holographic Table**), Tech City Azara setup diagram, pump relay logic, and 3D Lab PETG/ASA enclosure & 3D model specs. |
| `assets/` | Visual assets embedded in the slides (NESAC/GMDA maps, OpenStreetMap Tech City Azara corridor map, Assam urban flood photo, Wikimedia PoC hardware photos, and generated sensor/rig/holographic-table visuals). |

## Importing into Canva (with Installed `canva` Antigravity Plugin)

- **Option 1 (Instant Upload):** Open Canva → **Create a design / Upload** → select [Smart_Drainage_Guwahati_AMTRON_Pilot.pptx](./Smart_Drainage_Guwahati_AMTRON_Pilot.pptx) to edit every slide, table, and image natively in Canva.
- **Option 2 (Canva MCP + Skills in `agy` CLI):** The official `canva` plugin (`canva-sdks/canva-skills` v1.2.0 — 15 skills + Canva MCP server) is installed in Antigravity CLI. Run `/plugin` in `agy` CLI, expand `canva`, and complete Canva OAuth **Sign in** to edit or resize designs directly via Canva MCP.

## How to Render / Export Slides (Marp)

`presentation_outline.md` uses standard `---` slide separators compatible with **Marp** (`@marp-team/marp-cli`) and VS Code *Marp for VS Code*:

```bash
# Export to PDF or PowerPoint (.pptx)
npx @marp-team/marp-cli 03-PRESENTATION/presentation_outline.md --pdf --allow-local-files
npx @marp-team/marp-cli 03-PRESENTATION/presentation_outline.md --pptx --allow-local-files
```

## Related Project Context
- [01-SUMMARY/proposal-20261215-205429.md](../01-SUMMARY/proposal-20261215-205429.md) — Detailed Two-Pillar Proposal (Low-Cost Drain Sensor Mesh + GMC Drainage Asset Digital Twin).
- [02-RESEARCH&STUDY/case_study/notes/idea08-case06-nesac-nerdrr-asdma-guwahati-sentinel1-sar-report-2025.md](../02-RESEARCH&STUDY/case_study/notes/idea08-case06-nesac-nerdrr-asdma-guwahati-sentinel1-sar-report-2025.md) — Official NER-DRR / NESAC May 2025 Guwahati & Azara SAR flood mapping report.
- [02-RESEARCH&STUDY/case_study/notes/idea12-case06-asdma-guwahati-city-disaster-management-plan-and-flood-reports.md](../02-RESEARCH&STUDY/case_study/notes/idea12-case06-asdma-guwahati-city-disaster-management-plan-and-flood-reports.md) — Official ASDMA Guwahati City Disaster Management Plan & DRIMS reports.

---
[Home](../Readme.md) > **03-PRESENTATION**
