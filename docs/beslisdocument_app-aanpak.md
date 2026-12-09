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

## Nog open
- Hosting (GitHub Pages / Netlify) en eventuele export/back-up van het logboek.
