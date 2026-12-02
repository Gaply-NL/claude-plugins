---
name: partner-focusgebieden
description: >-
  Verdiepende gap-analyse op één onderwerp: een focusgebied (lens) opzetten,
  doorrekenen en duiden voor een Gaply-klantproject, samen met de eindklant.
  Niet de start van een traject; dat is Inzichten (skill partner-nulmeting).
  Gebruik bij "focusgebied zetten voor [klant]", "verdiepende gap-analyse",
  "query-boom", "nieuwe gaps in het focusgebied" of als een onderwerp uit
  Inzichten een eigen, vaste meting verdient.
---

# Partner-focusgebieden (verdiepende gap-analyse)

Een focusgebied (lens) is een afgebakend thema waarbinnen Gaply dieper meet
of de website de vragen van bezoekers beantwoordt: dekking, contentgaten en
AI-zichtbaarheid, in een vaste meetreeks.

## Eerst Inzichten, dan pas een focusgebied

Een traject begint met Inzichten, niet met focusgebieden. Het beeld over de
hele site, de keuze waar je content voor maakt en de maandrapportage komen
allemaal uit Inzichten (skill `partner-nulmeting`). Zet een focusgebied pas
op als een onderwerp daar om vraagt:

- het onderwerp is groot of belangrijk genoeg voor een eigen meetreeks die
  maand op maand vergelijkbaar blijft;
- je wilt voor dat onderwerp de verdiepingsvragen van Google en de
  AI-zichtbaarheid erbij;
- de klant bakent het thema anders af dan de onderwerpen in Inzichten, en je
  wilt die afbakening zelf bepalen.

Is geen van de drie het geval, dan voegt een focusgebied niets toe aan wat
Inzichten al laat zien. Welke focusgebieden er komen, volgt uit Inzichten;
je bedenkt ze niet vooraf.

De cijfers van een focusgebied (dekking, gaten, AI-zichtbaarheid) horen niet
in de maandrapportage; die gaat over de Inzichten. Bespreek ze apart met de
klant, in het overleg of in een eigen overzicht, en noem ze altijd per
focusgebied, met de naam erbij.

## Voorbereiding (elke sessie)

1. Los eerst de juiste id's op: `resolve_path` met de klantreferentie, of
   `list_organisations` → `list_projects` → `list_environments`. Vrijwel alle
   tools willen een volledige environment-UUID; een prefix geeft stilzwijgend
   lege data.
2. Werk op de **testomgeving**. Focusgebieden aanmaken en wijzigen is op een
   productie-environment platformbreed geblokkeerd; dat is normaal gedrag,
   geen rechtenprobleem. Staat een focusgebied goed op test, meld dan bij
   Gaply (info@gaply.nl) welk focusgebied naar productie moet; het overzetten
   doet Gaply. De meting op echte bezoekersvragen loopt op productie.
3. Onzeker over je rechten: `get_my_access` toont wat je token kan.

## Werkwijze

### 1. Bepaal het focusgebied met de klant

Vertrekpunt is Inzichten (skill `partner-nulmeting`, deel B): daar zie je
over de hele site welke onderwerpen er leven en waar de meeste
onbeantwoorde vragen zitten (`get_insights_summary`, `list_insight_topics`,
`get_insight_topic_clusters`). Is die nulmeting er nog niet, doe die dan
eerst. Kies het onderwerp uit dat beeld, samen met wat de klant belangrijk
vindt: een goed focusgebied is een onderwerp waar bezoekersvragen over
bestaan, niet een onderdeel van de menustructuur.

Aanvullende input: de doelgroepen en bezoekersvragen uit de projectcontext
(`get_project_context`), wat bezoekers werkelijk doen
(`get_interaction_frequency` en `list_interaction_logs`, als er een
zoekfunctie of chat draait) en de zoekwoorden uit Google
(`get_gsc_queries`). Stel per focusgebied vast: naam, afbakening (wat hoort
er wel en niet bij) en de doelgroep.

### 2. Maak aan en reken door

- `create_lens` per focusgebied op de testomgeving.
- Bekijk vóór het doorrekenen de kosten: `preview_lens_cost`. Meld de
  inschatting aan de gebruiker bij grote aantallen.
- `refresh_lens` om membership, PAA, dekkingsjudge en AI-zichtbaarheid te
  laten draaien; volg de run via `get_run` / `wait_for_run_completion`.
- Stuur bij met handmatige includes/excludes
  (`add_lens_manual_include` / `add_lens_manual_exclude`) als de automatische
  afbakening pagina's mist of ten onrechte meeneemt.

### 3. Duid de uitkomst

- `get_lens_query_tree` toont de vraagstructuur van het focusgebied.
- `get_lens_new_gaps` en `list_query_universe` tonen waar de dekking
  tekortschiet: vragen zonder goed antwoord.
- Zet per gap-query de status met `set_gap_query_status` (nieuw, afgehandeld,
  genegeerd) zodat het overzicht schoon blijft; her-toets twijfelgevallen met
  `recheck_query_coverage`.

Bespreek de uitkomst met de klant in klanttaal: wat laat de verdieping zien
dat Inzichten nog niet liet zien, waar zitten de grootste gaten, en wat
pakken we als eerste op. De
logische vervolgstap voor de grootste gaten is de skill
`partner-contentvoorstellen`.

## Grenzen

- Alleen op de testomgeving aanmaken en wijzigen; productie alleen lezen.
- Broninrichting, zoekinstellingen en AI-instellingen zijn van Gaply. Zie je
  daar iets geks (bron valt stil, vreemde antwoorden), meld het aan Gaply in
  plaats van zelf te sleutelen — die tools heb je bewust niet.
- Verwijder geen focusgebieden van andere projecten of zonder overleg met de
  klant; `delete_lens` is onomkeerbaar voor de meetgeschiedenis.
