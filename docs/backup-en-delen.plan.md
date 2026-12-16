---
plan: backup-en-delen
titel: Back-up en delen zonder server
versie: 1
status: vrijgegeven        # berekend door de skill, nooit met de hand gezet
voortgang: F0 ▶ · F1 ▶ · F2 ▶           # berekend door de skill
opgesteld: 2026-12-16
opgesteld_door: Claude Code (claude-opus-5-5), in opdracht van Noud Egberts
beslisser: Noud Egberts (eigenaar van de app)
beslisdocument: backup-en-delen.beslis.md
basis_commit: 384b2c8
vervangt: -
samenvatting: Het logboek als bestand exporteren en terugzetten (back-up), en een bak delen met foto, recept en een link die het recept in de app van de ontvanger opent; zonder server.
trefwoorden: [logboek, back-up, export, import, delen, web-share, recept-link, indexeddb]
---

# Plan: Back-up en delen zonder server

## 1. In het kort
1. In het Logboek komt een knop **Back-up maken**: één bestand met alle bakken, notities, foto's en feedback. Met **Back-up terugzetten** zet je dat bestand terug, ook op een nieuwe telefoon.
2. Bij elke bak komt een knop **Delen**: de telefoon opent het deelmenu (WhatsApp, mail) met de foto, het recept als tekst en een link.
3. Wie de link opent, krijgt de vraag of het recept in de rekenmodule moet worden gezet. Er wordt niets automatisch opgeslagen.
4. Er komt geen server bij: alles blijft op de telefoon, tot je zelf een bestand bewaart of iets deelt.
5. Drie fasen die elk los te testen zijn: back-up (F0), delen (F1), link openen (F2).

## 2. Aanleiding en doel
Uit de app-review van 2026-12-16: het logboek staat alleen in IndexedDB op de telefoon (`index.html`, functie `db()`), foto's ook. Bij een nieuwe telefoon of gewiste browsergegevens is alles weg; dit stond al als open punt in `docs/beslisdocument_app-aanpak.md` ("export/back-up van het logboek"). Daarnaast wil Noud dat anderen kunnen zien wat hij bakt. Noud koos op 2026-12-16 voor route A: back-up en delen zonder server (de gedeelde groep met een server, route B, is een eventueel vervolgplan).

Geslaagd als: (1) een back-up op een leeg apparaat alle bakken met foto's en notities terugzet, (2) een bak vanaf de telefoon met foto via WhatsApp kan worden gedeeld, en (3) een ontvanger via de link het recept in zijn eigen app ziet.

## 3. Onderzoek en bevindingen
Getoetst tegen `basis_commit` 384b2c8, `index.html`:
- Opslag: IndexedDB `zuurdesem` versie 2 met de stores `log` en `feedback`, sleutel `id` (`Date.now()`). Functies `allEntries()`, `putEntry()`, `allFb()`, `putFb()` bestaan al.
- Een bak bevat `id, date, name, notes, kind, inputs, result, photo`. `photo` is een JPEG-Blob (verkleind tot max. 1280 px, kwaliteit 0,85, functie `shrink()`), of `null`. `kind` bestaat pas sinds commit 384b2c8; oudere bakken worden afgeleid met `kindOf()`.
- `navigator.storage.persist()` wordt al aangeroepen; dat verkleint de kans dat de browser opruimt, maar is geen back-up.
- De app gebruikt geen hash in de URL en leest er niets uit. De service worker (`sw.js`) bewaart elke GET-aanvraag inclusief querystring; een hash (`#...`) komt niet in de aanvraag en dus niet in de cache, en wordt ook niet naar GitHub Pages gestuurd.
- Bij weergave van logboekgegevens wordt al ge-escaped (`esc()`); geïmporteerde tekst gaat via dezelfde weg.
- Niet vastgesteld (geen apparaat beschikbaar in deze sessie): of downloaden van een bestand en `navigator.share` met een foto in de geïnstalleerde app op de Samsung A54 werken zoals in Chrome op Android verwacht. Dat komt bij Open vragen en wordt door Noud op de telefoon getest.
- Algemene browserkennis, niet in deze sessie getest: Chrome op Android ondersteunt delen van afbeeldingen via `navigator.share({files})`, maar niet elk bestandstype (een `.json`-bestand delen wordt meestal geweigerd). Op een iPhone delen Safari en de app op het beginscherm geen opslag.

## 4. Niet in scope
- Een gedeeld logboek of groep met een server (route B): vraagt een architectuurwijziging en een eigen plan.
- Automatische of periodieke back-up (bijvoorbeeld naar Google Drive): vraagt inloggen bij een dienst.
- Een bak van een ander rechtstreeks in je logboek opslaan: de ontvanger krijgt het recept in de rekenmodule en slaat zelf op als hij wil.
- De rest van de review (groep 2 tot en met 4).

## 5. Uitgangspunten
| Uitgangspunt | Herkomst |
|---|---|
| Geen backend, alles in één `index.html`, geen build | `CLAUDE.md`, Tech Stack en Architectuur |
| Gegevens blijven op de telefoon tot de gebruiker zelf iets bewaart of deelt | `CLAUDE.md` ("Gegevens leven alleen op de telefoon") en route A |
| Bij elke wijziging aan de app-bestanden de `CACHE`-naam in `sw.js` verhogen | `CLAUDE.md`, Architectuur |
| Testen voor een Samsung Galaxy A54; iPhone via Safari moet ook werken | `CLAUDE.md`, Project Overview, en eerdere besluiten |

## 6. Ontwerp en besluiten (technisch)
**Back-up (F0).** Knop in het Logboek. `allEntries()` en `allFb()` worden een JSON-object `{app: "STINKBROOD", formaat: 1, gemaakt: <ISO-tijd>, log: [...], feedback: [...]}`; elke `photo`-Blob wordt een data-URL (base64). Het bestand heet `stinkbrood-backup-<JJJJ-MM-DD>.json` en wordt gedownload via een Blob-URL met `<a download>`. Terugzetten: verborgen `<input type="file" accept=".json,application/json">`, `JSON.parse`, controle op `app` en `formaat`, per bak controle op de vorm (`id` getal, `inputs` object); data-URL terug naar Blob. Onder de knoppen staat "Laatste back-up: <datum>" (bewaard in `localStorage`), zodat je ziet wanneer het weer tijd is.

**Delen (F1).** Knop **Delen** per bak. Tekst: naam, soort brood, totaal meel, hydratatie, starter, volkoren, zout, deeggewicht en de afweeghoeveelheden (zoals in het logboek), plus de link. `navigator.share({title, text, files:[foto]})` als `navigator.canShare({files})` waar is; anders zonder foto; ontbreekt `navigator.share` helemaal (desktopbrowser), dan gaat de tekst naar het klembord met een melding.

**Recept-link (F1 maakt, F2 leest).** `https://lordpy1993.github.io/bakersmath/#recept=<base64url(JSON)>` met `{v:1, naam, kind, inputs}` (alleen de invoervelden, geen foto, geen notities). Bij het openen leest de app de hash, controleert de vorm en de getallen (eindig, niet negatief), toont een bevestiging "Recept 'X' van een ander openen? Je eigen invoer wordt vervangen", zet bij akkoord eerst `setKind(kind)` en daarna de invoer, en haalt de hash weg (`history.replaceState`). Niets wordt opgeslagen.

**Verdieping per besluit** (de leesbare versie staat in het beslisdocument):

- **B1 Wat zit er in de back-up** (nodig vóór F0). Voorstel: alles, inclusief foto's en feedback, in één JSON-bestand. Foto's zijn ongeveer 150 tot 400 kB per stuk; base64 maakt dat ongeveer een derde groter, dus 50 bakken met foto is grofweg 10 tot 25 MB (schatting op basis van de JPEG-instellingen, niet gemeten). Alternatief: zonder foto's (klein bestand, maar dan ben je de foto's kwijt). Een ZIP met losse foto's is netter, maar vraagt in deze opzet zonder bibliotheken een eigen ZIP-schrijver; afgewezen in het voorstel.
- **B2 Wat doet terugzetten met wat er al staat** (nodig vóór F0). Voorstel: samenvoegen, alleen bakken toevoegen die er nog niet zijn (zelfde `id` wordt overgeslagen), feedback idem. Na afloop een melding "X bakken toegevoegd, Y stonden er al". Alternatief: alles vervangen; dat vraagt een extra bevestiging en kan werk wissen.
- **B3 Wat ziet een ander als je een bak deelt** (nodig vóór F1). Voorstel: foto, naam, soort brood, de recept-getallen en de link; geen notities. Notities kunnen persoonlijk zijn en zijn vaak ongeordend. Alternatief: de notities meesturen (meer leerzaam voor de ander).
- **B4 Een link die het recept in de app opent** (nodig vóór F1 en F2). Voorstel: ja, met een bevestiging voordat de invoer wordt vervangen; de gegevens staan achter `#` en gaan dus niet naar de server. Alternatief: geen link, alleen tekst; dan typt de ander het recept over.

## 7. Fasering
Een fase mag starten als de vrijgave voor die fase er is én alle besluiten waar de fase op leunt zijn genomen. Een planwijziging raakt alleen de fasen en besluiten die in het wijzigingslog staan; de vrijgave van de overige fasen blijft geldig. Wacht een fase bewust op iets buiten dit plan in plaats van op de beslisser (zoals het einde van een blok of een livegang), zet dan aan het eind van "Hangt af van" `voorwaarde: <wat>`; tot haar vrijgave vraagt die fase niets van de beslisser.

| Fase | Status | Scope | Acceptatie (toetsbaar) | Hangt af van | Omvang | Gepland model en effort | Commit-prefix |
|---|---|---|---|---|---|---|---|
| F0 | ▶ vrijgegeven | Back-up maken en terugzetten in het Logboek, met "Laatste back-up" | (1) In de lokale browser levert Back-up maken een JSON-bestand met alle bakken, notities, foto's en feedback. (2) Terugzetten in een lege database geeft hetzelfde aantal bakken terug, met foto's zichtbaar en notities gelijk. (3) Twee keer terugzetten geeft geen dubbele bakken. (4) Een ongeldig bestand geeft een melding en verandert niets. (5) `CACHE` in `sw.js` is verhoogd en de console toont geen fouten. (6) Noud bevestigt dat een back-up op zijn A54 te maken en terug te zetten is. | B1, B2 | M | claude-opus-5-5, medium | `F0:` |
| F1 | ▶ vrijgegeven, na F0 | Knop Delen per bak: foto, recepttekst en link via het deelmenu; terugval naar het klembord | (1) Elke bak heeft een knop Delen. (2) In de lokale browser roept die `navigator.share` aan met de verwachte tekst, de foto (als de bak er een heeft) en een link die begint met `https://lordpy1993.github.io/bakersmath/#recept=`. (3) Zonder `navigator.share` komt de tekst op het klembord met een melding. (4) De gedeelde tekst bevat geen notities als B3 zo besluit. (5) `CACHE` verhoogd, geen consolefouten. (6) Noud bevestigt dat delen met foto via WhatsApp op zijn A54 werkt. | F0, B3, B4 | S | claude-opus-5-5, medium | `F1:` |
| F2 | ▶ vrijgegeven, na F1 | Een recept-link openen: bevestiging, invoer en soort brood invullen, hash weghalen | (1) Een geldige link toont een bevestiging en zet na akkoord de soort brood en alle invoer zoals in de link. (2) Na het openen staat er geen `#recept=` meer in de adresbalk. (3) Weigeren laat de invoer ongewijzigd. (4) Een kapotte of gemanipuleerde link (geen geldige JSON, negatieve of geen getallen) geeft een melding en verandert niets. (5) Er wordt niets in het logboek opgeslagen. (6) `CACHE` verhoogd, geen consolefouten. | F1, B4 | S | claude-opus-5-5, medium | `F2:` |

Werkafspraak: één fase per keer, groene tests vóór de volgende fase, commit-berichten beginnen met de fase-prefix.

## 8. Gevolgen en bronnen voor afgeleide documenten
**Gegevens en privacy.** De back-up bevat alles wat in het logboek staat, ook foto's en notities. Waar je dat bestand bewaart (telefoon, Drive, computer) bepaal je zelf; de app stuurt het nergens heen. Bij delen gaat alleen wat B3 bepaalt naar de app die je in het deelmenu kiest (bijvoorbeeld WhatsApp); vanaf dan gelden de regels van die dienst. De recept-link bevat alleen naam en invoer, staat achter `#` en wordt niet naar GitHub Pages gestuurd. Geen nieuwe externe verwerkers in de app zelf.
**Beveiliging.** Geïmporteerde back-ups en recept-links zijn invoer van buiten. Ze worden op vorm en getallen gecontroleerd en alle tekst wordt bij weergave ge-escaped (`esc()`); er wordt geen code uit uitgevoerd. Een link vervangt de invoer pas na bevestiging.
**Gebruikers en handleiding.** Nieuw in het Logboek: Back-up maken, Back-up terugzetten, Laatste back-up, en per bak Delen. Wie een link krijgt, ziet een vraag om het recept te openen.
**Beheer en configuratie.** n.v.t.: geen nieuwe instellingen of diensten. Wel: de `CACHE`-naam wordt per fase verhoogd.
**Releasenotes (kernpunten).** Je kunt je logboek als bestand bewaren en terugzetten, ook op een nieuwe telefoon. Je kunt een bak met foto en recept delen, en de ander opent het recept met één tik in de app.

## 9. Risico's en terugweg
- Downloaden of delen werkt anders in de geïnstalleerde app op de A54 dan in Chrome. Terugweg: alternatief via delen als tekstbestand of de knop alleen in de browser tonen; zichtbaar bij acceptatiecriterium F0-6 en F1-6.
- Op een iPhone opent een link in Safari, niet in de app op het beginscherm, en die twee delen geen opslag. Gevolg is alleen dat het recept in Safari wordt ingevuld; niets gaat verloren. Benoemd in de hint bij de bevestiging.
- Een grote back-up (veel foto's) kan traag zijn op een oudere telefoon. Terugweg: B1 opnieuw beoordelen (zonder foto's of per jaar).
- Elke fase is één commit op `main`; terugdraaien met `git revert` en de `CACHE`-naam verhogen.

## 10. Open vragen
| Vraag | Default als er geen antwoord komt |
|---|---|
| Werkt downloaden van de back-up in de geïnstalleerde app op de A54? | Testen in F0 (criterium 6); werkt het niet, dan stel ik een planwijziging voor (delen als tekstbestand). |
| Wil Noud de knop Delen ook zonder foto gebruiken (bakken zonder foto)? | Ja: delen zonder foto stuurt alleen tekst en link. |
| Moet er later een herinnering komen om een back-up te maken? | Nee; alleen de regel "Laatste back-up" in dit plan. |

## 11. Uitvoering
Alleen aanvullen, nooit herschrijven. Alle meetgegevens per fase; het beslisdocument toont alleen dát een fase is uitgevoerd.

| Fase | Start | Einde | Opdracht van | Uitgevoerd door | Effort | Tokens invoer / uitvoer | Commits | Bron |
|---|---|---|---|---|---|---|---|---|

Tokens zijn invoer en uitvoer zonder cache. Is een waarde niet te meten, dan staat er "onbekend"; nooit een schatting.

### Toetsing per fase
Vóórdat een fase als gebouwd wordt gemarkeerd, is elk acceptatiecriterium uit punt 7 afzonderlijk getoetst met bewijs: een uitgevoerd commando met zijn uitvoer, of een aanwijsbare plek in een bestand. Alleen aanvullen: een nieuwe toetsing voegt rijen met een nieuw tijdstip toe, en alleen de laatste toetsing van een fase telt. Oordeel: gehaald, niet gehaald of niet toetsbaar.

| Fase | Tijdstip | Criterium | Controle en uitkomst | Oordeel |
|---|---|---|---|---|
| F0 | 2026-12-16 23:01 | (1) Back-up maken levert een JSON-bestand met alle bakken, notities, foto's en feedback | Lokale browser (localhost:8765, lege testdatabase, 2 testbakken waarvan 1 met foto, 1 feedbackregel): klik op Back-up maken, download onderschept. Uitkomst: `stinkbrood-backup-2026-12-16.json`, type application/json, app STINKBROOD, formaat 1, 2 bakken, 1 feedback, foto als `data:image/jpeg;base64,...`, notities 'notitie A' en 'notitie B'. | gehaald |
| F0 | 2026-12-16 23:01 | (2) Terugzetten in een lege database geeft hetzelfde aantal bakken, foto's zichtbaar, notities gelijk | Testbakken en feedback gewist (0 bakken), bestand teruggezet via het bestandsveld. Uitkomst: 2 bakken en 1 feedback terug, foto is Blob met dezelfde grootte als het origineel en zichtbaar als miniatuur, notities gelijk, soort brood (sd, wg100) behouden, naam met HTML wordt als tekst getoond. | gehaald |
| F0 | 2026-12-16 23:01 | (3) Twee keer terugzetten geeft geen dubbele bakken | Hetzelfde bestand nogmaals teruggezet. Uitkomst: nog steeds 2 bakken en 1 feedback; melding '0 bak(ken) toegevoegd, 2 stonden er al'. | gehaald |
| F0 | 2026-12-16 23:01 | (4) Een ongeldig bestand geeft een melding en verandert niets | Vier ongeldige bestanden teruggezet: geen JSON, ander JSON-bestand, bak met HTML in een getalveld, foto met type text/html. Uitkomst: vier meldingen 'Terugzetten mislukt, er is niets veranderd: ...'; inhoud van de database voor en na identiek (2 bakken). | gehaald |
| F0 | 2026-12-16 23:01 | (5) `CACHE` in `sw.js` is verhoogd en de console toont geen fouten | `sw.js` bevat `zuurdesem-v49` (was v48, opgehaald met fetch no-store); read_console_messages (alleen fouten) na alle tests: geen meldingen. | gehaald |
| F0 | 2026-12-16 23:01 | (6) Noud bevestigt dat een back-up op zijn A54 te maken en terug te zetten is | Nog niet getest op de telefoon; wacht op Noud na de push. | niet toetsbaar |

## 12. Afwijkingen
Ook een afwijkend model of afwijkende effort ten opzichte van "Gepland model en effort" (punt 7) staat hier, met de reden of "reden onbekend".

| Fase | Wat week af van het plan | Waarom |
|---|---|---|

## 13. Wijzigingslog
| Versie | Datum | Wat | Geraakt | Gevolg voor vrijgave |
|---|---|---|---|---|
| 1 | 2026-12-16 09:41 | Eerste versie | - | Nog geen vrijgave |

## 14. Bronnen
- `index.html` op commit 384b2c8: opslag (`db()`, `allEntries()`, `allFb()`), `shrink()`, `kindOf()`, `setKind()`, `esc()`.
- `sw.js` op commit 384b2c8: netwerk-eerst-cache van alle GET-aanvragen.
- `CLAUDE.md` van het project (Tech Stack, Architectuur, Plan en besluit).
- `docs/beslisdocument_app-aanpak.md`, besluit 13 (herziening 2026-12-16, app-review) en "Nog open" (export/back-up).

*Powered by BRBNT · AI als Engineeringsdiscipline (Lutrea Group B.V.) · brbnt-plan v1.2*
