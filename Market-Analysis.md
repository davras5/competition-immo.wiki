# Wettbewerb Cockpit — Market Analysis

> **Product:** SaaS platform for structured evaluation of architectural competitions using sustainability standards  
> **Last updated:** December 2024  
> **Geographic scope:** DACH (primary), EU, US/UK/Nordics

---

## Executive Summary

| Aspect | Finding |
|--------|---------|
| **Market gap** | No existing tool combines competition jury workflows with sustainability framework evaluation |
| **Direct competitors** | 0 — Market is underserved |
| **Adjacent competitors** | ~25+ tools in fragmented categories |
| **Competitive density** | Low — greenfield opportunity |
| **Regulatory tailwind** | Strong — EPBD 2024, EU Taxonomy, Swiss CO₂ Act |
| **USP viability** | High — unique positioning at intersection of two mature markets |

---

## 1. Product Definition

### Core Functionality
- Structured evaluation forms for architectural competition entries
- Multi-framework sustainability assessment (SNBS, DGNB, LEED, WELL, Level(s))
- Quantitative KPIs (m², CHF, kWh/m², kg CO₂/m²) + qualitative expert ratings
- Variant comparison and jury collaboration
- BIM/IFC viewer and model checker
- API integration, SSO support

### Target Users
| Segment | Description |
|---------|-------------|
| Public building authorities | BBL, BImA, cantonal/municipal Hochbauämter |
| Competition organizers | SIA-affiliated bodies, private developers |
| Architecture firms | Competition participants needing compliance tools |
| Real estate developers | Private sector with ESG requirements |

---

## 2. Market Segmentation

### 2.1 By Geography

| Region | Market Maturity | Key Standards | Regulatory Pressure |
|--------|-----------------|---------------|---------------------|
| **Switzerland** | High | SNBS, Minergie, SIA 142/143 | Strong (BöB reform, CO₂ Act) |
| **Germany** | High | DGNB, BNB, RPW 2013 | Strong (federal mandates) |
| **Austria** | Medium | DGNB, klimaaktiv | Medium |
| **EU (other)** | Growing | Level(s), national systems | Increasing (EPBD 2024) |
| **UK** | Medium | BREEAM, RIBA procedures | Medium |
| **Nordics** | High | National systems | Strong |
| **US** | Fragmented | LEED, WELL | Variable by state |

### 2.2 By Customer Type

| Segment | Characteristics | Estimated Size (DACH) |
|---------|-----------------|----------------------|
| **Federal authorities** | Mandatory sustainability standards, formal procurement | ~10 organizations |
| **Cantonal/State authorities** | Variable requirements, high volume | ~40 organizations |
| **Municipal authorities** | Growing requirements, budget-sensitive | ~500+ organizations |
| **Private developers** | ESG-driven, faster adoption cycles | ~1,000+ companies |
| **Architecture firms** | Tool users, not buyers of evaluation platforms | ~5,000+ firms |

### 2.3 By Use Case

| Use Case | Description | Frequency |
|----------|-------------|-----------|
| Open competitions | Public, anonymous, SIA/RPW compliant | High |
| Invited competitions | Pre-selected participants | Medium |
| Study contracts | Parallel mandates, less formal | Medium |
| Internal variant comparison | Developer portfolio decisions | Growing |

---

## 3. Competitive Landscape

### 3.1 Direct Competitors

**Finding: No direct competitor exists.**

No SaaS product combines:
1. Competition jury workflow management
2. Sustainability framework evaluation
3. Multi-entry comparison
4. BIM integration

### 3.2 Near Competitors

| Competitor | Country | Type | What it does | What it lacks |
|------------|---------|------|--------------|---------------|
| **Konkurado/Sekretario** | CH | SaaS | Competition database, workflow management | Sustainability evaluation |
| **[phase eins].** | DE | Consulting | Full competition management incl. sustainability | Self-service software |
| **ARCH-E** | EU | Free tool | Competition process evaluation | Project sustainability assessment |
| **RIBA Competitions** | UK | Consulting | Full competition service | Software platform, sustainability |
| **BAM** | FR | Consulting | Competition organization | Software platform |

### 3.3 Adjacent Competitors — Sustainability Software

| Tool | Country | Strength | Gap |
|------|---------|----------|-----|
| **DGNB System Software** | DE | Official DGNB certification platform | No competition features |
| **SNBS Bewertungstool** | CH | Official SNBS assessment | Single project only, no comparison |
| **One Click LCA** | FI | Market leader in LCA, early design support | No competition workflow |
| **CAALA** | DE | Real-time early-stage LCA, DGNB support | No jury collaboration |
| **Level(s) CAT** | EU | Free EU framework tool | No competition features |

### 3.4 Adjacent Competitors — Competition Platforms

| Platform | Country | Function | Gap |
|----------|---------|----------|-----|
| **competitionline** | DE | Competition listings, results archive | No evaluation tools |
| **wettbewerbe-aktuell** | DE | Competition magazine/database | No evaluation tools |
| **Evalato** | Global | Generic award management | No sustainability frameworks, no BIM |

### 3.5 Competitive Matrix

| Feature | Wettbewerb Cockpit | Konkurado | [phase eins]. | DGNB System | One Click LCA | CAALA |
|---------|-------------------|-----------|---------------|-------------|---------------|-------|
| Competition workflow | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| Jury collaboration | ✓ | ○ | ✓ | ○ | ✗ | ✗ |
| SNBS framework | ✓ | ✗ | ○ | ✗ | ✗ | ✗ |
| DGNB framework | ✓ | ✗ | ○ | ✓ | ✓ | ✓ |
| Multi-framework | ✓ | ✗ | ○ | ✗ | ✓ | ○ |
| Variant comparison | ✓ | ✗ | ✓ | ○ | ✓ | ✓ |
| BIM/IFC viewer | ✓ | ✗ | ○ | ✗ | ✓ | ○ |
| SaaS self-service | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ |
| Qualitative KPIs | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ |

✓ = Yes | ○ = Partial | ✗ = No

---

## 4. Adjacent Market Segment: Early Design Analysis Tools

Tools for environmental and performance analysis during concept/schematic design phases. These tools help architects optimize designs before detailed planning but lack competition-specific workflows.

### 4.1 Overview

Early design analysis tools focus on **rapid feedback loops** during concept development — analyzing sun exposure, energy performance, daylight, wind, and embodied carbon while geometry is still flexible. They serve individual projects, not multi-entry competition evaluation.

### 4.2 Tool Listing

| Tool | Developer | Country | Type | Key Features | Pricing |
|------|-----------|---------|------|--------------|---------|
| **Autodesk Forma** | Autodesk | US/NO | SaaS | AI-powered site analysis, daylight/wind/noise studies, generative design, Revit integration | Part of AEC Collection or standalone subscription |
| **cove.tool** | cove.tool | US | SaaS | ML-driven energy optimization, 30-min analysis vs 150hr manual, LEED/WELL/Passive House support | From $899/year |
| **Sefaira** | Trimble (SketchUp) | UK/US | Plugin | EnergyPlus-based energy simulation, daylighting, HVAC sizing, SketchUp/Revit integration | Subscription with SketchUp |
| **CAALA** | CAALA GmbH | DE | SaaS | Real-time LCA (PLCA®), DGNB/KfW support, SketchUp/Rhino integration, 10x faster than traditional LCA | Quote-based |
| **Ladybug Tools** | Open source | Global | Free plugin | Climate analysis, solar radiation, daylight (Radiance), energy (EnergyPlus), Grasshopper/Dynamo | Free (open source) |
| **Honeybee** | Open source | Global | Free plugin | Advanced energy modeling, thermal comfort, connects to EnergyPlus/Radiance/OpenStudio | Free (open source) |
| **Climate Studio** | Solemma | US | Plugin | Daylight simulation, LEED/WELL daylight credits, Rhino integration | Subscription |
| **Archilyse** | Archilyse AG | CH | SaaS | AI architecture quality analysis, view/noise/daylight scoring, portfolio assessment | Quote-based (note: company inactive as of 2024) |
| **Hive** | ETH Zürich | CH | Free plugin | Building energy systems design, teaching tool, Grasshopper integration | Free (research) |

### 4.3 Key Players — Detail

**Autodesk Forma** (formerly Spacemaker)
- Acquired by Autodesk 2020, integrated with FormIt
- AI-powered site analysis: daylight, wind, noise, solar potential
- Generative design for massing optimization
- Cloud collaboration via Forma Board
- Strong Revit integration for detailed design handoff
- Used by major firms (Cobe, Jacobs, Baker Barrios)

**cove.tool**
- Machine learning energy optimization
- Reduces 150-hour modeling to 30 minutes
- Supports LEED, WELL, Passive House, ASHRAE
- Strong in US market, expanding globally
- Revit/SketchUp plugins

**Ladybug Tools**
- 500,000+ downloads, 3rd most downloaded Grasshopper plugin
- Open-source, community-driven development
- Connects to EnergyPlus, Radiance, OpenFOAM
- Used by leading firms (HOK, Woods Bagot) and universities (MIT, ETH)
- Powerful but requires Rhino/Grasshopper expertise

**CAALA**
- ETH Zürich spinoff, Munich-based
- Real-time LCA during early design (PLCA® methodology)
- DGNB and KfW efficiency standard support
- Targets architects, developers, portfolio managers
- Closest adjacent competitor to Wettbewerb Cockpit in DACH

### 4.4 Relationship to Wettbewerb Cockpit

| Aspect | Early Design Tools | Wettbewerb Cockpit |
|--------|-------------------|-------------------|
| **Use case** | Single project optimization | Multi-entry comparison |
| **User** | Design team (architects, engineers) | Jury / evaluation committee |
| **Timing** | During design development | At submission evaluation |
| **Output** | Design recommendations | Scoring, ranking, documentation |
| **Workflow** | Iterative design feedback | Structured assessment |

**Positioning opportunity:** Wettbewerb Cockpit could integrate outputs from early design tools (e.g., import CAALA LCA results, Forma analyses) as evidence supporting competition entries. This creates an ecosystem play rather than competition.

---

## 5. Adjacent Market Segment: ESG Portfolio Management Tools

Tools for sustainability data management, ESG reporting, and decarbonization planning at portfolio scale. Used by asset managers, REITs, and institutional investors to track and report on building performance.

### 5.1 Overview

ESG portfolio management tools address **operational sustainability** — collecting consumption data, benchmarking against standards (GRESB, CRREM), generating compliance reports (SFDR, EU Taxonomy), and planning renovation roadmaps. They serve existing building portfolios, not competition-phase evaluation.

### 5.2 Tool Listing

| Tool | Developer | HQ | Focus | Key Features | Funding/Scale |
|------|-----------|-----|-------|--------------|---------------|
| **GRESB** | GRESB BV | NL | Benchmark | Global ESG benchmark for real estate, 2,200+ participants, $7T AUM covered | Industry standard |
| **Predium** | Predium GmbH | DE | Portfolio ESG | ESG balance calculation, renovation roadmaps, GRESB/ECORE/DNK reporting, investment calculations | €20M+ raised (Series A 2024) |
| **Deepki** | Deepki | FR | Data intelligence | ESG data platform, 5,000+ data connectors, climate risk analysis, EU presence | €150M+ raised |
| **Measurabl** | Measurabl | US | Data platform | 18B+ sq ft covered, GRESB/SFDR/CDP reporting, Quantum Cloud, global leader | Market leader US |
| **BuildingMinds** | BuildingMinds (Schindler) | DE | Portfolio optimization | AI-driven ESG data management, regulatory compliance, Schindler spinoff | Corporate-backed |
| **Position Green** | Position Green | SE | Reporting | Multi-framework reporting (GRESB, GRI, EU Taxonomy), Nordic strength | Established |
| **Alasco** | Alasco | DE | Cost + ESG | Construction cost management + ESG features, German market | €50M+ raised |
| **Etainabl** | Etainabl | UK | SME-focused | Simplified ESG reporting for smaller portfolios | Growing |
| **Scaler Global** | Scaler | UK | Reporting | GRESB/SFDR/CSRD reporting, audit-ready reports | Growing |
| **EVORA Global** | EVORA | UK | Advisory + software | ESG consulting with software platform | Established |

### 5.3 Key Players — Detail

**GRESB**
- Industry-standard benchmark since 2009
- 2,200+ real estate participants, 800+ infrastructure
- Covers $9 trillion in assets under management
- Annual assessment cycle (April–July)
- Drives market demand for ESG data tools

**Predium** (Munich)
- Founded 2021, Series A €13M (Nov 2024)
- All-in-one ESG platform: data collection, analysis, action planning, reporting
- Strong DACH focus: Deutsche Investment Group, Colliers, Baloise as customers
- Supports GRESB, ECORE, DNK, EU Taxonomy
- Renovation roadmap with investment calculations
- Direct competitor positioning to Deepki in German market

**Deepki** (Paris)
- Founded 2014, €150M+ raised
- Market leader in EU for ESG data intelligence
- 5,000+ automated data connectors
- Acquired Fabriq (UK energy efficiency) in 2022
- Serves major institutional investors

**Measurabl** (San Diego)
- Founded 2013, market leader in US
- 18 billion+ sq ft of real estate covered
- 37% of world's top asset managers
- Next-gen platform "Navigate" with AI-powered Quantum Cloud
- Strong GRESB integration

**BuildingMinds** (Berlin)
- Schindler Group spinoff (2018)
- AI/ML for portfolio optimization
- Focus on regulatory compliance and benchmarking
- Strong in DACH corporate market

### 5.4 Market Dynamics

**Consolidation trend:** The ESG software market is consolidating rapidly:
- Deepki acquired Fabriq (2022)
- Measurabl acquired Hatch Data
- Conservice bought Goby
- IBM acquired Envizi

**Regulatory drivers:**
- SFDR (Sustainable Finance Disclosure Regulation)
- EU Taxonomy reporting requirements
- CSRD (Corporate Sustainability Reporting Directive)
- GRESB as de facto investor requirement

### 5.5 Relationship to Wettbewerb Cockpit

| Aspect | ESG Portfolio Tools | Wettbewerb Cockpit |
|--------|---------------------|-------------------|
| **Lifecycle stage** | Operational buildings | Pre-construction (competition) |
| **Data type** | Actual consumption, emissions | Projected performance |
| **User** | Asset managers, investors | Jury, competition organizers |
| **Purpose** | Compliance, reporting, benchmarking | Evaluation, decision support |
| **Scope** | Portfolio-wide | Single competition |

**Positioning opportunity:** Wettbewerb Cockpit operates upstream of ESG portfolio tools. Competition winners become portfolio assets that later need ESG management. Potential integration: handoff of projected sustainability targets from competition to portfolio management system.

---

## 6. Regulatory Drivers

### 6.1 Key Regulations

| Regulation | Jurisdiction | Effective | Impact |
|------------|--------------|-----------|--------|
| **EPBD 2024 recast** | EU | 2030 (WLC mandatory) | Mandatory whole-life carbon reporting for new buildings |
| **EU Taxonomy** | EU | 2024 | Financial reporting requires sustainability proof |
| **Swiss CO₂ Act** | CH | Jan 2025 | 50% GHG reduction by 2030, net-zero by 2050 |
| **Swiss BöB Reform** | CH | 2021 | Quality over price in public procurement |
| **RPW 2013** | DE | Active | German competition regulations |
| **BNB Standard** | DE | Active | Mandatory for federal buildings |

### 6.2 Public Procurement Requirements

| Authority | Standard | Requirement |
|-----------|----------|-------------|
| BBL (Switzerland) | SNBS | Mandatory for federal buildings |
| BImA (Germany) | BNB | Mandatory for federal buildings |
| Cantons (CH) | SNBS/Minergie | Variable by canton |
| Municipalities (DACH) | Variable | Increasing adoption |

### 6.3 Market Timing

The regulatory environment creates a **window of opportunity**:
- EPBD 2024 forces early-stage carbon assessment → demand for competition-phase tools
- Swiss BöB shifts from price to quality competition → sustainability criteria become differentiators
- EU Taxonomy pressure → developers need documented sustainability proof from project inception

---

## 7. Market Gap Analysis

### 7.1 Unmet Needs

| Need | Current Solution | Gap |
|------|------------------|-----|
| Evaluate competition entries against SNBS | Manual Excel/PDF review | No integrated digital tool |
| Compare sustainability across variants | Side-by-side document review | No structured comparison interface |
| Document jury decisions for compliance | Meeting minutes, manual records | No audit trail system |
| Assess embodied carbon at concept phase | Expert consultants, manual LCA | No competition-specific tool |
| Collaborate as jury on evaluation | Email, shared drives | No purpose-built workflow |

### 7.2 Why the Gap Exists

1. **Small market perception** — Competition evaluation seen as niche vs. certification market
2. **Consulting dominance** — [phase eins]., RIBA capture high-value work as services
3. **Free incumbent tools** — DGNB/SNBS tools are free but single-purpose
4. **Recent regulatory shift** — Mandatory early-stage sustainability is new (EPBD 2024)

### 7.3 Addressable Market Indicators

| Metric | Value | Source |
|--------|-------|--------|
| Architectural competitions in CH/year | ~300-400 | Konkurado database |
| Public building projects (DACH) | ~2,000+/year | Estimated |
| DGNB certified projects (global) | 13,000+ | DGNB |
| SNBS certified projects (CH) | 500+ | NNBS |

---

## 8. Unique Selling Proposition (USP)

### 8.1 Primary Differentiator

> **"The only platform connecting jury collaboration with sustainability frameworks at competition phase — where 70-80% of a building's environmental impact is determined."**

### 8.2 USP Breakdown

| USP Element | Competitor Coverage | Defensibility |
|-------------|---------------------|---------------|
| Competition + Sustainability combined | None | High — requires domain expertise in both fields |
| Multi-framework (SNBS + DGNB + LEED + Level(s)) | One Click LCA (partial) | Medium — can be replicated |
| Swiss-specific (SIA 142/143, SNBS, SNARC) | None | High — local expertise barrier |
| Qualitative + Quantitative KPIs combined | None | Medium |
| BIM viewer in competition context | None | Medium |

### 8.3 Competitive Moats

1. **Regulatory alignment** — Deep integration with SIA, SNBS, DGNB standards
2. **Workflow specificity** — Built for jury process, not retrofitted
3. **First mover** — No direct competitor to displace
4. **Public sector relationships** — BBL/cantonal credibility

---

## 9. Pricing Benchmarks

### 9.1 Adjacent Market Pricing

| Product | Model | Price Range |
|---------|-------|-------------|
| One Click LCA | Annual subscription | €3,000–15,000+/year |
| CAALA | SaaS subscription | Quote-based (est. €5,000+/year) |
| Evalato | Per-program | Variable, lower tier |
| DGNB System | Free | Certification fees separate |
| [phase eins]. consulting | Project-based | €10,000–100,000+ |

### 9.2 Suggested Positioning

| Tier | Target | Price Point | Rationale |
|------|--------|-------------|-----------|
| Starter | Small firms, testing | Free / CHF 0 | Market entry, conversion funnel |
| Professional | Single competitions | CHF 490/project | Below consulting cost, above generic tools |
| Enterprise | Authorities, portfolios | CHF 5,000–20,000/year | Replaces partial consulting spend |

---

## 10. Strategic Recommendations

### 10.1 Go-to-Market Priority

| Priority | Segment | Rationale |
|----------|---------|-----------|
| 1 | Swiss federal/cantonal authorities | Mandatory SNBS, known procurement processes |
| 2 | German public building authorities | BNB requirements, large market |
| 3 | Swiss architecture firms | Influencers, potential upsell path |
| 4 | Private developers (DACH) | ESG pressure, faster decisions |

### 10.2 Product Roadmap Priorities

| Feature | Priority | Competitive Impact |
|---------|----------|-------------------|
| Deep SNBS integration | Critical | Swiss market differentiation |
| DGNB framework support | High | German market entry |
| Level(s) alignment | Medium | EU future-proofing |
| SNARC methodology | Medium | Swiss competition-specific |
| API for LCA tool integration | Medium | Ecosystem play vs. One Click LCA |

### 10.3 Risk Factors

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| One Click LCA adds competition features | Medium | Move fast, build workflow depth |
| DGNB/SNBS release free competition tools | Low | Focus on jury workflow, not just assessment |
| Market remains consulting-dominated | Medium | Target efficiency-minded authorities |
| Slow public sector adoption | High | Parallel private sector track |

---

## 11. Conclusion

**Market assessment: Attractive opportunity with validated demand and no direct competition.**

The intersection of architectural competition management and sustainability evaluation represents an underserved market niche with strong regulatory tailwinds. Wettbewerb Cockpit's positioning is unique and defensible, particularly in the Swiss market where SNBS requirements and SIA competition standards create specific needs unmet by generic tools.

**Recommended next steps:**
1. Validate pricing with 3-5 target customers (cantonal Hochbauämter)
2. Prioritize SNBS framework depth over breadth
3. Secure 1-2 pilot projects with federal/cantonal authorities
4. Document case studies for credibility building

---

## References

### Competition & Sustainability Tools
- Konkurado: https://konkurado.ch
- ARCH-E: https://arch-e.eu
- DGNB System: https://www.dgnb.de
- One Click LCA: https://oneclicklca.com
- CAALA: https://caala.de

### Early Design Analysis Tools
- Autodesk Forma: https://www.autodesk.com/products/forma
- cove.tool: https://www.covetool.com
- Sefaira: https://sefaira.com
- Ladybug Tools: https://www.ladybug.tools
- Archilyse: https://www.archilyse.com (inactive)

### ESG Portfolio Management Tools
- GRESB: https://www.gresb.com
- Predium: https://www.predium.de
- Deepki: https://www.deepki.com
- Measurabl: https://www.measurabl.com
- BuildingMinds: https://www.buildingminds.com
- Position Green: https://www.positiongreen.com

### Regulatory Sources
- EPBD 2024: EU Official Journal
- Swiss CO₂ Act: BAFU
- Swiss BöB: Bundesgesetz über das öffentliche Beschaffungswesen
- EU Taxonomy: European Commission

---

*This analysis is based on publicly available information as of December 2024. Market conditions may change.*
