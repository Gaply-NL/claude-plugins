# Gaply Partner-plugin

Werkpakket voor Gaply-implementatiepartners (zoals Webbio, Leadrs en Sterk).
De partner doet de sales en de implementatie richting de eindklant; Gaply
draait het systeem. Deze plugin geeft de agent van de partner precies de
werkstromen die daarbij horen.

## De elf skills

**Start hier:** weet je niet welke skill je nodig hebt, zeg dan gewoon
"nieuwe klant" of "wat is de volgende stap voor [klant]" — de skill
`partner-start` bepaalt waar de klant staat en wijst de weg, inclusief de
momenten waarop je op Gaply wacht.

| Skill | Wanneer |
|---|---|
| partner-start | Wegwijzer: waar staat de klant, welke skill is nu aan zet |
| partner-offerte | Offerte-PDF in partnerhuisstijl, met de eigen prijzen van de partner en het bijbehorende Gaply-pakket |
| partner-nulmeting | Aan het begin: SEO-technische nulmeting van de site (deel A, tijdens de intake) en vraag-nulmeting uit Inzichten (deel B, na de oplevering), samen in één startrapport |
| partner-contract | Na akkoord, vóór de intake: aanvraagformulier + verplichte verwerkersovereenkomst per project (en NDA per partner) aanvragen bij Gaply en de tekenronde bewaken |
| partner-intake | Na de getekende contractset: de klantcontext invullen in de projectcontext van Gaply — live vragenlijst, validatierapport in de respons, seintje aan Gaply |
| partner-contentvoorstellen | Van contentgat naar geplaatste, geverifieerde content, vanuit de vraagclusters in Inzichten |
| partner-rapportage | Maandrapportage per eindklant als PDF, op basis van onderwerpen en vraagclusters uit Inzichten, plus de contentroadmap als werkvoorraad |
| partner-focusgebieden | Later en alleen waar nodig: de verdiepende gap-analyse op één onderwerp |
| partner-livegang | Livegang voorbereiden en aanvragen — de uitvoering (sync, keys, widget) doet Gaply |
| partner-beheer | Na livegang: golden set reviewen en voorstellen indienen, beheerinstructie voor de klant, verbetercadans |
| partner-juridisch | De juridische documenten: lezen, PDF, akkoord namens je organisatie, acceptatiebewijs voor je eindklant |

## Installatie (door Gaply, per partner)

1. **MCP-koppeling**: vervang in `.mcp.json` de placeholder-URL door de echte
   Gaply MCP-server-URL. Partnergebruikers loggen in met hun eigen
   Gaply-account; hun Partnerrol bepaalt automatisch wat de agent kan.
2. **Branding**: vul `config/branding.md` in met naam, kleuren, logo en
   afzender van de partner. Leg het partnerlogo als PNG naast dat bestand.
   Zet ook het veld Vermelding van Gaply: "zichtbaar" (standaard) of "op de
   achtergrond" voor partners met wie dat is afgesproken.
3. **Prijzen**: `config/prijslijst.md` beschrijft wat de partner aan Gaply
   betaalt: de publieke pakketprijs van gaply.nl (20% korting bij een
   afspraak van 12 maanden), met de setup per project in overleg met Gaply. De partner bepaalt zelf zijn
   prijs richting de eindklant. Het bestand wordt door Gaply beheerd; de
   partner past het niet aan.

## Rolverdeling (belangrijk voor de agent)

Elk klantproject begint met een getekende contractset: het aanvraagformulier
en de verwerkersovereenkomst (verplicht, onlosmakelijk onderdeel), naast de
geheimhoudingsovereenkomst die per partner één keer wordt getekend. Gaply
zet die documenten in PandaDoc klaar; de partner levert de gegevens aan
(skill `partner-contract`). Zonder getekende set geen intake, geen project
en geen toegang.

De Partnerrol kan bewust NIET bij de broninrichting (datasources), de zoek- en
AI-instellingen en het platformbeheer. Dat is de motorkap van Gaply. Loopt een
skill daar tegenaan (403 of ontbrekende tool), dan is dat correct gedrag: meld
het bij Gaply (info@gaply.nl) in plaats van een omweg te zoeken.

### Inzichten eerst, focusgebieden later

Een traject begint met Inzichten: het beeld over de hele site, per onderwerp
en per vraagcluster. Daar stuurt de partner op, daar komen de
contentvoorstellen uit en daar gaat de maandrapportage over. Een focusgebied
is een verdieping op één onderwerp. Het wordt niet aan het begin opgezet en
volgt uit wat Inzichten laat zien.

### De klant hoeft niet in te loggen

Een partner kan Gaply op twee manieren naar de klant brengen. De klant kijkt
zelf mee in Gaply (met een eigen account), of de partner is het loket en de
klant krijgt de inzichten via de rapportage en het overleg met de partner.
Beide zijn goed. De skills gaan er daarom niet van uit dat er klantaccounts
zijn: waar een stap alleen geldt als de klant inlogt, staat dat erbij.

### Verwerker of subverwerker — waar jij staat

Wie welke rol heeft in de privacywetgeving hangt af van wie het contract met de
eindklant heeft, en dat verschilt per traject. Sluit de klant **rechtstreeks**
met Gaply, dan is Gaply verwerker en is de klant verwerkingsverantwoordelijke.
Loopt de klant **via jou** — de normale situatie in dit pakket — dan heb jij het
contract met de eindklant, ben jij zijn verwerker, en is Gaply **subverwerker**
in die keten.

Praktisch betekent dat drie dingen. De verwerkersovereenkomst die jij accepteert
is die tussen jouw organisatie en Gaply, niet die tussen jou en je klant; die
tweede blijft jouw eigen document. Jouw eindklant mag van jou verlangen dat je
aantoont onder welke voorwaarden je subverwerkers werken — daarvoor bestaat het
acceptatiebewijs. En jij bent het aanspreekpunt van die klant, ook over deze
documenten: vragen over de inhoud stel je aan Gaply, maar het antwoord geef je
zelf. De skill `partner-juridisch` beschrijft het hele pad, inclusief wie mag
tekenen en wat er in het bewijsstuk staat.

Voor de **golden set** ligt het genuanceerder: *bewerken* blijft Gaply-werk
(`golden_set.manage` is super-admin-only — de set is de antwoordsleutel),
maar *lezen en wijzigingen voorstellen* is partnerwerk, want daar is
klantkennis voor nodig. Dat loopt via de skill `partner-beheer` en de
capabilities `golden_set.read` en `golden_set.suggest`. Die bestaan in het
platform, maar Gaply kent ze per partner toe; zonder die rechten gaat het
via een export en een mail. Focusgebieden wijzig je op de testomgeving; het
overzetten naar productie doet Gaply. **De livegang zelf —
synchronisatie naar productie, API-keys, widget-configuratie — voert Gaply
uit, nooit de partner**; de skill partner-livegang bereidt voor en dient de
aanvraag in.
