# S.V. Candia '66 Trainingsplanner: projectsamenvatting (stand december 2026)

## 1. Wat het is
- `voetbaltrainingen.html` (HTML en CSS) plus losse scripts in dezelfde map, gewone `<script src>`, geen modules. URL https://pimvanderweerd.github.io/voetbaltrainingen. Gehost op GitHub Pages, geüpload via de GitHub-browser. Vooral gebruikt op Chromebook en mobiel.
- Firebase Firestore (compat v9.23.0), project `app-voor-voetbaltrainingen`, regels open lezen en schrijven. Geen login.
- Puur vanilla JS. Laadvolgorde (niet wijzigen):
  - `app.js`: state, schermen, bibliotheek, statistieken, weekoverzicht, trainingsmodus
  - `tekenen.js`: veld, animatie, viewer, gedeelde links
  - `export.js`: GIF en MP4
  - `tactiek.js`: Tactiek/Analyse, selectie, zones, presentatie
  - `editor.js`: tekeneditor (toetsen, varianten, bewegingslijnen, slepen)
  - `formulier.js`: oefening- en trainingsformulier, `window.`-registraties, eerste render (laatste app-bestand)
  - `mp4-muxer.js`: bibliotheek, niet lezen of aanpassen
  - `firebase.js`: init, laden, opslaan, polling
- Collecties: `trainingen`, `bibliotheek` (oefeningen), `tactieken` (nieuw). Polling elke 30 seconden met `getDocs`, geen `onSnapshot`. Max. ca. 900 KB per document.
- Voorkeuren van Pim: Nederlands, beknopt, geen em-dash of en-dash, droge humor mag, eigen toon behouden.

## 2. Vaste werkafspraken
- Alleen `str_replace` of Python-vervanging (functie vervangen via accolade-teller). Nooit het hele bestand herschrijven.
- Alleen de bestanden uploaden en lezen die voor de taak nodig zijn. Na elke wijziging `node --check <bestand>.js`.
- Alle scripts delen dezelfde globale ruimte: geen dubbele `let`/`const` namen. Code die direct bij het laden draait, mag niets aanroepen uit een later bestand.
- Alle `onclick`-functies ook registreren als `window.naam = naam`.
- Datums via getFullYear/getMonth/getDate, nooit `toISOString()`. `font-family` met `'Barlow Condensed'` in JS-strings als `&apos;`.
- Werk in `/home/claude`, opleveren naar `/mnt/user-data/outputs/` met `present_files` (alleen gewijzigde bestanden). De werkmap is in een nieuwe chat leeg: Pim moet de benodigde bestanden uploaden.
- Bij "beoordeel eerst" of "leg eerst uit": niet bouwen, alleen beoordelen of uitleggen.
- Opslag van Firestore: geen `undefined` in data (altijd via `JSON.parse(JSON.stringify())`). Caches nooit op data-objecten zetten (gebruik een WeakMap).

## 3. Bestaande app (vóór de tekenmodule)
- Weekoverzicht (maandag Michel, woensdag Pim), weeknavigatie, tijdsbalk, aanwezigheid met afmeldreden, trainingsmodus (uitvoeren, detail, bewerken), statistieken per speler en reden, bibliotheek (zoeken, categorie, opmerkingen, afbeeldingen, standaardoefeningen met ⭐).
- Bibliotheek heeft bovenaan nu een keuze **Trainingen | Tactiek/Analyse**. Tabs hebben iconen 📅 📚 👥.
- Gedeelde links: `#delen=t:<trainingId>[:index]`, `#delen=o:<bibliotheekId>`, `#delen=a:<analyseId>[:situatieIndex]`. Opent een alleen-lezen scherm (geen aanwezigheid, geen notities, geen bewerkknoppen).

## 4. Tekenmodule voor oefeningen (✏️ Tekening maken in het oefeningformulier)
**Datamodel** (opgeslagen als `tekening` bij de oefening, in trainingen en bibliotheek):
`tekening = { varianten: [ { naam, tekst, veld, elementen[], frames[] } ] }`
- `veld`: `half` (440x340), `heel` (440x640, staand, doel boven en onder), `vrij` (500x400). Veldlijnen en maaistrepen zoals in Pims voorbeeldfoto.
- `elementen`: `{id, type, kleur, nr?, rot?, s?, vorm?, w?, h?}`. Types: speler (roze, groen, oranje, automatisch nummer), trainer (zwart, T), pion, pop, bal, doel (groot 1.22, middel 0.85, klein 0.49), vlak (rechthoek met formaat), zone (tactiek).
- `frames[i]`: `pos{id:{x,y}}`, `vast{balId:spelerId}` (bal plakt aan speler), `lijnen[]` (pijlen: loop, dribbel, pas, schot; per frame; `van`, `naar`, optioneel `punten[]` en `hoek`), `teksten[]` (tekst in het veld, per frame), `zones{id:{x,y,w,h}}` (alleen in tactiek, per frame), `accent[]`, `paden{id:{punten,hoek,type}}` (aanpassingen van bewegingslijnen), `uitleg`, `pauze`, `duur`.
- Oude tekeningen (zonder `varianten`, met lijnen op variantniveau) worden bij het laden door `tkNorm()` omgezet.
**Varianten**: een tekening heeft meerdere varianten, elk een eigen mini-animatie met naam en toelichting. Knoppen: + Variant (vanaf beginstand), ⧉ kopie, ✎ naam en uitleg, ⬇ opslaan, 🗑.
**Editor** (`#screen-tekening`, volledig scherm): categorieën onderin (✋ Verplaats, Spelers, Materiaal, Vlakken, Pijlen, Tekst), submenu per categorie. Draaien met het gele ↻ bolletje, geen schalen. Ongedaan maken (↩, Ctrl+Z), Delete/Backspace, pijltoetsen (2 eenheden, Shift 10), 🗑, Leeg. Framebalk met ‹ › + Frame 🗑 ▶ Speel, snelheid ½/1/2x, ⏱ beweegtijd per frame.
**Animatie**: tijdlijn in `tkCyclus/tkSegment/tkStandOp/tkFrameIdx` (start 600 ms, einde 900 ms, per frame pauze + beweegtijd). Pauze per frame automatisch uit de lengte van de uitleg (2000 ms + 60 ms per teken, max 14 s) of handmatig 3/5/8/12 s. Interpolatie met ease-in-out. Ballen die in twee frames aan dezelfde speler vastzitten, volgen die speler.
**Bewegingslijnen (nieuw model)**: tussen twee frames ontstaat vanzelf een gele lijn voor elk element dat meer dan 6 eenheden verplaatst is, getoond in het frame waar de beweging eindigt (`tkPadLijn`, `tkPadenSvg`). Speler: looplijn, speler met bal: dribbel, bal: pas. Geselecteerd tonen ze bolletjes: sleep het middenbolletje voor een buigpunt, sleep een buigpunt, tik op een buigpunt om het te verwijderen. Knoppen ⌒ Rond/hoekig, ↔ Recht, ⇄ Soort (loop/dribbel, pas/schot). De animatie volgt de gebogen lijn (`tkPadSeg`). Bewegingslijnen zijn alleen zichtbaar in de editor, nooit tijdens afspelen of in de export.
**Pijlen** (↗ Pijlen) zijn alleen nog vaste tekeningen per frame (looplijn, dribbelen, passen, schot). Ze sturen geen beweging, kunnen wel gebogen worden met dezelfde bolletjes (`punten`, `hoek`).
**Weergave in de app**: miniatuur in lijsten (foto, anders eerste frame), voorvertoning in trainingsdetail, animatie met varianten en pauze/snelheid, schermvullend (⤢, terugknop sluit het), tekening past binnen het scherm.
**Export** (⬇ Opslaan): GIF (eigen encoder met paletbepaling en deelframes, 20 fps) en MP4 (WebCodecs VideoEncoder plus mp4-muxer, 24 fps, H.264). Indeling: rode balk bovenaan met titel (en scenarionaam), veld in het midden, donkere balk onderaan met de uitleg van het huidige frame en "S.V. Candia '66". Stilstaande momenten worden samengevoegd. Opties: alle varianten achter elkaar, halve snelheid. Delen via `navigator.share` als beschikbaar. GIF getest, MP4-verpakking getest met ffmpeg, echte WebCodecs-codering moet Pim op zijn apparaat testen.

## 5. Module Tactiek/Analyse (binnen Bibliotheek)
- Drie niveaus: **analyse → situaties → scenario's**. Een scenario is een variant uit de tekenmodule. Opslag in `tactieken/{id}`: `{naam, cat, desc, situaties:[{naam, desc, scenarios:[variant]}], bijgewerkt}`.
- Overzicht met zoeken en categoriefilter (Aanvallen, Verdedigen, Omschakeling, Spelhervattingen, Teamafspraken, Wedstrijdanalyse). Analyse aanmaken, aanpassen, kopiëren, verwijderen. Situatie toevoegen, hernoemen, kopiëren, verwijderen, tekenen.
- Editor in tactiekmodus (`_tkModus='tac'`, scherm heeft class `tac`): twee teams rood (speelt omhoog) en blauw, Nederlandse rugnummers, handmatig te wijzigen (tik op geselecteerde speler). Startkeuze: heel veld met 4-3-3 (alleen bij heel veld), leeg heel, half of vrij veld. Geen trainers, pionnen, poppen of losse doelen.
- Categorieën: ✋ Verplaats, ⬚ Selecteer (tik of sleep een kader, Alle rood/blauw, kopiëren, verwijderen, samen verplaatsen), 🔴 Rood, 🔵 Blauw, ⚽ Bal, ▭ Zones (cirkel, ovaal, rechthoek; per frame; ➜ Volgend frame zet dezelfde zone ook in het volgende frame zodat hij meegroeit; verschijnt of verdwijnt met fade), ↗ Pijlen, T Tekst. ★ Accent (gele ring, per frame).
- Per frame een uitlegveld (max. twee zinnen) met automatische pauze. Klaar slaat op met zichtbare status en foutmelding, Terug waarschuwt bij niet-opgeslagen wijzigingen.
- **Presentatiemodus** (▶ bij analyse of situatie): zo groot mogelijk veld, situatiekeuze, scenariokeuze, ↺ Opnieuw, ‹ Vorig, Volgend ›, pauze, snelheid, tekst onder het veld. Toetsen: pijl rechts/links, pijl omhoog/omlaag (situatie), spatie, R, Escape. ⛶ voor browser-volledig-scherm.
- Delen: ↗ in de kop van de analyse en bij elke situatie.
- Wensen die uitdrukkelijk zijn uitgesteld: linieselectie en groepsband.

## 6. Bekende punten en beperkingen
- Firestore staat open, er is geen login. Gedeelde links verbergen alleen, ze beveiligen niets.
- Twee mensen tegelijk bewerken: laatste opslag wint.
- Onderste werkbalk heeft op smalle telefoons twee rijen. Handvatten (bolletjes) zijn klein voor een vinger.
- Verandering van veldsoort schuift alle onderdelen naar het nieuwe veld.
- Tekst per frame en pijlen starten leeg in een nieuw frame. Zones, spelers en accenten worden meegekopieerd.

## 7. Backlog (ideeën, nog niet gebouwd)
- Spraak: eigen stem per frame opnemen (opslag als subcollectie, mux in MP4), voorlezen door de browser (alleen live), cloud-stem via Apps Script.
- Handig op het veld: offline werken (service worker), scherm aan houden (wake lock), timer in trainingsmodus, training kopiëren, materiaallijst uit tekeningen, groepjes maken uit aanwezigen, evaluatie na training, afdrukken.
- Jeugdformaten (7 tegen 7, 5 tegen 5), startsituaties voor corners.
- Tekenen tijdens presenteren, QR-code bij link, Ctrl+Shift+Z.
- Filmstrip met frame-miniaturen: bewust afgewezen omdat die te veel ruimte inneemt.

## 8. Testaanpak (niet bewaard, per chat opnieuw op te bouwen)
Alle bestanden in laadvolgorde laden in jsdom (`runScripts: 'dangerously'`, scripts als `<script>`-elementen, een `window.__ev = c => eval(c)` voor toegang tot `let`-variabelen), pointer-events nabootsen door `tkPt` te vervangen en `tkDown/tkMove/tkUp` aan te roepen. Export: `@napi-rs/canvas` plus `tkSvgNaarImg` vervangen. MP4-verpakking: echte H.264-stroom uit ffmpeg door mp4-muxer en terug lezen met ffprobe. Zet dit alleen in bij grotere wijzigingen, het kost veel tokens.
