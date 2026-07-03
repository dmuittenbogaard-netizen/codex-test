# Klant

## Definitie

Klant is binnen Dimstar een kernbegrip in de bedrijfstaal van een maakbedrijf. Het concept bestaat om klantvraag, technische definitie, operationele uitvoering of bestuurlijke verantwoordelijkheid expliciet te maken voordat deze wordt vertaald naar systemen. Het beschrijft wat het bedrijf bedoelt, niet hoe een database dit opslaat.

## Business Value

Klant vertegenwoordigt bestuurbaarheid, overdraagbaarheid en leervermogen in de keten. Het is noodzakelijk omdat rollen alleen betrouwbaar kunnen beslissen wanneer dezelfde term overal dezelfde betekenis heeft en wanneer afspraken, afhankelijkheden en afwijkingen zichtbaar blijven.

## Levenscyclus

Het concept ontstaat wanneer de business een herkenbaar feit, besluit of object moet volgen. Het verandert door nieuwe informatie, vrijgave, revisie, uitvoering, blokkade of afsluiting. Het eindigt functioneel wanneer het geen actieve beslissing meer vraagt, maar blijft historisch beschikbaar voor traceerbaarheid en leren.

**Statussen:** Conceptueel, Actief, Gewijzigd, Geblokkeerd indien risico bestaat, Historisch.

## Eigenschappen

- Identiteit en herkenbare businessnaam.
- Eigenaar of verantwoordelijke rol.
- Doel, scope en actuele status.
- Relevante datum, prioriteit en besluitcontext.
- Afhankelijkheden, risico's en blokkades.
- Versie-, revisie- of wijzigingsinformatie waar de betekenis kan veranderen.
- Bewijsstukken, opmerkingen en leerpunten.

## Relaties

Klant hangt functioneel samen met: Contactpersoon, Aanvraag, Offerte, Opdracht, Levering, Factuur, Service. Deze relaties geven aan welke informatie moet worden overgedragen, welke besluiten afhankelijk zijn van elkaar en waar wijzigingen impact hebben in de waardestroom.

## Business Rules

- Klant heeft altijd één duidelijke businessbetekenis binnen Dimstar.
- Actieve beslissingen mogen alleen plaatsvinden op basis van de actuele, vrijgegeven betekenis van Klant.
- Historische gegevens en revisies mogen nooit stilzwijgend worden overschreven.
- Een wijziging in Klant moet impact op gerelateerde concepten expliciet maken.
- Blokkades, afwijkingen en uitzonderingen moeten zichtbaar zijn voor de rollen die downstream afhankelijk zijn.

## Gebruikers

Relevante rollen zijn afhankelijk van de plek in de keten: Sales, Accountmanager, Calculator, Engineer, Werkvoorbereider, Planner, Inkoper, Magazijnmedewerker, Productieleider, Operator, Kwaliteitsmedewerker, Logistiek, Financiële administratie, Servicemonteur en Directeur.

## UX

Gebruikers zien Klant als een herkenbaar bedrijfsobject met status, eigenaar, context, relaties, risico's en acties. De UX moet niet beginnen bij formulieren, maar bij de vraag welke beslissing de gebruiker nu betrouwbaar moet kunnen nemen.

## AI

AI kan Klant ondersteunen door context samen te vatten, ontbrekende informatie te signaleren, impact van wijzigingen te verklaren, vergelijkbare situaties te vinden, risico's te prioriteren en conceptacties of communicatie voor te stellen. AI mag de businessbetekenis niet zelfstandig wijzigen zonder traceerbaar besluit.

## Toekomst

Denkbare uitbreidingen zijn diepere traceerbaarheid, revisiebeheer, voorspellende signalering, integratie met externe systemen, digitale tweelingen en procesoptimalisatie op basis van historische patronen.

## Design Authority Reference

**Gerelateerde documenten:** `/docs/00_governance/north_star.md`, `/docs/00_governance/design_principles.md`, `/docs/00_governance/decision_log.md`, `/docs/01_foundation/philosophy.md`, `/docs/01_foundation/product_vision.md`, `/docs/01_foundation/value_stream.md`, `/docs/02_business_architecture/business_processes.md`, `/docs/02_business_architecture/roles.md`, `/docs/02_business_architecture/personas.md`, `/docs/02_business_architecture/company_day.md`.

**Gerelateerde processen:** zie de processtappen waarin Klant ontstaat, verandert of wordt gebruikt.

**Gerelateerde Value Stream stappen:** Lead, Offer, Order, Engineer, Prepare, Plan, Source, Make, Check, Deliver, Invoice en Service waar relevant.

**Gerelateerde modules:** relatiebeheer, offerte, calculatie, orderbeheer, engineering, werkvoorbereiding, planning, inkoop, magazijn, productie, kwaliteit, logistiek, finance en service waar relevant.

**Status:** Foundation.

## Aanvulling: Klantstandaarden en Opdrachten

- **Vastgesteld ontwerpbesluit:** een Klant kan meerdere Opdrachten hebben.
- **Vastgesteld ontwerpbesluit:** een Klant kan meerdere Klantstandaarden hebben.
- **Vastgesteld ontwerpbesluit:** actieve Klantstandaarden werken standaard door naar nieuwe Opdrachten en via die Opdrachten naar Projecten, Subprojecten, Werkorders, Kwaliteitscontrole, Levering en Documentatie.
- **Vastgesteld ontwerpbesluit:** afwijkingen van Klantstandaarden moeten expliciet worden vastgelegd.
- **Voorlopige aanname:** per Klant kunnen meerdere standaarden naast elkaar bestaan wanneer zij verschillende domeinen betreffen, zoals kwaliteit, documentatie of levering.
- **Open vraag:** welke rol beheert en accordeert wijzigingen in Klantstandaarden?
