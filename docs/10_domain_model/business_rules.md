# Business Rules

## Fundament

- Iedere term heeft precies één betekenis binnen Dimstar.
- Een revisie mag nooit historische data overschrijven.
- Een downstream rol moet kunnen zien welke upstream aanname of vrijgave leidend is.
- Afwijkingen worden vastgelegd op de plek waar ze ontstaan en teruggekoppeld naar de plek waar toekomstige beslissingen verbeteren.

## Commercieel

- Een opdracht moet altijd gekoppeld zijn aan precies één klant.
- Een offerte kan meerdere revisies hebben.
- Een opdracht ontstaat alleen uit een expliciet geaccepteerde offerte of gelijkwaardig acceptatiebesluit.
- Een opdracht mag niet fysiek worden verwijderd; zij blijft historisch beschikbaar voor traceerbaarheid.
- Scope, prijs, levertijd en voorwaarden vormen samen de commerciële baseline.
- Historische commerciële afspraken van een opdracht mogen niet stilzwijgend worden overschreven.
- Fase en status van een opdracht hebben verschillende betekenissen en mogen niet worden vermengd.
- Meerwerk moet altijd herleidbaar zijn naar een opdracht.
- Afwijkingen moeten altijd herleidbaar zijn naar een opdracht of uitvoeringsobject binnen de opdracht.

## Technisch en operationeel

- Productie mag alleen werken met vrijgegeven technische informatie.
- Een werkorder hoort altijd bij precies één opdracht of projectcontext.
- Een werkorder mag pas starten wanneer materiaal, instructie, routing en kwaliteitscriteria voldoende beschikbaar zijn.
- Een stuklijst beschrijft wat nodig is; een routing beschrijft hoe het gemaakt wordt.
- Capaciteit is begrenzend voor planning en mag niet worden genegeerd door lokale prioriteit.

## Inkoop, voorraad en kwaliteit

- Een inkooporder moet herleidbaar zijn naar behoefte, voorraadstrategie of werkorder.
- Voorraad die kwaliteitsmatig geblokkeerd is, is niet vrij beschikbaar.
- Een kwaliteitscontrole hoort altijd bij een productiehandeling, ontvangst, vrijgave of leveringsvoorwaarde.
- Levering mag alleen plaatsvinden wanneer kwaliteit en logistiek vrijgave geven.

## Financieel en leren

- Facturatie moet gebaseerd zijn op orderafspraken, levering, mijlpalen of aantoonbaar meerwerk.
- Service-informatie moet terugstromen naar Sales, Calculatie, Engineering, Werkvoorbereiding en Kwaliteit.
- Een opdracht kan operationeel en financieel afgerond zijn terwijl service, garantie of nazorg nog actief is.
- AI mag signaleren, samenvatten en voorstellen, maar bedrijfsregels niet stilzwijgend wijzigen.

## Opdracht, Project, Subproject, Werkorder, Meerwerk en Klantstandaard

- Een Opdracht hoort altijd bij precies één Klant.
- Een Klant kan meerdere Klantstandaarden hebben.
- Een Klantstandaard hoort altijd bij precies één Klant.
- Een Opdracht erft standaard de actieve Klantstandaarden van de Klant.
- Een Project erft de relevante randvoorwaarden van de Opdracht.
- Een Werkorder erft relevante instructies vanuit Project, Routing en Klantstandaard.
- Een Subproject is altijd onderdeel van precies één bovenliggend Project.
- Een Project kan niet bestaan zonder Opdracht, tenzij het expliciet als intern Project is gemarkeerd.
- Meerwerk moet altijd herleidbaar zijn naar een Opdracht.
- Meerwerk op Projectniveau moet ook herleidbaar blijven naar de bovenliggende Opdracht.
- Een Werkorder mag geen commerciële scope wijzigen zonder Meerwerk.
- Afwijking van een Klantstandaard vereist expliciete vastlegging.
- Een Klantstandaard mag historische Opdrachten niet stilzwijgend wijzigen.
- Nieuwe Klantstandaarden gelden alleen voor nieuwe Opdrachten of expliciet bijgewerkte lopende Opdrachten.
- Een Project organiseert uitvoering, maar is niet de commerciële overeenkomst.
- Een Opdracht bewaart de commerciële baseline.
- Projecten mogen de commerciële baseline niet overschrijven.
- Subprojecten mogen alleen bestaan binnen de context van een Project.
- Werkorders zijn uitvoerbaar werk en geen contractuele eenheid.
- Documentatie-eisen uit Klantstandaarden moeten zichtbaar zijn in Project en Levering.
- Kwaliteitseisen uit Klantstandaarden moeten zichtbaar zijn in Werkorder en Kwaliteitscontrole.
- Een Opdracht bevat één of meerdere Projecten zodra uitvoering operationeel bestuurd moet worden.
- Een Project kan meerdere Werkorders bevatten.
- Een Project kan meerdere Subprojecten bevatten.
- Een Subproject is domeinlogisch een Project met een bovenliggende Project-relatie.
- Meerwerk met operationele impact kan leiden tot extra Projecten, Subprojecten of Werkorders.

## Project als operationele uitvoeringseenheid

- **Vastgesteld ontwerpbesluit:** Een Project hoort altijd bij precies één Opdracht, tenzij het expliciet als intern Project is gemarkeerd.
- **Vastgesteld ontwerpbesluit:** Een Opdracht heeft minimaal één Project voor operationele uitvoering.
- **Vastgesteld ontwerpbesluit:** Een Project kan meerdere Werkorders en meerdere Subprojecten bevatten.
- **Vastgesteld ontwerpbesluit:** Een Subproject is een Project met precies één bovenliggend Project.
- **Vastgesteld ontwerpbesluit:** Voor MVP ondersteunt Dimstar één hoofdprojectniveau en optioneel één subprojectniveau.
- **Vastgesteld ontwerpbesluit:** Een Project mag de commerciële baseline van de Opdracht niet wijzigen.
- **Vastgesteld ontwerpbesluit:** Een Project erft relevante Klantstandaarden via Opdracht en mag deze niet stilzwijgend overschrijven.
- **Vastgesteld ontwerpbesluit:** Afwijkingen en Meerwerk op Projectniveau moeten herleidbaar zijn naar Project en Opdracht.
- **Vastgesteld ontwerpbesluit:** Werkorders mogen de Projectscope niet wijzigen zonder Meerwerk, afwijking of expliciet besluit.
- **Vastgesteld ontwerpbesluit:** Projectvoortgang wordt afgeleid uit onderliggende Werkorders, vrijgaven, afwijkingen, kwaliteitscontroles en leveringen.
- **Vastgesteld ontwerpbesluit:** Projecten mogen niet fysiek worden verwijderd zodra er uitvoering, documenten, afwijkingen of vrijgaven aan gekoppeld zijn.
- **Voorlopige aanname:** Project is waarschijnlijk een operationele Aggregate Root onder Opdracht.
- **Open vraag:** product/domain ownership bepaalt wanneer Subproject verplicht is en of Werkordergroep een formeel domeinconcept wordt.
