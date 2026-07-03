# Domain Review: Project versus Opdracht

## Doel

Deze Domain Review legt het ontwerpbesluit vast voor de verhouding tussen Klant, Klantstandaarden, Opdracht, Project, Subproject, Werkorder en Meerwerk. Het document beschrijft business- en domeinlogica; het ontwerpt geen database, UI of technische implementatie.

## Vastgesteld ontwerpbesluit

Dimstar hanteert als hoofdstructuur:

```text
Klant
  └── Opdracht
        └── Project
              └── Werkorder
```

Met de volgende uitbreiding: een Project kan onderliggende Projecten bevatten. Zo'n onderliggend Project wordt in de bedrijfstaal Subproject genoemd, maar domeinlogisch blijft het een Project met een bovenliggende Project-relatie.

## Waarom Opdracht en Project niet hetzelfde zijn

Een Opdracht en een Project beantwoorden verschillende businessvragen. De Opdracht beschrijft welke klantverplichting Dimstar commercieel en contractueel heeft geaccepteerd. Het Project beschrijft hoe Dimstar de uitvoering organiseert om die verplichting betrouwbaar waar te maken.

Als deze begrippen worden samengevoegd, ontstaan twee problemen. De Opdracht wordt dan te zwaar omdat operationele fasering, werkverdeling, uitvoering en blokkades rechtstreeks in het commerciële object terechtkomen. Tegelijk verliest het Project zijn praktische betekenis als coördinatie-eenheid voor Engineering, Werkvoorbereiding, Planning, Productie, Kwaliteit en Levering.

## Waarom Opdracht het commerciële anker is

**Vastgesteld ontwerpbesluit:** de Opdracht is het commerciële en contractuele anker.

De Opdracht bewaart de geaccepteerde baseline: klant, scope, prijs, levertijd, voorwaarden, acceptatiebesluit, commerciële wijzigingen en facturatiegrondslag. Alle onderliggende uitvoering moet naar deze baseline kunnen verwijzen, maar mag haar niet stilzwijgend wijzigen.

Meerwerk, afwijkingen, leveringen, facturen en service moeten daarom herleidbaar blijven naar de oorspronkelijke Opdracht. Dit waarborgt dat Dimstar altijd kan uitleggen wat is afgesproken, wat is gewijzigd, wie dat heeft besloten en welke operationele gevolgen daaruit zijn ontstaan.

## Waarom Project de operationele uitvoeringseenheid is

**Vastgesteld ontwerpbesluit:** het Project is de operationele uitvoeringseenheid.

Een Project organiseert uitvoeringswerk binnen de context van een Opdracht. Het bundelt planning, technische voorbereiding, werkorders, kwaliteitsafstemming, levervoorbereiding, risico's en voortgang rond een uitvoerbaar deel van de klantverplichting.

Een Project is daarmee geen commerciële overeenkomst. Het mag de commerciële baseline van de Opdracht niet vervangen of overschrijven. Het vertaalt de Opdracht naar bestuurbare uitvoering.

## Waarom een Opdracht meerdere Projecten kan bevatten

**Vastgesteld ontwerpbesluit:** een Opdracht kan één of meerdere Projecten bevatten.

Dit is nodig wanneer één klantverplichting meerdere uitvoeringsstromen, levermomenten, technische deelresultaten, locaties, disciplines of fasen omvat. De Opdracht blijft één commerciële context, terwijl de uitvoering in meerdere Projecten bestuurbaar wordt gemaakt.

Voorbeelden zijn gefaseerde levering, een combinatie van engineering en productie, meerdere machines of modules binnen één klantorder, of service- en nazorgactiviteiten die apart moeten worden bestuurd maar commercieel onder dezelfde Opdracht blijven vallen.

## Waarom een Project meerdere Subprojecten kan bevatten

**Vastgesteld ontwerpbesluit:** een Project kan meerdere Subprojecten bevatten.

Subprojecten maken operationele decompositie mogelijk zonder een nieuwe commerciële afspraak te introduceren. Zij helpen wanneer een Project te groot, te risicovol of te multidisciplinair is om als één plannings- en opvolgingseenheid te besturen.

Een Subproject blijft onderdeel van precies één bovenliggend Project en erft de relevante context van dat Project en de bovenliggende Opdracht.

## Waarom Subproject geen apart domeinconcept hoeft te zijn

**Vastgesteld ontwerpbesluit:** Subproject is domeinlogisch een Project met een bovenliggend Project.

Subproject heeft dezelfde basisbetekenis als Project: het organiseert uitvoering. Het verschil zit niet in het soort object, maar in de positie in de hiërarchie. Een apart domeinconcept zou dubbele regels, dubbele lifecycle en onnodige terminologische complexiteit veroorzaken.

De bedrijfstaal mag de term Subproject gebruiken voor duidelijkheid, maar de domeinlogica behandelt dit als een Project met parent-relatie.

## Waarom Werkorders onder Project of Subproject vallen

**Vastgesteld ontwerpbesluit:** Werkorders hangen operationeel onder Project of Subproject.

Een Werkorder is uitvoerbaar werk voor productie, assemblage of een vergelijkbare operationele stap. De Werkorder is geen commerciële afspraak en mag de commerciële scope niet zelfstandig wijzigen.

Werkorders horen daarom bij de operationele structuur: Project of Subproject. Via die structuur blijven zij herleidbaar naar de Opdracht en Klant, inclusief relevante Klantstandaarden, kwaliteitscriteria, documentatie-eisen en levervoorwaarden.

## Meerwerk in relatie tot Opdracht, Project en Werkorder

**Vastgesteld ontwerpbesluit:** Meerwerk kan op Opdracht- of Projectniveau ontstaan, maar moet altijd herleidbaar zijn naar de oorspronkelijke Opdracht.

Meerwerk op Opdrachtniveau wijzigt of vult de commerciële baseline aan. Meerwerk op Projectniveau ontstaat vaak vanuit uitvoering: extra werk, aanvullende eisen, gewijzigde technische scope, vertraging door klantbesluit of aanvullende kwaliteits- of documentatiebehoefte. Ook dan blijft de Opdracht de commerciële referentie.

Een Werkorder mag geen commerciële scope wijzigen. Wanneer uitvoerend werk buiten de baseline valt, moet dit als Meerwerk, afwijking of expliciet besluit worden vastgelegd voordat het commercieel of operationeel leidend wordt. Meerwerk met operationele impact kan leiden tot extra Projecten, Subprojecten of Werkorders.

## Klantstandaarden

**Vastgesteld ontwerpbesluit:** een Klant kan Klantstandaarden hebben die doorwerken naar Opdrachten, Projecten, Subprojecten, Werkorders, Kwaliteitscontrole, Levering en Documentatie.

Klantstandaarden zijn randvoorwaarden. Zij kunnen eisen, voorkeuren, normen of afspraken bevatten over kwaliteit, verpakking, documentatie, materiaal, certificaten, toleranties, communicatie of levering. Afwijkingen van Klantstandaarden moeten expliciet worden vastgelegd. Nieuwe of gewijzigde Klantstandaarden wijzigen historische Opdrachten niet stilzwijgend.

## Vastgestelde ontwerpbesluiten

- **Vastgesteld ontwerpbesluit:** Klant heeft één of meerdere Opdrachten.
- **Vastgesteld ontwerpbesluit:** Klant kan meerdere Klantstandaarden hebben.
- **Vastgesteld ontwerpbesluit:** Klantstandaarden werken door naar Opdrachten, Projecten, Subprojecten, Werkorders, Kwaliteitscontrole, Levering en Documentatie.
- **Vastgesteld ontwerpbesluit:** Opdracht is het commerciële en contractuele anker.
- **Vastgesteld ontwerpbesluit:** Project is de operationele uitvoeringseenheid.
- **Vastgesteld ontwerpbesluit:** Opdracht kan meerdere Projecten bevatten.
- **Vastgesteld ontwerpbesluit:** Project kan meerdere Subprojecten bevatten.
- **Vastgesteld ontwerpbesluit:** Subproject is een Project met een bovenliggende Project-relatie.
- **Vastgesteld ontwerpbesluit:** Werkorder is uitvoeringsobject en geen commerciële afspraak.
- **Vastgesteld ontwerpbesluit:** Meerwerk kan onder Opdracht of Project worden geregistreerd.
- **Vastgesteld ontwerpbesluit:** Meerwerk blijft altijd herleidbaar naar Opdracht.
- **Vastgesteld ontwerpbesluit:** Meerwerk met operationele impact kan leiden tot extra Projecten, Subprojecten of Werkorders.

## Voorlopige aannames

- **Voorlopige aanname:** interne Projecten zonder klantopdracht blijven mogelijk wanneer zij expliciet als intern Project zijn gemarkeerd.
- **Voorlopige aanname:** niet elke Opdracht hoeft voor MVP meerdere Projecten te hebben; één standaard Project kan volstaan wanneer uitvoering eenvoudig is.
- **Voorlopige aanname:** Klantstandaarden worden bij nieuwe Opdrachten standaard toegepast op basis van de actieve standaard op het moment van acceptatie.

## Open vragen

- **Open vraag:** welke rol mag een afwijking van een Klantstandaard goedkeuren?
- **Open vraag:** wanneer wordt een lopende Opdracht expliciet bijgewerkt naar een nieuwe Klantstandaard?
- **Open vraag:** welke minimale gegevens zijn nodig om Meerwerk commercieel te accepteren voordat extra Werkorders worden vrijgegeven?
- **Open vraag:** wanneer is een Subproject nodig en wanneer volstaat een Werkordergroep binnen één Project?
