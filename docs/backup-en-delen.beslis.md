---
beslis: backup-en-delen
titel: Back-up en delen zonder server
plan: backup-en-delen.plan.md
beslisser: Noud Egberts (eigenaar van de app)
voorgelegd: 2026-12-16 09:42
status: vrijgegeven        # berekend door de skill, nooit met de hand gezet
---

> Legenda: ✅ akkoord of klaar · ✏️ akkoord, maar anders · ⏳ nog niet beoordeeld · 🔨 wordt gebouwd · ▶ vrijgegeven, nog niet gestart · ○ nog niet vrijgegeven · ⚠ vrijgave vervallen door planwijziging

# Beslisdocument: Back-up en delen zonder server

> **Nu van jou gevraagd:** niets. F0 tot en met F2 mogen worden gebouwd.
> **Later nodig:** niets.

Je logboek staat nu alleen op je telefoon; met een back-upbestand raak je het niet meer kwijt bij een nieuwe telefoon. Daarnaast kun je een bak met foto en recept delen, en opent de ander het recept met één tik in zijn eigen app. Er komt geen server bij. Het werk is verdeeld in drie fasen.

## Vrijgave per fase
Een fase mag pas starten als de vrijgave er staat én alle besluiten waar de fase op leunt zijn genomen. Een vrijgave blijft geldig zolang het plan voor die fase en die besluiten niet is gewijzigd; het plan houdt dat bij in het wijzigingslog.

| Fase | Wat wordt gebouwd | Vrijgave | Door, wanneer | Leunt op | Gebouwd |
|---|---|---|---|---|---|
| F0 | Back-up maken en terugzetten in het Logboek | ✅ ja, op planversie 1 | Noud Egberts · 2026-12-16 22:59 | B1, B2 | - |
| F1 | Knop Delen bij elke bak (foto, recept, link) | ✅ ja, op planversie 1 | Noud Egberts · 2026-12-16 22:59 | B3, B4 | - |
| F2 | Een gedeelde link opent het recept in de app | ✅ ja, op planversie 1 | Noud Egberts · 2026-12-16 22:59 | B4 | - |

Letterlijk akkoord (F0 tot en met F2, via chat): "Akkoord, bouw F0 tot en met F2 op planversie 1"

## Overzicht besluiten
| | # | Onderwerp | Besluit | Nodig vóór |
|---|---|---|---|---|
| ✅ | B1 | Wat zit er in de back-up | Ons voorstel | F0 |
| ✅ | B2 | Wat doet terugzetten met wat er al staat | Ons voorstel | F0 |
| ✅ | B3 | Wat ziet een ander als je deelt | Ons voorstel | F1 |
| ✅ | B4 | Een link die het recept in de app opent | Ons voorstel | F1 |

## Besluiten

### ✅ B1 · Wat zit er in de back-up
**Je beslist:** of de foto's mee in het back-upbestand gaan.

| | Ons voorstel | Alternatief |
|---|---|---|
| **Wat** | Alles in één bestand: bakken, notities, foto's en feedback | Alles behalve de foto's |
| **Voordeel** | Bij een nieuwe telefoon is echt alles terug | Klein bestand, snel gemaakt |
| **Nadeel** | Het bestand wordt groot (met 50 foto's grofweg 10 tot 25 MB) | De foto's ben je kwijt |

**Jouw keuze**
- [x] Akkoord met ons voorstel
- [ ] Anders:
- [ ] Vervalt

**Besloten door** Noud Egberts · **op** 2026-12-16 09:43 · **via** chat · **over** ons voorstel, planversie 1 (letterlijk: "Ja, met foto's (aanbevolen)")

Meer uitleg: plan, punt 6, B1

### ✅ B2 · Wat doet terugzetten met wat er al staat
**Je beslist:** wat er gebeurt als je een back-up terugzet terwijl er al bakken in je logboek staan.

| | Ons voorstel | Alternatief |
|---|---|---|
| **Wat** | Samenvoegen: alleen bakken die er nog niet zijn worden toegevoegd | Alles vervangen door de back-up |
| **Voordeel** | Je verliest nooit iets; twee keer terugzetten geeft geen dubbele bakken | Het logboek is precies gelijk aan de back-up |
| **Nadeel** | Een bak die je na de back-up hebt verwijderd, komt terug | Bakken van na de back-up zijn weg |

**Jouw keuze**
- [x] Akkoord met ons voorstel
- [ ] Anders:
- [ ] Vervalt

**Besloten door** Noud Egberts · **op** 2026-12-16 09:43 · **via** chat · **over** ons voorstel, planversie 1 (letterlijk: "Ja, samenvoegen (aanbevolen)")

Meer uitleg: plan, punt 6, B2

### ✅ B3 · Wat ziet een ander als je deelt
**Je beslist:** of je notities meegaan als je een bak deelt.

| | Ons voorstel | Alternatief |
|---|---|---|
| **Wat** | Foto, naam, soort brood, het recept en de link; geen notities | Hetzelfde, plus je notities |
| **Voordeel** | Je notities blijven van jou | De ander leert van wat jij merkte |
| **Nadeel** | De ander ziet niet hoe de bak ging | Persoonlijke of rommelige notities gaan mee |

**Jouw keuze**
- [x] Akkoord met ons voorstel
- [ ] Anders:
- [ ] Vervalt

**Besloten door** Noud Egberts · **op** 2026-12-16 09:43 · **via** chat · **over** ons voorstel, planversie 1 (letterlijk: "Ja, zonder notities (aanbevolen)")

Meer uitleg: plan, punt 6, B3

### ✅ B4 · Een link die het recept in de app opent
**Je beslist:** of het gedeelde bericht een link krijgt waarmee de ander het recept in de app opent.

| | Ons voorstel | Alternatief |
|---|---|---|
| **Wat** | Ja: de link vult na een bevestiging de rekenmodule in; er wordt niets opgeslagen | Geen link, alleen tekst |
| **Voordeel** | De ander hoeft niets over te typen; het recept gaat niet langs een server | Eenvoudiger, minder te bouwen (F2 vervalt) |
| **Nadeel** | Op een iPhone opent de link in Safari, niet in de app op het beginscherm | De ander moet alles zelf invullen |

**Jouw keuze**
- [x] Akkoord met ons voorstel
- [ ] Anders:
- [ ] Vervalt

**Besloten door** Noud Egberts · **op** 2026-12-16 09:43 · **via** chat · **over** ons voorstel, planversie 1 (letterlijk: "Ja, met link (aanbevolen)")

Meer uitleg: plan, punt 6, B4

## Historie
Alleen aanvullen, nooit herschrijven. De technische uitvoeringsdetails staan in het plan, punt 11.

| Datum en tijd | Wat | Door |
|---|---|---|
| 2026-12-16 09:39 | Noud kiest route A uit de app-review: "Back-up en delen (A)" | Noud Egberts |
| 2026-12-16 09:41 | Plan opgesteld (versie 1) | Claude Code (claude-opus-5-5) |
| 2026-12-16 09:42 | Plan en beslisdocument voorgelegd aan Noud | Claude Code (claude-opus-5-5) |
| 2026-12-16 09:43 | B1 tot en met B4 besloten: ons voorstel, via keuzeknoppen in de chat | Noud Egberts |
| 2026-12-16 22:59 | Noud Egberts bevestigd als beslisser, via chat ("Ja, ik ben Noud") | Noud Egberts |
| 2026-12-16 22:59 | Vrijgave F0 tot en met F2 op planversie 1, via chat | Noud Egberts |

*Powered by BRBNT · AI als Engineeringsdiscipline (Lutrea Group B.V.) · brbnt-plan v1.2*
