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

## Besluit 5 — Rijstijd bulk uit online tabellen, met info-knop (voorlopig, PDF niet gelezen)
- **Datum / door:** 2026-12-09; gevraagd door Noud (tabel opnemen, rijstijd tonen bij de gekozen instelling, info-knopje met de tabel); gebouwd door Claude. Nog niet door Noud goedgekeurd.
- **Context:** Noud wees naar een tabel (Google-afbeeldingen en `TSJ-Dough-Temping-Guide.pdf`). Google blokkeerde de afbeeldingenpagina met een CAPTCHA (niet omzeild) en de PDF kon in deze omgeving niet worden uitgelezen (geen PDF-tool met toegang; een Python-pakket installeren is niet toegestaan). De inhoud van Nouds eigen tabel is dus niet gezien.
- **Overwogen opties:** (1) wachten op een screenshot van Nouds tabel; (2) nu al bouwen met het gemiddelde van drie online tabellen ([Dough Lab](https://dough-lab.com/resources/charts), [Ferment Calculator](https://www.fermentcalculator.com/sourdough/sourdough-charts), [Sourdough Archive](https://sourdougharchive.com/sourdough-bulk-fermentation-chart/)) en vervangen zodra Nouds tabel beschikbaar is.
- **Besluit:** optie 2, expliciet gelabeld in de app ("nog niet de tabel uit je eigen PDF"). Rijen (deegtemp. → uren, 20 % starter, wit meel, 50–75 % groei): 18 °C 7–10; 21 °C 5,5–8; 24 °C 4–6; 27 °C 3–4,5; 29 °C 2,25–3,5; buiten de tabel halveert/verdubbelt de tijd per 8 °C (aanname uit de bronnen).
- **Aanpassingen (schattingen van Claude):** meer of minder starter: tijd × (20 / starter %)^0,9; volkoren: tot 25 % sneller bij 100 %; deegtemperatuur tijdens de rijs = deegtemp. na mengen minus een derde van het verschil met de keuken (afgeleid uit een voorbeeld op Dough Lab: 80 → 68 °F gemiddeld 76 °F).
- **Consequenties:** de uren zijn een indicatie (bronnen verschillen tot een uur); kijk naar het deeg. Zodra Noud de tabel levert (screenshot of de waarden), vervang ik `BULK` in `index.html` en werk ik dit besluit bij.

## Besluit 6 — Aparte module "Starter voeden"
- **Datum / door:** 2026-12-09; gevraagd door Noud (invullen hoeveel starter, temperatuur tijdens rijzen, na hoeveel uur gebruiken); gebouwd door Claude. Nog niet door Noud goedgekeurd.
- **Overwogen opties:** vaste voedingsverhoudingen laten kiezen (1:1:1, 1:5:5…) of de verhouding berekenen uit de gewenste tijd. Gekozen: berekenen, omdat Noud de tijd als invoer geeft.
- **Besluit:** piektijd bij 24 °C ≈ 5 u + 1,3 u per extra deel (1:1:1 ≈ 5 u, 1:5:5 ≈ 10 u, 1:10:10 ≈ 17 u), per 8 °C warmer de helft van de tijd. Dit is een lijn door online tabellen (o.a. [Sourdough Archive](https://sourdougharchive.com/sourdough-starter-feeding-ratio-chart/), [Proof It](https://proofit-app.com/en/blog/sourdough-starter-feeding-schedule)), die onderling sterk verschillen; geen bron test deze combinaties duidelijk. De app rondt de verhouding af op halve stappen (max 1:20:20) en toont de verwachte piektijd. Voedinghydratatie volgt het veld "Starterhydratatie" (standaard 100 %). De starterhoeveelheid uit het recept kan met één knop worden overgenomen.
- **Consequenties:** schatting; de piek (koepel begint in te zakken) is leidend. Bij een te korte tijd (korter dan 1:1:1 haalt) of te lange tijd meldt de app dat in plaats van te rekenen met een onmogelijke verhouding. Het logboek bewaart de starterinstellingen niet.

## Nog open
- Nouds eigen tabel (`TSJ-Dough-Temping-Guide.pdf`) in de app overnemen: kan zodra de waarden als screenshot of tekst in de chat staan.
- Hosting (GitHub Pages / Netlify) en eventuele export/back-up van het logboek.
