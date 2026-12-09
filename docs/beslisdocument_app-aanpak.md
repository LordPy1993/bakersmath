# Beslisdocument: aanpak van de zuurdesem-app

## Besluit 1 — Type app: installeerbare webapp (PWA) in plaats van native Android-app
- **Datum / door:** 2026-12-09, voorgesteld en uitgevoerd door Claude; nog niet expliciet goedgekeurd door Noud.
- **Context:** Noud wil het Python-script (zuurdesemrekenen) als telefoon-app op een Samsung Galaxy A54 (Android), met een logboek van gebruikte hoeveelheden en de mogelijkheid om een foto aan een gebakken brood te koppelen.
- **Overwogen opties:**
  1. Native Android-app (Kotlin/Flutter): vraagt Android Studio of Flutter-SDK, een APK-build en sideloaden. Zwaar voor een eenvoudige rekenhulp.
  2. PWA (één HTML-bestand + manifest + service worker): geen build, werkt offline, "Toevoegen aan startscherm" in Chrome geeft een echte app-icoon. Opslag in IndexedDB (ook foto's); camera via `<input type="file" accept="image/*">`.
  3. Python-app op de telefoon (Kivy/Termux): omslachtig, slechte camera-integratie.
- **Besluit:** optie 2, PWA.
- **Consequenties:** de app moet via https gehost worden om installeerbaar te zijn (of eenmalig via lokaal netwerk). Gegevens staan alleen in de browser van de telefoon; wissen van Chrome-sitegegevens wist het logboek. Er is nog geen export/back-up.

## Besluit 2 — Wiskunde gecorrigeerd t.o.v. het oorspronkelijke script
- **Datum / door:** 2026-12-09, Claude (op verzoek van Noud om de wiskunde te controleren).
- **Context en bevindingen in het script:**
  - **Zout (fout):** `salt = (tot_flour + starter*0.5) * 0.02` telt het meel in de starter dubbel, want `tot_flour` bevat dat al (zie `add_wholegrain` en `add_water`, die de helft van de starter juist aftrekken). Correct: `salt = tot_flour * 0.02`. Bij 500 g meel en 20 % starter: 10 g i.p.v. 11 g.
  - **Totaal gewicht (onvolledig):** `tot_weight = water + meel` laat het zout weg. Nu: meel + water + zout.
  - **Invoer als fractie:** het script verwacht 0,75, niet 75; wie 75 typt krijgt 75× te veel. De app gebruikt procenten.
  - **Impliciete aannames:** starter is 100 % hydratatie (de `0.5`) en gevoed met volkoren (afgetrokken van `add_wholegrain`). Nu instelbaar: starterhydratatie en meelsoort van de starter. Standaardwaarden geven dezelfde uitkomst als het script, behalve het zout.
  - **Negatieve uitkomsten:** bij een hoge starter en laag volkorenpercentage kan "volkoren erbij" negatief worden; de app waarschuwt nu.
  - Wat klopt: `add_water`, `add_wholegrain` en `whiteflour` sluiten op elkaar (som van alle meel = totaal meel).
- **Besluit:** zout is 2 % van het totale meel (instelbaar); overige formules behouden maar met de aannames zichtbaar.
- **Consequenties:** zoutgewicht wijkt 0,2 g per 100 g starter af van het oude script.

## Besluit 3 — Watertemperatuur: warmtebalans in plaats van de ×3/×4-vuistregel
- **Datum / door:** 2026-12-09; gevraagd door Noud ("kunnen aanklikken welke watertemperatuur ik moet gebruiken op basis van mijn keukentemperatuur, met tips van het internet"), uitgewerkt door Claude; formule en doelwaarden nog niet expliciet door Noud goedgekeurd.
- **Context:** de gangbare methode is de gewenste deegtemperatuur (DDT): water = DDT × 3 (of × 4 met starter) − (keuken + meel + starter + wrijving). Bronnen: [King Arthur](https://www.kingarthurbaking.com/blog/2018/05/29/desired-dough-temperature), [The Perfect Loaf](https://www.theperfectloaf.com/the-importance-of-dough-temperature/). Doeltemperatuur voor zuurdesem volgens de gevonden bronnen: 24–27 °C (King Arthur noemt 24–26 °C / 75–78 °F voor gistdeeg); één bron mikt op 28 °C.
- **Overwogen opties:**
  1. Vuistregel ×3 / ×4: simpel, maar zonder rekening met gewichten. Een forum-reactie op The Fresh Loaf merkt op dat hij bij een koude starter te hoge watertemperaturen geeft. Met alle ingrediënten op 20 °C en doel 26 °C geeft ×4 zonder wrijving 44 °C, terwijl een warmtebalans 31 °C geeft.
  2. Warmtebalans op gewicht (gekozen): de deegtemperatuur is het gewogen gemiddelde van water, meel en starter. Warmtecapaciteit van meel is aangenomen op 0,43 × die van water (schatting uit gangbare waarden; niet in de bronnen bevestigd). Zout wordt verwaarloosd. Terugrekenen geeft precies de gewenste deegtemperatuur.
  3. Vaste watertemperatuur (±30 °C): te grof voor een koele Nederlandse keuken.
- **Besluit:** optie 2. Invoer: keukentemperatuur (aanklikbaar 16–28 °C), doeltemperatuur (24 rustig / 26 standaard / 28 snel), starter op kamertemperatuur of uit de koelkast (aangenomen 5 °C), mengen met de hand (0 °C) of machine (+3 °C, schatting; niet uit bronnen).
- **Consequenties:** de uitkomst is een benadering; meten met een thermometer blijft nodig. Boven 40 °C waarschuwt de app (grens is een algemene vuistregel, niet uit de gevonden bronnen). De tips (koeler = meer smaak; te warm deeg 15–30 min in de koelkast; bij 18–20 °C langere rijstijden) komen uit The Perfect Loaf; de Nederlandse bronnen noemen geen deegtemperaturen.

## Besluit 4 — Foto later toevoegen zichtbaarder maken
- **Datum / door:** 2026-12-09; Noud wil de foto later kunnen toevoegen. Dat kon al, maar zat verborgen in de uitgeklapte bak.
- **Besluit:** een knop "📷 Foto" direct op elke bak zonder foto in het logboek (naast de bestaande knop in de uitgeklapte bak).
- **Consequenties:** de foto wordt verkleind en bewaard in dezelfde IndexedDB-regel; bestaande bakken hebben geen watertemperatuur (die staat pas in nieuwe bakken).

## Besluit 5 — Rijstijd bulk uit de Dough Temping Guide van Noud, met info-knop
- **Datum / door:** 2026-12-09; gevraagd door Noud (tabel opnemen, rijstijd tonen bij de gekozen instelling, info-knopje met de tabel); gebouwd door Claude. Nog niet expliciet door Noud goedgekeurd.
- **Herziening (zelfde dag):** eerst gebouwd met het gemiddelde van drie online tabellen (24 °C: 4 tot 6 uur), omdat Nouds PDF toen niet leesbaar was en Google een CAPTCHA toonde (niet omzeild). Daarna heeft Noud `TSJ-Dough-Temping-Guide.pdf` (The Sourdough Journey, 2024) beschikbaar gemaakt. Die geeft veel langere tijden (24 °C: 7 uur tot 50 % groei). De online tabellen zijn daarom vervangen; ze blijven genoemd als context in de info-knop.
- **Context van de gids:** recept 90 % broodmeel + 10 % volkoren, 75 % hydratatie, 2 % zout, 20 % starter; tijd telt vanaf het toevoegen van de starter; de gids noemt de klok zelf de minst nauwkeurige methode.
- **Overwogen opties:** (1) de volledige tabel (16 rijen) overnemen en tonen; (2) vier ankerwaarden gebruiken en ertussen rekenen, en verwijzen naar de gids voor de rest.
- **Besluit:** optie 2. Reden: de gids vermeldt "Unauthorized reproduction and distribution is strictly prohibited" en de repository staat publiek op GitHub (Pages). Ankerwaarden: 27 °C → 5,5 u / 30 %; 24 °C → 7 u / 50 %; 23 °C → 8 u / 55 %; 19 °C → 16 u / 95 %. Controle t.o.v. de gids: 24, 23, 21, 19 en 27 °C komen exact overeen; 25 °C geeft 6,5 u (gids 6 u). Onder 19 °C meldt de app "16 uur of meer", boven 27 °C "5,5 uur of korter" (zoals de gids eindigt).
- **Tweede herziening (2026-12-09, Noud):** Noud wil dat voor de rijstijd alleen de PDF als bron wordt gebruikt. Daarom zijn verwijderd: de aanpassing voor starterpercentage en volkoren, de afkoeling van het deeg naar de keukentemperatuur (afgeleid uit een online voorbeeld), de extrapolatie buiten de tabel, en alle verwijzingen naar andere sites in de rijstijdkaart en de info-knop. De app gebruikt nu de gewenste deegtemperatuur rechtstreeks als "dough temp" uit de gids en waarschuwt als starter of volkoren afwijken van het recept in de gids (20 % / 10 %).
- **Consequenties:** de uren zijn een startpunt; groei van het deeg is leidend. De volledige tabel tonen kan alleen als Noud dat beslist (privé houden of toestemming vragen aan The Sourdough Journey).

## Besluit 6 — Aparte module "Starter voeden"
- **Datum / door:** 2026-12-09; gevraagd door Noud (invullen hoeveel starter, temperatuur tijdens rijzen, na hoeveel uur gebruiken); gebouwd door Claude. Nog niet door Noud goedgekeurd.
- **Overwogen opties:** vaste voedingsverhoudingen laten kiezen (1:1:1, 1:5:5…) of de verhouding berekenen uit de gewenste tijd. Gekozen: berekenen, omdat Noud de tijd als invoer geeft.
- **Besluit:** piektijd bij 24 °C ≈ 5 u + 1,3 u per extra deel (1:1:1 ≈ 5 u, 1:5:5 ≈ 10 u, 1:10:10 ≈ 17 u), per 8 °C warmer de helft van de tijd. Dit is een lijn door online tabellen (o.a. [Sourdough Archive](https://sourdougharchive.com/sourdough-starter-feeding-ratio-chart/), [Proof It](https://proofit-app.com/en/blog/sourdough-starter-feeding-schedule)), die onderling sterk verschillen; geen bron test deze combinaties duidelijk. De app rondt de verhouding af op halve stappen (max 1:20:20) en toont de verwachte piektijd. Voedinghydratatie volgt het veld "Starterhydratatie" (standaard 100 %). De starterhoeveelheid uit het recept kan met één knop worden overgenomen.
- **Consequenties:** schatting; de piek (koepel begint in te zakken) is leidend. Bij een te korte tijd (korter dan 1:1:1 haalt) of te lange tijd meldt de app dat in plaats van te rekenen met een onmogelijke verhouding. Het logboek bewaart de starterinstellingen niet.

## Besluit 7 — Feedbackknop (goed/slecht + reden) om de modules later bij te stellen
- **Datum / door:** 2026-12-09; gevraagd door Noud ("een knop goed/slecht + reden, om gegevens te verzamelen en de module op aan te passen"); gebouwd door Claude. Nog niet expliciet goedgekeurd.
- **Context:** de tijden in het tabblad Starter en de watertemperatuur zijn schattingen (zie besluit 3 en 6). Noud laat die zoals ze zijn en wil eerst gegevens verzamelen. Noud besliste daarbij: "laat het maar zoals het is" voor de starterberekening.
- **Overwogen opties:** (1) alleen een feedbackknop bij het tabblad Starter; (2) bij alle drie de rekenkaarten (watertemperatuur, rijstijd bulk, starter voeden). Gekozen: 2, omdat alle drie op schattingen of aannames rusten.
- **Besluit:** onder elke kaart "Klopte dit?" met 👍 Goed / 👎 Slecht, een optionele reden en een optioneel veld met de werkelijke waarde (gemeten deegtemperatuur, werkelijke rijstijd, werkelijke tijd tot de piek). Bij elke feedback worden de ingevulde instellingen en de uitkomst van dat moment mee bewaard.
- **Opslag en gebruik:** lokaal in IndexedDB op de telefoon (versie 2 van de database, tweede opslag "feedback"; bestaande logboekgegevens blijven staan). Onderaan het Logboek staat de lijst (oorspronkelijk met CSV-export, zie herziening).
- **Herziening (2026-12-09, Noud):** Noud wil geen CSV-bestand op zijn pc en vroeg of verzamelen in de app volstaat. Antwoord: de feedback wordt al in de app (op de telefoon) verzameld; alleen om hem te kunnen gebruiken voor aanpassing van de formules moet hij bij Claude terechtkomen. De CSV-export is daarom vervangen door een knop "Feedback kopiëren als tekst" (klembord, geen bestand), die Noud in de chat kan plakken. De kop van het feedbackblok toont het aantal goed/slecht.
- **Consequenties:** de feedback verlaat de telefoon alleen via de kopieerknop; er is geen server. Wissen van de Chrome-sitegegevens wist ook de feedback. Aanpassen van de formules op basis van de feedback is een apart, nog niet gepland, vervolg.

## Besluit 8 — Twee GIF's van Noud in de app
- **Datum / door:** 2026-12-09; gevraagd door Noud; uitgevoerd door Claude.
- **Besluit:** `starter.gif` (starter in een pot met elastiekjes), met de tip dat een elastiekje het niveau laat zien; eerst bovenaan het tabblad Starter, daarna op verzoek van Noud (2026-12-09) verplaatst naar helemaal onderaan dat tabblad; `bread.gif` (brood boven een afkoelrooster) bovenaan het tabblad Rekenen. Bestanden uit Nouds Downloads-map gekopieerd naar `media/` (afmetingen kloppen met de in de chat geplakte beelden: 426×640 en 516×278).
- **Consequenties:** de twee GIF's zijn samen ongeveer 4,7 MB en worden pas geladen bij het openen van de pagina (lazy), niet vooraf gecached. Het zijn Nouds eigen bestanden; de repository is publiek, dus de GIF's zijn ook publiek zichtbaar.

## Besluit 9 — Grapje onder de uitkomst
- **Datum / door:** 2026-12-09; gevraagd door Noud ("volgende keer lekker hoofdrekenen, lui zwijn", te tonen wanneer alle getallen zijn ingevuld); uitgevoerd door Claude.
- **Besluit:** de tekst "Volgende keer lekker hoofdrekenen, lui zwijn." staat onder de uitkomst op het tabblad Rekenen en verschijnt zodra alle acht getalvelden (meel, hydratatie, starter, volkoren, zout, starterhydratatie, keukentemperatuur, deegtemperatuur) een geldig getal bevatten.
- **Consequenties:** omdat de velden vooraf zijn ingevuld, is de tekst bijna altijd zichtbaar; hij verdwijnt alleen als je een veld leegmaakt. Wil Noud dat hij pas verschijnt nadat hij alle velden zelf heeft aangepast, dan is dat een kleine wijziging.

## Besluit 10 — Naam STINKBROOD en vormgeving: alleen het woord, geen logo
- **Datum / door:** 2026-12-09; Noud: de app heet STINKBROOD en kreeg de opdracht om een leuk logo te verzinnen, later ingetrokken.
- **Overwogen opties:** (1) een logo met een misselijke boule, groene stinklijnen en een vlieg (door Claude ontworpen); (2) alleen het woord "STINKBROOD" in een opvallende letterstijl.
- **Besluit:** Noud vond het logo niks ("ik vind dit logo niks") en koos optie 2. Het logobestand is verwijderd. De balk toont het woord in sticker-letters (crème en lichtgeel, donkere rand, groene schaduw, letters afwisselend gekanteld). Het app-icoon is hetzelfde woord in twee regels (STINK / BROOD) op een gele ondergrond.
- **Vormgeving:** sticker-stijl: dikke donkere randen, harde schaduwen, mosterdgeel, kruimel/broodoranje en stinkgroen, met een stippelpatroon op de achtergrond; contrast tekst op geel/wit is donkerbruin. De tabbladen heten nu Rekenen, Starter en Logboek; de app-naam in manifest en titel is STINKBROOD.
- **Consequenties:** de database heet nog `zuurdesem` (bewust niet hernoemd, zodat bestaand logboek en feedback blijven staan). Het icoon is met het systeemlettertype van de ontwikkelcomputer getekend; de letters in de balk gebruiken het systeemlettertype van de telefoon en kunnen daardoor iets anders aanvoelen.

## Besluit 11 — Mosterd-tip bij de watertemperatuur
- **Datum / door:** 2026-12-09; gevraagd door Noud, tekst van Noud (grap); letterlijk overgenomen met kleine taalcorrectie.
- **Besluit:** als extra tip onder de watertemperatuur, vóór de bronnenregel. Het is geen advies uit een bron en staat los van de berekening.

## Besluit 12 — Tabblad "Tips" met baktips per thema
- **Datum / door:** 2026-12-09; gevraagd door Noud (lijst met baktips per thema, als tab na het Logboek, met zijn voorbeelden: brood niet meteen snijden, kerntemperatuur meten, stoom, klok loslaten, insnijtechniek met schematische afbeeldingen, 7 minute score); uitgewerkt door Claude op basis van zoekresultaten. Nog niet expliciet goedgekeurd.
- **Thema's:** Na het bakken (niet meteen snijden, kerntemperatuur), Stoom in je oven, Laat de klok los (uit Nouds PDF van The Sourdough Journey, aangevuld met een paar als "suggestie" gemarkeerde ideeën), Insnijden, Probeer eens: de 7-minute score. Elk thema staat in een uitklapbare kaart met bronlinks.
- **Bronnen en onzekerheid:** de bronnen verschillen onderling (o.a. kerntemperatuur: ongeveer 88–91 °C volgens King Arthur voor gewoon brood tegenover 96–99 °C voor dichte of vochtige broden en voor zuurdesem volgens een andere gids; insnijhoek 30–45°; diepte ¼–½ inch, in de app 6 mm tot 1,2 cm). Dat staat erbij. Tijden voor afkoelen komen van bakblogs en forums, niet uit metingen. Over ijsklontjes in een hete pan (door Noud genoemd) vond ik geen bron; dat staat er zo bij.
- **Schematische afbeeldingen:** de gevonden bronnen bevatten wel foto's en tekeningen, maar die zijn van henzelf (auteursrecht, en de repository is publiek). Daarom staan er twee eigen, eenvoudig getekende schema's in de app (vier insnijpatronen, en de messchuinte 90° tegenover 30–45°), met links naar de bronnen voor de echte foto's.
- **7-minute score:** uitleg uit twee bronnen (een recept met 7-minute scoring en een blog over de 5-minute score); de resultaten zijn volgens de bron wisselend, dat staat erbij.
- **Consequenties:** het tabblad staat na het Logboek (vier tabbladen: Rekenen, Starter, Logboek, Tips). Noud noemde een leeg laatste puntje in zijn lijst; dat is niet ingevuld. Nieuwe tips kunnen later als kaart of punt worden toegevoegd.

## Besluit 13 — Keuze "Soort brood" en module 100% volkoren (artikel Matthew James Duffy)
- **Context:** Noud vroeg (2026-12-09) om bovenaan Rekenen te kiezen welk brood je bakt, en om een module voor 100% volkoren op basis van https://matthewjamesduffy.com/100-whole-wheat-sourdough/. Het artikel (2 broden van 900 g): 917 g volkorenmeel, 89 % hydratatie, 69 g stevige volkoren-starter (7,5 %, 65 % hydratatie), 19 g zout, deegtemperatuur 24-25 °C, bulk 3-3,5 u met 30-40 % groei, 10-14 u koude rijs, bakken in Dutch oven.
- **Overwogen opties:** (a) alleen een voorinstelling; (b) voorinstelling plus stappenplan; (c) aparte rekenmodule. Bulktijd: alleen artikel, alleen PDF, of beide.
- **Besluit:** keuze Zuurdesem / 100% volkoren bovenaan Rekenen. Volkoren vult de invoer met de waarden uit het artikel (zout 2,1 % van het totale meel; het artikel noemt 2,2 % van het autolyse-meel) en toont een stappenplan uit het artikel. Bij de bulkrijs worden **beide** bronnen getoond: de PDF-tabel (The Sourdough Journey) en het artikel, elk met bronvermelding. Noud koos bij de keuzevraag eerst "alleen voorinstelling" en schreef daarna "laat beide zien"; ik heb dat gelezen als: voorinstelling én stappenplan, en beide bulktijden. Het artikel wordt samengevat in eigen woorden met een link, niet overgenomen.
- **Consequenties:** de PDF-tabel geldt voor een brood met 90 % wit meel en geeft bij 100% volkoren waarschijnlijk een te lange tijd (volkoren rijst sneller); dat staat bij de tijden. De plan-eerst-vraag uit CLAUDE.md is niet beantwoord; dit is zonder apart plandocument gebouwd, zoals eerdere wijzigingen. Het artikel zelf is gelezen via een samenvatting van een subagent (recept en methode letterlijk, reacties onder het artikel alleen samengevat). Nog niet expliciet goedgekeurd.
- **Herziening 2026-12-09 (Noud):** de standaard voor beide soorten brood is 500 g meel (eerst 917 g voor volkoren), en het stappenplan gebruikt de getallen uit de invoer. Levain, autolyse, bijmengwater, zout en totaal deeg worden berekend uit de invoer; de verdeling volgt de verhoudingen uit het artikel (levain-meel 5,8 % en levain-water 3,7 % van het meel, 5,5 % water bij het mengen). De autolysewater en -meel zijn wat het rekenresultaat overlaat. De watertemperatuur in het plan is de berekende watertemperatuur; het levain blijft op ongeveer 26 °C zoals in het artikel.
- **Herziening 2026-12-09 (Noud): stappenplan als uitklapper, ook bij zuurdesem.** Het stappenplan staat nu in een uitklapbare kaart (standaard dicht). Bij Zuurdesem (standaard) toont die een stappenplan "in de stijl van Tartine". Bron: Maurizio Leo, *Tartine Sourdough Country Bread Recipe* (The Perfect Loaf), een aangepaste versie; het boek van Chad Robertson zelf heb ik niet kunnen lezen, en dat staat zo in de app. Overgenomen: levain een nacht, 30 minuten meel-water-rust, zout met extra water, vier rek-en-vouwrondes per 30 minuten plus 2 uur rust (20-30 % groei), voorvormen 30 minuten, 8 uur (boek) of 18-20 uur (Leo) koude rijs, 230 °C met 20 minuten deksel en 35 minuten zonder, minstens 1 uur afkoelen. Hoeveelheden komen uit de invoer (levain ~12 % oude starter, 5 % van het meel als water bij het zout). Het recept noemt geen temperaturen voor water, keuken of koelkast; de berekende watertemperatuur geldt.
- **Herziening 2026-12-09 (Noud): stretch and folds.** Op verzoek van Noud, uit zijn eigen ervaring: werk de glutenvorming niet tegen; geeft het deeg niet mee, wacht dan met coil folds, rekken en vouwen of kneden; laat het deeg rusten tussen de handelingen, soms elke 30 minuten, soms een keer per uur; het deeg bepaalt, niet de klok. Toegevoegd bij de bulkstap van beide stappenplannen en als kaart "Stretch and folds en kneden" in Tips (bron: Noud, geen externe bron; de laatste tip over slap/strak deeg is een suggestie van Claude en zo gemarkeerd).

## Nog open
- Of de volledige tabel uit de gids zichtbaar moet zijn (zie besluit 5): beslissing van Noud.
- Hosting (GitHub Pages / Netlify) en eventuele export/back-up van het logboek.
