# STINKBROOD: Project Root

## Project Overview
STINKBROOD is een telefoon-app (PWA, getest voor een Samsung Galaxy A54) voor Noud: berekent de hoeveelheden voor een zuurdesembrood in bakkerspercentages, met een logboek van gebruikte hoeveelheden en een foto per gebakken brood.

## Repository Structure
```
/
├── index.html               # De hele app: rekenen (calculate()), logboek, opslag (IndexedDB)
├── sw.js                    # Service worker: offline gebruik
├── manifest.webmanifest     # Installeerbaar op het startscherm
├── icons/                   # App-icoon 192 en 512 px (het woord STINKBROOD, geen logo-afbeelding)
├── media/                   # De twee GIF's (starter en brood)
├── docs/                    # Plannen en beslisdocumenten (zie "Plan en besluit")
└── CLAUDE.md                # Dit bestand
```

## Tech Stack
| Laag | Technologie |
|---|---|
| Frontend | Vanilla HTML/CSS/JS in één bestand, geen build |
| Backend | Geen |
| Data | IndexedDB in de browser van de telefoon (ook foto's) |
| Database | Geen |
| CI/CD | {{nog niet bepaald}} |
| Hosting | {{nog niet bepaald: GitHub Pages is de voorgestelde optie, zie docs/beslisdocument_app-aanpak.md}} |

## Architectuur
- Alle rekenlogica staat in `calculate()` in `index.html`; percentages zijn altijd bakkerspercentages (t.o.v. het totale meel, inclusief het meel in de starter).
- Gegevens leven alleen op de telefoon; er is geen server en geen back-up.
- Wijzig je de app-bestanden, verhoog dan de `CACHE`-naam in `sw.js`, anders blijft de telefoon de oude versie tonen.

---

## Git-regels
- Commit-berichten in het Nederlands; direct op `main` is toegestaan (één persoon, klein project).
- Remote: https://github.com/LordPy1993/bakersmath (persoonlijk GitHub-account).
- Nooit `--force` zonder expliciete toestemming.

## Testing Strategy
Er zijn nog geen geautomatiseerde tests. De formules in `calculate()` worden handmatig gecontroleerd (voorbeeld: 500 g meel, 75 % hydratatie, 20 % starter, 30 % volkoren, 2 % zout geeft 885 g deeg).

---

## Gedragsregels
- Vraag door bij twijfel; nooit aannames doen over intentie of scope.
- Leg na elke wijziging kort uit wat en waarom.
- Werk in stappen: één logische eenheid per keer, niet alles ineens.
- Vraag altijd bevestiging vóór destructieve acties.

## Plan en besluit
<!-- brbnt-plan-regel: v1 -->
- Bij een nieuwe functie, een wijziging die uit meer dan één fase bestaat, een schema- of architectuurwijziging, of wanneer de gebruiker erom vraagt: stel eerst een plan en een beslisdocument op met de skill `brbnt-plan`, ook wanneer je in plan mode werkt. Bij een kleine, afgebakende fix is dat niet nodig.
- Bouw nooit voordat de beslisser akkoord heeft gegeven voor die fase in het beslisdocument. Ontbreekt het akkoord, of is het niet expliciet genoeg, dan stel je voor om het eerst op te halen in plaats van te beginnen.
- Plannen en beslisdocumenten staan in `docs/` als `<naam>.plan.md` en `<naam>.beslis.md`. Zoek eerst in `plan-beslis-index.md`, lees dan het beslisdocument, en open het plan alleen als je techniek nodig hebt.
- Commit-berichten voor planwerk beginnen met de fase-prefix uit het plan, bijvoorbeeld `F2:`.

## Scope-grenzen
Alles zit in één app; er zijn geen aparte lagen of sub-CLAUDE.md's.

## Conventies die worden afgedwongen (niet alleen gedocumenteerd)
Afgedwongen:
- Geen.

Nog niet afgedwongen, wel afgesproken:
- Zout is 2 % van het totale meel en het totaalgewicht is meel + water + zout: alleen een afspraak, nog niet getest.
- Heeft een stap in een stappenplan (op Rekenen) een bijbehorende kaart in Tips, dan staat achter die stap altijd een link "Uitleg bij Tips (onderwerp)" naar die kaart (afspraak van Noud, 2026-12-15). Nieuwe Tips-kaart of nieuwe stap: controleer de koppeling.

*Powered by BRBNT · AI als Engineeringsdiscipline (Lutrea Group B.V.) · brbnt-project-setup v1.2*
