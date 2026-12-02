---
name: partner-rapportage
description: >-
  Maandelijkse zoek- of chatrapportage per Gaply-eindklant op basis van de
  Inzichten (onderwerpen en vraagclusters), als PDF in de huisstijl van de
  eindklant met de partner als afzender, plus een begeleidende mail en de
  contentroadmap als werkvoorraad voor de partner. Gebruik bij
  "maandrapportage", "zoekrapportage", "rapportage voor [klant]", "hoe
  presteert de zoekfunctie" of "maandelijkse update naar de klant".
---

# Partner-rapportage (maandelijks)

De eindklant ziet elke maand hoe de zoekfunctie of de chat presteert, over
welke onderwerpen bezoekers vragen, welke vraagclusters een goed antwoord
krijgen en waar een antwoord nog ontbreekt. De partner is afzender. Of het
rapport "in samenwerking met Gaply" vermeldt, staat in `config/branding.md`
(veld Vermelding van Gaply).

Dit is dezelfde opbouw en rekenwijze als de maandrapportage die Gaply zelf
voor zijn directe klanten maakt, zodat een klant via een partner hetzelfde
beeld krijgt als in de app.

## Twee harde regels (lees eerst)

1. **Antwoordkwaliteit meet je via de Inzichten, op onderwerpen en
   vraagclusters, en altijd over beoordeelde clusters.** Een vraagcluster
   bundelt vragen met dezelfde bedoeling; het label is het oordeel van de
   beoordelaar: `covered` (goed antwoord), `partial` (deels), `gap` (geen
   antwoord), `none` (nog niet beoordeeld). Reken verhoudingen alleen over
   beoordeelde clusters (covered + partial + gap) en zeg erbij dat nog niet
   alle clusters beoordeeld zijn. Vul niet-beoordeelde clusters nooit in met
   een geschat of voorlopig label (`provisionalLabel` is geen oordeel). Houd
   "geen antwoord" (gap) en "geen goed antwoord" (gap + partial) strikt uit
   elkaar. Gebruik de standaarddrempels van de omgeving (geef geen
   `minVisitorOccurrences` of `minImpressions` mee), zodat de cijfers gelijk
   zijn aan wat in de app staat. Focusgebieden, KB-dekking per focusgebied en
   AI-zichtbaarheid per focusgebied horen niet in de maandrapportage.
2. **Geen cijfer dat niet uit een tool-respons komt, en alleen werkelijk
   gestelde vragen van bezoekers en echte zoektermen uit Google.**
   Gegenereerde vraagsets (zoals 'Mensen vragen ook') zijn geen gestelde
   vragen. Een leeg of misleidend rapport is schadelijker dan geen rapport.

## Stap 0 — Klant, kanaal en huisstijl

1. Los de id's op (`resolve_path` of de lijst-tools) en gebruik volledige
   environment-UUID's; met een prefix geven de meeste tools stilzwijgend lege
   data terug.
2. **Kanaal** met `get_gap_sources`: draait `site_search` met verkeer, dan
   een zoekrapportage. Staat die op `available: false` met reden "geen
   zoekintegratie actief" en heeft `chat` wel interacties, dan een
   chatrapportage. Rapporteer nooit een leeg kanaal.
3. **Huisstijl van de eindklant** (merkkleur als hex, lichte en diepe
   variant, logo): haal die eerst uit de projectcontext
   (`get_project_context`). Ontbreekt iets, haal het dan van de website van
   de klant. Verzin geen kleuren. De afzenderbranding van de partner komt uit
   `config/branding.md`.
4. **Logo.** Gebruik het echte logo zoals het in de header van de klantsite
   staat, nooit een losse icoon-afbeelding met een zelfgetypt woordmerk.
   Staat het logo als inline SVG in de header, knip die SVG dan uit de HTML
   van de homepage. Embed het logo als data-URI
   (`data:image/svg+xml;base64,...` of een PNG-data-URI), zodat de PDF geen
   externe afbeeldingen nodig heeft. Kies de hoogte op de vorm: een staand
   logo rond 64 tot 72 px, een liggend logo rond 56 tot 66 px. Kun je het
   echte logo niet ophalen, vraag het dan de gebruiker; maak geen rapport met
   een vervangend logo.

## Stap 1 — Weigeren bij te weinig data

- Is er verkeer in de periode? `list_interaction_logs` met
  `aggregates.total`.
- Zijn er Inzichten? `get_insights_summary(environmentId, from, to)`:
  `questionsAsked` groter dan 0 en `clusterCounts` met beoordeelde clusters.

Geen verkeer: geen rapport, meld wat er ontbreekt. Wel verkeer maar nog geen
beoordeeld cluster of geen onderwerpen (`list_insight_topics` leeg): overleg
met de gebruiker of een bereik-only rapport zin heeft.

## Stap 2 — De cijfers

Periode: de volledige vorige kalendermaand, vergeleken met de maand ervoor.
Bij de eerste rapportage is de nulmeting (skill `partner-nulmeting`) het
vergelijkingspunt; is er ook geen nulmeting, noem het dan "eerste volledige
maand". Via import aangevulde maanden hebben geen resultaat- of
kwaliteitsdata en zijn geen geldige vergelijkingsbasis; benoem dat.

**Bereik.** `list_interaction_logs(channel, dateFrom, dateTo, limit=1)` →
`aggregates.total` en `empty`; het aandeel zonder resultaat is
`empty / total`. Ook per week voor de verloopgrafiek; het maandtotaal is het
kerncijfer. Bij chat zijn veel korte beurten ("ja", "nee") geen inhoudelijke
vraag; leg dat uit en leun voor de kwaliteit niet op het aandeel zonder
resultaat.

**Inzichten.** Alle aanroepen met `from` en `to` van de rapportmaand en zonder
drempelparameters:
- `get_insights_summary`: `questionsAsked`, `clusterCounts` (covered,
  partial, gap, none, total), `gapsResolvedSincePreviousPeriod` en
  `questionsWithoutTopic.notIngested` (vragen die nog verwerkt worden).
- `list_insight_topics`: per onderwerp `askedCount` en `clusterCoverage`
  (covered, partial, gap, none), plus de groep Overig (nog niet ingedeeld).
- Rekenregels:
  - aandeel van een onderwerp = askedCount van het onderwerp gedeeld door de
    som van askedCount over alle onderwerpen zonder Overig ("van de vragen
    die aan een onderwerp zijn toegewezen");
  - beoordeeld in een onderwerp = covered + partial + gap; schrijf "X van de
    Y beoordeelde vraagclusters heeft geen antwoord" met gap als X, en noem
    partial apart als "gedeeltelijk antwoord";
  - kerncijfer antwoordkwaliteit = som covered gedeeld door som (covered +
    partial + gap) over alle onderwerpen zonder Overig, met de absolute
    aantallen erbij;
  - "het best afgedekt" gaat over het hoogste aandeel goed, niet over het
    grootste aantal; controleer elke vergelijking met een rekensom.
- `get_insight_topic_clusters(environmentId, topicId "alle", from, to,
  topQuestions 0)`: de meest gestelde vraagclusters (canonicalText,
  askedCount, label). Bij een omgeving met veel zoektermen uit Google en
  weinig bezoekersvragen mag je `source: "visitors"` meegeven; noem dat dan
  in "Over deze rapportage".
- `list_missing_content(environmentId, from, to, limit 15)`: vraagclusters
  zonder goed antwoord (gap), met onderwerp, askedCount en `improvement`.
  Deels beantwoorde clusters vind je met `get_insight_topic_clusters` en
  `label: "partial"`.
- Elke vraag in het rapport of de mail is één vraagcluster uit de app. Tel
  twee clusters nooit op tot één "vraag"; noem ze apart ("52 en 49 keer, in
  twee clusters"). Een losse zoekterm met onduidelijke bedoeling noem je
  zoals hij is, met "vermoedelijk" als je de bedoeling invult.
- Is een hoofdvraag goed beantwoord, kijk dan of varianten ervan nog als gap
  of partial in de lijsten staan, en noem dat.
- Ruis eruit: wartaal en toetsenbordreeksen, korte gespreksbeurten,
  testvragen, persoonsnamen. Een cluster waarvan de toelichting van de
  beoordelaar duidelijk over iets anders gaat dan de vraag, noem je in de
  werkvoorraad (stap 3) als "eerst nalopen".

**Wat er is gedaan.** Doorgevoerde contentvoorstellen
(`proposalsImplemented` uit `get_metrics_trend(environmentId)`, alleen als
datumlijst) en `gapsResolvedSincePreviousPeriod` ("N vraagclusters minder op
de lijst zonder antwoord dan vorige maand").

**Verbruik.** Alleen als dat met de klant is afgesproken: `get_cost_overview`
voor het verbruiksoverzicht op projectniveau, beknopt en zonder interne
kosten- of prijsafspraken.

## Stap 3 — De contentroadmap (werkvoorraad voor de partner)

Uit `list_missing_content` (gap) en `get_insight_topic_clusters` met
`label: "partial"`, zonder de ruis uit stap 2. Rangschik op aantal keer
gesteld, gewogen naar ernst: `askedCount` × 2 bij gap, × 1 bij partial. Neem
de tien hoogste, met het onderwerp erbij. Gebruik het `improvement`-veld als
aanbeveling; is dat leeg of klopt het niet met de vraag, schrijf dan alleen
wat er gevraagd wordt en dat er nog geen goed antwoord is. Verzin geen
aanbevelingen.

Deze roadmap is het werk dat de partner met de klant kan oppakken (skill
`partner-contentvoorstellen`). Lever hem apart aan de gebruiker, niet in het
klantrapport. Het rapport bevat alleen de korte lijst "Waar nog een goed
antwoord ontbreekt" (stap 4). Wil de partner de roadmap met de klant delen,
dan als eigen overzicht naast het rapport.

## Stap 4 — Bouw het rapport (PDF)

Bouw het rapport als HTML, print-klaar op A4, in de huisstijl van de
eindklant, en lever het op als **PDF**. De klant krijgt nooit het
HTML-bestand. Bovenaan de CSS staat één blok met de klantvariabelen
(merkkleur, lichte en diepe variant, signaalkleur, logo, logohoogte); alleen
dat blok wisselt per klant. Labels krijgen een kleur: goed groen, deels
oranje, geen antwoord rood, nog niet beoordeeld grijs.

**PDF maken.** Zet in de CSS `@page{size:A4;margin:14mm 12mm}`,
`h2{break-after:avoid-page}` en `table,tr{break-inside:avoid}`, zodat een kop
of tabelkop nooit los onderaan een pagina staat. Print met
`google-chrome --headless --no-sandbox --no-pdf-header-footer
--print-to-pdf=<pad>.pdf file://<pad>.html` (of `chromium`). Render de
pagina's met `pdftoppm -r 60 -png` en bekijk ze: logo zichtbaar en scherp,
geen afgesneden tabellen, geen lege pagina's.

Bestandsnaam: `<Klantnaam> zoekrapportage <maand> <jaar>.pdf` (of
`chatrapportage`).

Secties, in deze volgorde:

1. **Kop** met klantlogo, afzender ("door [partner]", met de vermelding van
   Gaply volgens `config/branding.md`), periode en omgeving
2. **In het kort**, vier of vijf zinnen, verhalend: bereik, de grootste
   onderwerpen, de antwoordkwaliteit, wat goed gaat en waar het grootste gat
   zit, met de ene opvallende observatie van de maand
3. **Kerncijfers**, vier stuks: aantal zoekopdrachten of chatgesprekken,
   aandeel met resultaat, aandeel zonder resultaat (met de vorige maand
   ernaast of "eerste volledige maand"), en het aandeel beoordeelde
   vraagclusters met een goed antwoord (met "X van Y beoordeeld" en "N minder
   op de lijst zonder antwoord dan vorige maand")
4. **Wat er sinds vorige maand is gedaan**, met datums
5. **Verloop over de maand**: de weekgrafiek van volume met en zonder
   resultaat
6. **Onderwerpen**: tabel per onderwerp, gesorteerd op aantal vragen, met
   vragen, beoordeelde clusters, goed, deels, geen antwoord en een gekleurde
   balk; daaronder Overig. Bij veel kleine onderwerpen de acht grootste en de
   rest samen als "Overige onderwerpen (n)"
7. **Meest gestelde vraagclusters**: top 10 met aantal keer gesteld en label
8. **Waar nog een goed antwoord ontbreekt**: hoogstens zes vraagclusters (gap,
   of deels met veel volume), gesorteerd op aantal, met onderwerp en aantal;
   geen aanbevelingen
9. **Verbruik**, alleen als dat met de klant is afgesproken
10. **Over deze rapportage**: één korte alinea met de bron, hoe onderwerpen en
    vraagclusters werken, hoeveel clusters beoordeeld zijn, of er zoektermen
    uit Google meetellen en hoeveel vragen nog verwerkt worden

Voeg geen cijfers toe: het rapport werkt omdat het weinig getallen heeft en
die goed uitlegt. Toon: zakelijk Nederlands, geen marketingtaal, tegenvallers
gewoon benoemen met de verklaring erbij, geen gedachtestrepen (gebruik
komma's, dubbele punten, haakjes of een nieuwe zin), datums als "1 t/m 5
juli".

## Stap 5 — Oplevering

Lever aan de gebruiker:

1. **De PDF.**
2. **Een concept voor de begeleidende mail**, die de partner zelf verstuurt,
   met deze opbouw:
   - "Hoi [voornaam]," en "Hierbij de zoekrapportage over [maand]." (of
     chatrapportage);
   - **In het kort**: twee of drie bullets met een vetgedrukt kopje
     (Zoekgebruik of Gebruik, en Antwoorden);
   - **Waar de vragen over gaan**: één zin uitleg ("We groeperen alle vragen
     in onderwerpen en vraagclusters. Dat laat goed zien waar de vraag zit en
     waar nog een antwoord ontbreekt.") en drie tot vijf bullets met een
     vetgedrukte kernzin: de grootste onderwerpen, wat goed is afgedekt (met
     de grootste cluster), wat beter kan en waar het grootste gat zit, met
     aantallen;
   - een alinea "Let op:" over de meetbeperking (nog niet alles beoordeeld of
     verwerkt) en de logische eerste stap;
   - "Laat het gerust weten als je het rapport samen wilt doorlopen.", "Zie
     bijlage." en de afsluiting uit `config/branding.md` (Standaard
     ondertekening).
3. **De contentroadmap** uit stap 3, als werkvoorraad voor de partner.

Verstuur nooit zelf iets naar de eindklant.

## Grenzen

- Nooit zelf versturen; de partner verstuurt.
- Antwoordkwaliteit alleen over beoordeelde vraagclusters, met de
  standaarddrempels van de omgeving; nooit een voorlopig label als oordeel.
- Geen focusgebieden, KB-dekking of AI-zichtbaarheid per focusgebied in
  rapport of mail.
- De klant krijgt alleen de PDF, nooit het HTML-bestand.
- Huisstijl en logo van de eindklant website-getrouw; niet zelf verzinnen.
- Interne Gaply-kosten of prijsafspraken horen niet in een klantrapport;
  alleen het verbruiksoverzicht op projectniveau, indien afgesproken.
