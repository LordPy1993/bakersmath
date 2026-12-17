---
plan: starter-afstemmen
titel: Starter afstemmen op je eigen starter
versie: 1
status: in-uitvoering        # berekend door de skill, nooit met de hand gezet
voortgang: F0 ✅ · F1 ▶           # berekend door de skill
opgesteld: 2026-12-17
opgesteld_door: Claude Code (claude-opus-5-5), in opdracht van Noud Egberts
beslisser: Noud Egberts (eigenaar van de app)
beslisdocument: starter-afstemmen.beslis.md
basis_commit: 52d4c35
vervangt: -
samenvatting: Op de Starter-tab metingen van je eigen starter invoeren (wat je voerde, temperatuur, gevoed om, piek om); de app leidt daaruit een persoonlijke snelheid af en past de voedingsverhouding en de verwachte piek daarop aan, alleen op die telefoon.
trefwoorden: [starter, voedingsverhouding, piek, kalibratie, afstemmen, feedback, persoonlijk]
---

# Plan: Starter afstemmen op je eigen starter

## 1. In het kort
1. Op de Starter-tab komt een kaart **Mijn starter afstemmen**. Daar vul je na een voeding in wat je voerde (oude starter, meel, water), de keukentemperatuur, hoe laat je voerde en hoe laat de piek ongeveer was.
2. De app vergelijkt dat met zijn eigen schatting en leidt er een persoonlijke snelheid uit af, bijvoorbeeld "jouw starter heeft ongeveer 40 % minder tijd nodig dan de standaard".
3. Met die snelheid past de app de voedingsverhouding en de verwachte piek aan. Je ziet altijd dat de afstemming aan staat, en je kunt haar uitzetten of metingen wissen.
4. Alles blijft op de telefoon waarop je het invult. Iemand anders die de app gebruikt, merkt er niets van; zijn app rekent met de standaard of met zijn eigen metingen.
5. Twee fasen: metingen invoeren en bewaren (F0), en de afstemming toepassen in de berekening (F1).

## 2. Aanleiding en doel
Noud op 2026-12-17: hij voerde 20 g starter met 90 g meel en 90 g water (1 : 4,5 : 4,5) om 23:00, en om 08:15 was de starter al over de piek. De app schat voor 1 : 4,5 : 4,5 een piek na ongeveer 9,6 uur bij 24 °C en 13,5 uur bij 20 °C (`peakHours()` in `index.html`). Zijn starter is dus sneller dan het model. Hij wil de verhoudingen op zijn eigen starter kunnen afstemmen, maar zo dat dit alleen voor hem geldt en niet voor iedereen die de app gebruikt.

Geslaagd als: (1) na één of meer metingen de voorgestelde verhouding en piek op Nouds telefoon beter passen bij zijn starter, (2) een andere telefoon zonder metingen precies hetzelfde rekent als nu, en (3) de afstemming zichtbaar is en uit te zetten.

## 3. Onderzoek en bevindingen
Getoetst tegen `basis_commit` 52d4c35, `index.html`:
- Het piekmodel is `peakHours(R, T) = (5 + 1,3 × (R − 1)) × 2^((24 − T) / 8)`, met R het aantal delen meel per deel oude starter en T de keukentemperatuur. Het is een schatting uit online tabellen (commentaar boven de functie).
- `renderStarter()` rekent omgekeerd: uit de gewenste tijd H en de temperatuur T volgt `R = 1 + (H / f − 5) / 1,3` met `f = 2^((24 − T) / 8)`, begrensd op 1 tot 20 en afgerond op halve stappen. De waterhoeveelheid volgt uit de starterhydratatie (`shyd`) op Rekenen.
- Er is al een feedbackvak onder "Zo voed je hem" (module `starter`) met 👍/👎, een reden en "Werkelijke tijd tot de piek (uur)". Het bewaart de getoonde verhouding als tekst, niet wat de gebruiker werkelijk voerde. Het wordt nergens in een berekening gebruikt.
- Feedback staat in IndexedDB, store `feedback` (sleutel `id`), alleen op de telefoon. Er is geen server en er wordt niets gedeeld (`CLAUDE.md`, Architectuur).
- De back-up uit plan backup-en-delen (F0, commit 0e86ff2) neemt de hele store `feedback` mee; `cleanFb()` bewaart `module`, `actual`, `inputs` en `result` als object. Metingen in die store gaan dus vanzelf mee in de back-up.
- `renderFeedback()` toont elke regel uit de store `feedback` in het Logboek, met 👎 als `rating` niet "goed" is. Metingen in dezelfde store moeten daar dus apart worden behandeld.
- Niet vastgesteld: de keukentemperatuur bij Nouds voeding van 16 op 17 december, en hoe laat de piek werkelijk was (hij zag alleen dat die om 08:15 voorbij was). Zie Open vragen.
- Algemene bakkennis, niet in deze sessie getest: ook de starterhydratatie, het soort meel en de conditie van de starter beïnvloeden de snelheid. Het model rekent daar niet mee; één persoonlijke snelheid vangt die verschillen samen op zolang je je starter steeds ongeveer hetzelfde voedt.

## 4. Niet in scope
- Het piekmodel zelf veranderen voor iedereen (de standaard blijft zoals hij is).
- Metingen delen met anderen of een gemiddelde over gebruikers.
- Afstemmen van de rijstijd van de bulk of de watertemperatuur (kan later op dezelfde manier).
- Herinneringen of meldingen wanneer de piek eraan komt.

## 5. Uitgangspunten
| Uitgangspunt | Herkomst |
|---|---|
| Geen backend, alles in één `index.html`, geen build | `CLAUDE.md`, Tech Stack en Architectuur |
| Gegevens blijven op de telefoon | `CLAUDE.md`, Architectuur |
| Bij elke wijziging aan de app-bestanden de `CACHE`-naam in `sw.js` verhogen | `CLAUDE.md`, Architectuur |
| De afstemming geldt alleen voor de gebruiker van die telefoon, niet voor iedereen | Noud, 2026-12-17 ("ik wil niet dat dit voor iedereen die de app gebruikt geldt") |
| Testen voor een Samsung Galaxy A54 | `CLAUDE.md`, Project Overview |

## 6. Ontwerp en besluiten (technisch)
**Meting (F0).** Nieuwe kaart onder "Zo voed je hem": velden oude starter (g), meel (g), water (g), keukentemperatuur (°C), gevoed om (tijd), piek om (tijd, met de hint "was hij al voorbij toen je keek, schat dan hoe laat de piek ongeveer was"). De velden worden vooraf gevuld met wat er nu op het scherm staat (de berekende hoeveelheden en de temperatuur). Uren tot de piek = piek − gevoed; is dat negatief, dan +24 uur. Controle: hoeveelheden groter dan 0, temperatuur 10 tot 35 °C, 1 tot 48 uur; anders een melding en niets opgeslagen.
Opslag in de bestaande store `feedback` als `{id, date, module: "starter-meting", rating: null, reason: "", actual: <uren>, inputs: {oud, meel, water, temp}, result: {verwacht: <uren volgens model>, factor: <k>}}`. Geen schemawijziging; gaat mee in de back-up. `renderFeedback()` slaat `starter-meting` over in de feedbacklijst en het tellertje; "Kopieer feedback" neemt de metingen wel mee. De kaart toont de metingen (nieuwste eerst) met per meting een wisknop.

**Afstemming (F1).** Per meting `k = werkelijke uren / peakHours(meel / oud, temp)`. De persoonlijke factor `K` volgt uit de metingen (zie B2) en wordt begrensd op 0,4 tot 2,5. `renderStarter()` rekent dan met `f × K` in plaats van `f`, zowel voor de verhouding als voor de verwachte piek. Boven de uitkomst staat "Afgestemd op jouw starter: ongeveer X % minder (of meer) tijd dan de standaard (N metingen)" met een schakelaar "Gebruik mijn afstemming" (stand bewaard in `localStorage`). Zonder metingen of met de schakelaar uit is de berekening exact gelijk aan nu.

**Verdieping per besluit** (de leesbare versie staat in het beslisdocument):

- **B1 Hoe stem je af** (nodig vóór F0). Voorstel: metingen invoeren (wat je voerde, temperatuur, gevoed om, piek om); de app rekent de snelheid zelf uit. Alternatief: een schuif "mijn starter heeft X % minder of meer tijd nodig" die je zelf instelt. Een schuif is minder werk maar je moet zelf raden; de bestaande 👍/👎-feedback is niet bruikbaar omdat die niet bewaart wat je werkelijk voerde.
- **B2 Hoe tellen meerdere metingen** (nodig vóór F1). Voorstel: het gemiddelde van de laatste 5 metingen (meetkundig gemiddelde van `k`, zodat "twee keer zo snel" en "twee keer zo langzaam" elkaar opheffen). Alternatief: alleen de laatste meting (volgt snel een veranderende starter, maar één rare meting telt volledig mee), of alle metingen (stabiel, maar een starter die verandert wordt traag gevolgd).
- **B3 Waar geldt de afstemming** (nodig vóór F0). Voorstel: alleen op de telefoon waarop je meet; de metingen gaan mee in je back-up, zodat je ze op een nieuwe telefoon terugkrijgt, maar niet in een gedeelde bak of recept-link. Alternatief: ook niet in de back-up (dan begin je op een nieuwe telefoon opnieuw).

## 7. Fasering
Een fase mag starten als de vrijgave voor die fase er is én alle besluiten waar de fase op leunt zijn genomen. Een planwijziging raakt alleen de fasen en besluiten die in het wijzigingslog staan; de vrijgave van de overige fasen blijft geldig. Wacht een fase bewust op iets buiten dit plan in plaats van op de beslisser (zoals het einde van een blok of een livegang), zet dan aan het eind van "Hangt af van" `voorwaarde: <wat>`; tot haar vrijgave vraagt die fase niets van de beslisser.

| Fase | Status | Scope | Acceptatie (toetsbaar) | Hangt af van | Omvang | Gepland model en effort | Commit-prefix |
|---|---|---|---|---|---|---|---|
| F0 | ✅ gebouwd | Kaart Mijn starter afstemmen: meting invoeren, bewaren, tonen en wissen | (1) In de lokale browser bewaart een geldige meting een regel met module `starter-meting` en de juiste uren (ook over middernacht: 23:00 tot 07:00 is 8 uur). (2) Een ongeldige meting (0 g, temperatuur 40, 0 uur) geeft een melding en bewaart niets. (3) De meting staat in de lijst op de Starter-tab en is te wissen. (4) Metingen staan niet in de feedbacklijst en het tellertje in het Logboek. (5) Een back-up met een meting zet die meting terug. (6) De berekening op de Starter-tab is ongewijzigd. (7) `CACHE` verhoogd, geen consolefouten. | B1, B3 | S | claude-opus-5-5, medium | `F0:` |
| F1 | ▶ vrijgegeven | De persoonlijke snelheid toepassen op verhouding en piek, met melding en schakelaar | (1) Met de meting 20 g : 90 g : 90 g, 20 °C, 23:00 tot 07:00 toont de Starter-tab een factor van ongeveer 0,59 ("ongeveer 41 % minder tijd dan de standaard") en een kleinere verhouding voor dezelfde gewenste tijd dan zonder meting. (2) Met meerdere metingen volgt de factor de regel uit B2. (3) Schakelaar uit, of geen metingen: verhouding en piek exact gelijk aan nu (vergeleken voor 17, 24 en 30 °C en 4, 8 en 24 uur). (4) De factor blijft binnen 0,4 tot 2,5, ook bij een extreme meting. (5) `CACHE` verhoogd, geen consolefouten. (6) Noud bevestigt dat de afstemming op zijn A54 werkt en dat de uitkomst bij zijn starter past. | F0, B2 | S | claude-opus-5-5, medium | `F1:` |

Werkafspraak: één fase per keer, groene tests vóór de volgende fase, commit-berichten beginnen met de fase-prefix.

## 8. Gevolgen en bronnen voor afgeleide documenten
**Gegevens en privacy.** Nieuw bewaard: per meting de hoeveelheden, temperatuur en uren, op de telefoon zelf. Niets gaat naar een server of naar anderen. De metingen gaan mee in de back-up (als B3 zo besluit) en niet mee bij delen.
**Beveiliging.** Ingevoerde getallen worden gecontroleerd voordat ze worden bewaard of gebruikt; de factor is begrensd. Geen nieuwe invoer van buiten, behalve via een teruggezette back-up, die al door `cleanFb()` gaat.
**Gebruikers en handleiding.** Nieuw op de Starter-tab: de kaart Mijn starter afstemmen, de regel "Afgestemd op jouw starter" en de schakelaar.
**Beheer en configuratie.** n.v.t.: geen nieuwe instellingen of diensten; de stand van de schakelaar staat in `localStorage` op de telefoon.
**Releasenotes (kernpunten).** De Starter-tab leert van je eigen starter: vul na een voeding in wanneer de piek was, en de app past de voedingsverhouding daarop aan. Alleen op jouw telefoon.

## 9. Risico's en terugweg
- Een verkeerd ingevulde meting trekt de afstemming scheef. Terugweg: meting wissen; B2 dempt één uitschieter; de factor is begrensd.
- Een starter die verandert (andere bloem, koelkast) maakt oude metingen minder waar. Terugweg: oude metingen wissen of de schakelaar uitzetten.
- Bij "al over de piek" schat de gebruiker de piek; die schatting is onnauwkeurig. Gevolg: de afstemming is een richting, geen precisie; de tekst blijft zeggen dat je naar de starter moet kijken.
- Elke fase is één commit op `main`; terugdraaien met `git revert` en de `CACHE`-naam verhogen.

## 10. Open vragen
| Vraag | Default als er geen antwoord komt |
|---|---|
| Wat was de keukentemperatuur bij Nouds voeding van 16 op 17 december, en hoe laat schat hij de piek? | Noud vult het zelf in als eerste meting na F0; in de acceptatie van F1 rekenen we met 20 °C en 07:00 als voorbeeld. |
| Moet het bestaande 👍/👎-vak onder "Zo voed je hem" blijven? | Ja, ongewijzigd; het staat los van de metingen. |
| Moet de afstemming ook rekening houden met de starterhydratatie of het soort meel? | Nee; één snelheid per telefoon. |

## 11. Uitvoering
Alleen aanvullen, nooit herschrijven. Alle meetgegevens per fase; het beslisdocument toont alleen dát een fase is uitgevoerd.

| Fase | Start | Einde | Opdracht van | Uitgevoerd door | Effort | Tokens invoer / uitvoer | Commits | Bron |
|---|---|---|---|---|---|---|---|---|
| F0 | 2026-12-17 09:32 | 2026-12-17 09:34 | Noud Egberts | Claude Code (claude-opus-5-5), sessie 43cd1f5a-b0d4-4a31-9933-60738980e652 | high | 26 / 11.896 | ced017d | transcript (Claude Code 2.1.347) |

Tokens zijn invoer en uitvoer zonder cache. Is een waarde niet te meten, dan staat er "onbekend"; nooit een schatting.

### Toetsing per fase
Vóórdat een fase als gebouwd wordt gemarkeerd, is elk acceptatiecriterium uit punt 7 afzonderlijk getoetst met bewijs: een uitgevoerd commando met zijn uitvoer, of een aanwijsbare plek in een bestand. Alleen aanvullen: een nieuwe toetsing voegt rijen met een nieuw tijdstip toe, en alleen de laatste toetsing van een fase telt. Oordeel: gehaald, niet gehaald of niet toetsbaar.

| Fase | Tijdstip | Criterium | Controle en uitkomst | Oordeel |
|---|---|---|---|---|
| F0 | 2026-12-17 09:34 | (1) Een geldige meting bewaart een regel met module `starter-meting` en de juiste uren, ook over middernacht | Lokale browser (localhost:8765, lege testdatabase): 20 : 90 : 90 g, 20 °C, gevoed 23:00, piek 07:00, Meting opslaan. Uitkomst: 1 regel in store feedback, module starter-meting, actual 8, inputs {oud 20, meel 90, water 90, temp 20}, result {verwacht 13.51, factor 0.592}; melding 'piek na 8 uur, de standaard schat 13,5 uur'. | gehaald |
| F0 | 2026-12-17 09:34 | (2) Een ongeldige meting geeft een melding en bewaart niets | 0 g oude starter: 'Vul de oude starter, het meel en het water in, groter dan 0 g.'; 40 °C: 'Vul een keukentemperatuur tussen 10 en 35 °C in.'; 23:00 tot 23:00: 'Tussen voeden en piek moet minstens 1 uur zitten.' Aantal metingen bleef na elk geval 1. (Een eerste versie telde gelijke tijden als 24 uur; hersteld vóór deze toetsing.) | gehaald |
| F0 | 2026-12-17 09:34 | (3) De meting staat in de lijst op de Starter-tab en is te wissen | Lijst toonde '17 dec 2026: 20 : 90 : 90 g bij 20 °C, piek na 8 uur, De standaard schat 13,5 uur' met wisknop; na klik en bevestigen 0 metingen en 'Nog geen metingen.' | gehaald |
| F0 | 2026-12-17 09:34 | (4) Metingen staan niet in de feedbacklijst en het tellertje in het Logboek | Met 1 meting opgeslagen: Logboek toont 'Feedback (0)' en 'Nog geen feedback. Geef die onder een berekening met 👍 of 👎.' | gehaald |
| F0 | 2026-12-17 09:34 | (5) Een back-up met een meting zet die meting terug | Back-up maken onderschept: stinkbrood-backup-2026-12-17.json bevat de meting (actual 8, inputs gelijk). Meting gewist, bestand teruggezet via het bestandsveld: meting terug met dezelfde gegevens en zichtbaar in de lijst. | gehaald |
| F0 | 2026-12-17 09:34 | (6) De berekening op de Starter-tab is ongewijzigd | Voor 17, 24 en 30 °C met 4, 8 en 24 uur de getoonde verhouding en oude starter vergeleken met de oorspronkelijke formule, onafhankelijk nagerekend in de console: 0 verschillen (9 gevallen). | gehaald |
| F0 | 2026-12-17 09:34 | (7) `CACHE` verhoogd, geen consolefouten | sw.js opgehaald met fetch no-store: zuurdesem-v52 (was v51); read_console_messages (alleen fouten) na alle tests: geen meldingen. | gehaald |
| F1 | 2026-12-17 09:46 | (1) Met de meting 20 : 90 : 90 g, 20 °C, 23:00 tot 07:00 een factor van ongeveer 0,59 en een kleinere verhouding voor dezelfde gewenste tijd | Lokale browser, 1 meting: meetK = {K 0.5923, n 1}; melding 'Afgestemd op jouw starter: ongeveer 41 % minder tijd dan de standaard (1 meting, ...)'. Bij 20 °C, 8 uur, 100 g: met afstemming 1 : 4,5 : 4,5, zonder 1 : 1,5 : 1,5; piektekst vermeldt 'afgestemd op jouw starter'. (Groter getal betekent meer meel per deel starter, dus minder starter; dat is wat 'kleinere verhouding' in het criterium bedoelde.) | gehaald |
| F1 | 2026-12-17 09:46 | (2) Met meerdere metingen volgt de factor de regel uit B2 | 6 testmetingen toegevoegd naast de bestaande: meetK = {K 0.82733, n 5}, gelijk aan het meetkundig gemiddelde van de 5 nieuwste, onafhankelijk nagerekend (0.82733, verschil < 1e-9); de oudste testmeting (40 uur) en de bestaande meting telden niet mee. | gehaald |
| F1 | 2026-12-17 09:46 | (3) Schakelaar uit, of geen metingen: verhouding en piek exact gelijk aan nu | Schakelaar uit: 0 verschillen met de oorspronkelijke formule voor 17, 24 en 30 °C met 4, 8 en 24 uur (9 gevallen); melding zegt 'Staat uit'. Zonder metingen: meetK null, melding verborgen, opnieuw 0 verschillen in dezelfde 9 gevallen. | gehaald |
| F1 | 2026-12-17 09:46 | (4) De factor blijft binnen 0,4 tot 2,5, ook bij een extreme meting | Alleen meting 1 : 20 bij 30 °C, 47 uur: K 2.5. Alleen meting 1 : 20 bij 17 °C, 1 uur: K 0.4. | gehaald |
| F1 | 2026-12-17 09:46 | (5) `CACHE` verhoogd, geen consolefouten | sw.js opgehaald met fetch no-store: zuurdesem-v53 (was v52); read_console_messages (alleen fouten) na alle tests: geen meldingen. Testmetingen weer verwijderd. | gehaald |
| F1 | 2026-12-17 09:46 | (6) Noud bevestigt dat de afstemming op zijn A54 werkt en dat de uitkomst bij zijn starter past | Nog niet online gezet en niet getest op de telefoon; wacht op Noud. | niet toetsbaar |

## 12. Afwijkingen
Ook een afwijkend model of afwijkende effort ten opzichte van "Gepland model en effort" (punt 7) staat hier, met de reden of "reden onbekend".

| Fase | Wat week af van het plan | Waarom |
|---|---|---|
| F0 | Effort gemeten 'high', gepland 'medium' | reden onbekend (de sessie draaide al op deze stand) |
| F0 | De controle '1 tot 48 uur' is 'minstens 1 uur' geworden; gelijke tijden voor voeden en piek worden afgekeurd | Met twee klokvelden kan het verschil nooit 24 uur of meer zijn, dus een bovengrens heeft geen zin; gelijke tijden zijn vrijwel altijd een invulfout |

## 13. Wijzigingslog
| Versie | Datum | Wat | Geraakt | Gevolg voor vrijgave |
|---|---|---|---|---|
| 1 | 2026-12-17 09:29 | Eerste versie | - | Nog geen vrijgave |

## 14. Bronnen
- `index.html` op commit 52d4c35: `peakHours()`, `renderStarter()`, het feedbackvak (`FB.starter`, `renderFeedback()`), `cleanFb()`.
- `docs/backup-en-delen.plan.md`: F0, back-up van de stores `log` en `feedback`.
- `CLAUDE.md` van het project (Tech Stack, Architectuur, Plan en besluit).
- Noud in de chat, 2026-12-17: voorbeeldvoeding 20 g : 90 g : 90 g, 23:00, om 08:15 over de piek.

*Powered by BRBNT · AI als Engineeringsdiscipline (Lutrea Group B.V.) · brbnt-plan v1.2*
