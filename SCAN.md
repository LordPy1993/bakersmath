# BRBNT-scan: STINKBROOD

![BRBNT-scan](scan.svg)

**20 van 26 meetbare criteria gehaald (77%): 🟠 bijna** (±0)

Stand per commit [`4b2f6ab`](https://github.com/LordPy1993/bakersmath/commit/4b2f6ab014dea9adfdd73a022f335c9682deae31) op `main`, gescand 2026-12-18 10:50 UTC. Criteria versie 7.
Vergeleken met de scan van 2026-12-17.

> **Het volledige dashboard:** open [dashboard.html](dashboard.html), kies "Download raw file" en open het bestand. Het werkt ook zonder internet.

## Per laag

| Laag | Score | Oordeel | Niet meegeteld | Groeien met |
|---|---|---|---|---|
| 1 Werkregels | 3/4 (±0) | 🟠 bijna | 1 n.v.t. | `brbnt-project-setup` |
| 2 Geheugen | 1/2 (±0) | 🔴 aandacht nodig | 6 n.v.t. | `brbnt-memory` |
| 3 Plan en besluit | 9/9 (±0) | 🟢 op orde | – | `brbnt-plan` |
| 4 Afdwinging | 0/2 (±0) | 🔴 aandacht nodig | 2 n.v.t., 5 niet te meten | `brbnt-skill-scaffold` |
| 5 Parallel werken | 1/3 (±0) | 🔴 aandacht nodig | 1 n.v.t., 1 niet te meten | `brbnt-parallel-setup` |
| 6 Modelgebruik | 6/6 (±0) | 🟢 op orde | – | `brbnt-plan` |

Score per laag = gehaald ÷ (gehaald + niet gehaald). Alles gehaald is groen, vanaf 75% amber, daaronder rood.

## Nu van jou gevraagd

Niets: er staat geen besluit of vrijgave open.

## Signalen

Geen signalen.

## Criteria

### Laag 1 · Werkregels: 3/4, bijna

| | # | Criterium | Bewijs |
|---|---|---|---|
| ✅ gehaald | 1.1 | CLAUDE.md staat in de root | CLAUDE.md, 70 regels |
| ✅ gehaald | 1.2 | Sectie "Plan en besluit" met de markering op de huidige versie (v1) | Markering brbnt-plan-regel: v1 gevonden |
| ✅ gehaald | 1.3 | Vereisten V1 tot en met V5 zijn aanwezig | V1 tot en met V5 aanwezig |
| ❌ niet gehaald | 1.4 | Minstens één regel wordt aantoonbaar afgedwongen | Geen van de 17 regels noemt een test, hook of check die bestaat |
| ➖ n.v.t. | 1.5 | Elke bewaking die CLAUDE.md noemt, bestaat ook | CLAUDE.md noemt geen bewaking |

### Laag 2 · Geheugen: 1/2, aandacht nodig

| | # | Criterium | Bewijs |
|---|---|---|---|
| ✅ gehaald | 2.1 | memory/MEMORY.md staat in de repo | memory/MEMORY.md is gecommit |
| ➖ n.v.t. | 2.2 | Index en map sluiten op elkaar, in beide richtingen | Nog geen memories |
| ➖ n.v.t. | 2.3 | Elke memory heeft name, description en een geldig type | Nog geen memories |
| ➖ n.v.t. | 2.4 | Geen kapotte [[links]] | Nog geen memories |
| ➖ n.v.t. | 2.5 | Elke feedback-memory heeft Why én How to apply | Geen feedback-memories |
| ➖ n.v.t. | 2.6 | Elke project-memory heeft een Why | Geen project-memories |
| ➖ n.v.t. | 2.7 | Elke memory noemt een datum als herkomst (user-memory uitgezonderd) | Nog geen memories |
| ❌ niet gehaald | 2.8 | Het geheugen leeft: iets gewijzigd in de laatste 30 dagen | Het archief in de repo is leeg |

### Laag 3 · Plan en besluit: 9/9, op orde

| | # | Criterium | Bewijs |
|---|---|---|---|
| ✅ gehaald | 3.1 | Docs-map met plan-beslis-index.md | docs/plan-beslis-index.md |
| ✅ gehaald | 3.2 | Minstens één plan in het standaardformaat (plan + beslisdocument) | 2 plan(nen) |
| ✅ gehaald | 3.3 | De index en de statussen kloppen met wat sync berekent | sync (droogloop): niets aan te passen |
| ✅ gehaald | 3.4 | Elk genomen besluit heeft wie, wanneer en via wat | Alle 7 besluiten volledig vastgelegd |
| ✅ gehaald | 3.5 | Elke vrijgave heeft een naam, een tijdstip en een planversie | Alle 5 vrijgaven volledig |
| ✅ gehaald | 3.6 | Elke gebouwde fase haalt de toets-poort (plan.mjs toets) | 1 van 1 gebouwde fasen getoetst per criterium |
| ✅ gehaald | 3.7 | De planversie in de kop is de hoogste versie uit het wijzigingslog | Kop en wijzigingslog gelijk |
| ✅ gehaald | 3.8 | Commits voor planwerk dragen de fase-prefix uit het plan (F2: of CMS-F2:) | 5 commit(s) met een fase-prefix |
| ✅ gehaald | 3.9 | Niets wacht langer dan 7 dagen op de beslisser | Er wacht niets op de beslisser |

### Laag 4 · Afdwinging: 0/2, aandacht nodig

| | # | Criterium | Bewijs |
|---|---|---|---|
| ❌ niet gehaald | 4.1 | Er is een testsuite en die draait in CI | Geen testbestanden |
| ❔ niet te meten | 4.2 | De laatste run na een push op de hoofdtak is geslaagd | Geen afgeronde run na een push op main |
| ❔ niet te meten | 4.3 | Minstens 90% van de laatste 30 runs na een push op de hoofdtak slaagt bij de eerste poging (geannuleerd telt niet) | Geen afgeronde runs na een push op main |
| ➖ n.v.t. | 4.4 | Elk testbestand in de repo draait in CI | Geen testbestanden |
| ❌ niet gehaald | 4.5 | Minstens één bewakingstest (architectuur of drift) | Geen test met drift, parity, architectuur of conformance in de naam |
| ❔ niet te meten | 4.6 | Direct naar de hoofdtak pushen wordt tegengehouden | Geen pre-push-hook; branch protection bij GitHub wordt niet uitgelezen |
| ➖ n.v.t. | 4.7 | Uitrollen gebeurt alleen na een groene test | Geen uitroljob in CI |
| ❔ niet te meten | 4.8 | Alle skills die CLAUDE.md noemt, zijn beschikbaar | In CI zijn de skills van de ontwikkelaar niet te zien |
| ❔ niet te meten | 4.9 | Elke rode periode op de hoofdtak duurt korter dan 24 uur, ook een die nog loopt | Geen afgeronde runs na een push op main |

### Laag 5 · Parallel werken: 1/3, aandacht nodig

| | # | Criterium | Bewijs |
|---|---|---|---|
| ❌ niet gehaald | 5.1 | Er is een poortafspraak (addendum-parallel-ontwikkeling.md) | Geen addendum-parallel-ontwikkeling.md |
| ❌ niet gehaald | 5.2 | De laatste 50 commits op de hoofdtak kwamen via een pull request, of CLAUDE.md legt vast dat direct op de hoofdtak mag | 0 van 50 via een PR, en CLAUDE.md legt niet vast dat direct op main mag |
| ❔ niet te meten | 5.3 | Geen verweesde worktrees (zonder tak, of langer dan 14 dagen stil) | Worktrees staan op de machines van de ontwikkelaars; CI ziet ze niet |
| ✅ gehaald | 5.4 | Geen remote takken meer van al gemergde PR's | Geen achtergebleven takken |
| ➖ n.v.t. | 5.5 | De dev-poorten volgen de poortformule | Geen addendum, dus geen formule om aan te toetsen |

### Laag 6 · Modelgebruik: 6/6, op orde

| | # | Criterium | Bewijs |
|---|---|---|---|
| ✅ gehaald | 6.1 | Elke gebouwde fase heeft een uitvoeringsrij | 1 van 1 |
| ✅ gehaald | 6.2 | Niets geschat: elke meetwaarde is gemeten of staat als "onbekend" | 1 rijen, alle gemeten of "onbekend" |
| ✅ gehaald | 6.3 | Elke fase heeft een gepland model en effort | 5 fasen gepland |
| ✅ gehaald | 6.4 | Elke afwijking tussen gepland en gemeten effort staat in punt 12 | 1 afwijking(en), alle vastgelegd |
| ✅ gehaald | 6.5 | Fasen zijn behapbaar: geen enkele groter dan L | 5 fasen, grootste M |
| ✅ gehaald | 6.6 | Het onderzoek is apart vastgelegd (plan punt 3, of een onderzoeksdocument) | Alle plannen hebben onderzoek |

---

Gemaakt door de skill `brbnt-scan`. Dit bestand wordt automatisch vervangen; wijzig het niet met de hand.

*Powered by BRBNT · AI als Engineeringsdiscipline (Lutrea Group B.V.) · brbnt-scan v1.2*
