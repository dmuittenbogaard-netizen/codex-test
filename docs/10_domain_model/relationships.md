# Relaties

Dimstar ziet relaties als businessafhankelijkheden: wat moet bekend, vrijgegeven of bewezen zijn voordat de volgende stap betrouwbaar kan beslissen.

```mermaid
erDiagram
    LEAD ||--o{ AANVRAAG : ontstaat_uit
    KLANT ||--o{ CONTACTPERSOON : heeft
    KLANT ||--o{ KLANTSTANDAARD : heeft
    KLANT ||--o{ AANVRAAG : stelt
    AANVRAAG ||--o{ OFFERTE : wordt_beantwoord_met
    OFFERTE ||--o{ OPDRACHT : wordt_geaccepteerd_als
    KLANT ||--o{ OPDRACHT : plaatst
    KLANTSTANDAARD ||--o{ OPDRACHT : geldt_als_randvoorwaarde
    OPDRACHT ||--|{ PROJECT : bevat
    PROJECT ||--o{ PROJECT : subproject
    PROJECT ||--o{ WERKORDER : bevat
    OPDRACHT ||--o{ MEERWERK : registreert
    PROJECT ||--o{ MEERWERK : veroorzaakt_of_gebruikt
    MEERWERK }o--|| OPDRACHT : blijft_herleidbaar_naar
    OPDRACHT ||--o{ FACTUUR : wordt_gefactureerd_met
    OPDRACHT ||--o{ SERVICE : blijft_herleidbaar_voor
    ARTIKEL ||--o{ STUKLIJST : heeft
    ARTIKEL ||--o{ ROUTING : heeft
    STUKLIJST ||--o{ INKOOPORDER : veroorzaakt_behoefte
    ROUTING ||--o{ WERKORDER : operationaliseert
    WERKORDER ||--o{ BEWERKING : bestaat_uit
    WERKORDER ||--o{ PRODUCTIE : wordt_uitgevoerd_in
    WERKORDER ||--o{ KWALITEITSCONTROLE : wordt_getoetst_door
    MACHINE ||--o{ PRODUCTIE : voert_uit
    RESOURCE ||--o{ PRODUCTIE : voert_uit
    PLANNING ||--o{ WERKORDER : plant
    CAPACITEIT ||--o{ PLANNING : begrenst
    VOORRAAD ||--o{ WERKORDER : voorziet
    LEVERANCIER ||--o{ INKOOPORDER : ontvangt
    INKOOPORDER ||--o{ VOORRAAD : vult_aan
    PRODUCTIE ||--o{ KWALITEITSCONTROLE : wordt_getoetst_door
    KLANTSTANDAARD ||--o{ DOCUMENT : stelt_eisen_aan
    KLANTSTANDAARD ||--o{ KWALITEITSCONTROLE : stelt_eisen_aan
    KLANTSTANDAARD ||--o{ LEVERING : stelt_eisen_aan
    MAGAZIJN ||--o{ VOORRAAD : beheert
    MAGAZIJN ||--o{ LEVERING : geeft_uit
    KWALITEITSCONTROLE ||--o{ LEVERING : geeft_vrij_voor
    LEVERING ||--o{ FACTUUR : maakt_facturatie_mogelijk
    FACTUUR }o--|| KLANT : wordt_verstuurd_naar
    LEVERING ||--o{ SERVICE : kan_leiden_tot
    DOCUMENT ||--o{ BIJLAGE : bevat
    ORGANISATIE ||--o{ VESTIGING : heeft
    ORGANISATIE ||--o{ GEBRUIKER : omvat
```

## Kernketen

Klantvraag beweegt van Lead naar Aanvraag, Offerte en Opdracht. De Opdracht ontstaat alleen na een aantoonbaar acceptatiebesluit en vormt daarna het commerciële en contractuele anker voor de geaccepteerde klantverplichting. De Opdracht bevat één of meerdere Projecten die de operationele uitvoering organiseren. Projecten kunnen Subprojecten bevatten; een Subproject is domeinlogisch een Project met een bovenliggend Project.

Werkorders hangen operationeel onder Project of Subproject. Zij worden gepland tegen Capaciteit, Machine en Resource, gevoed door Voorraad en Inkooporder, uitgevoerd als Productie, getoetst door Kwaliteitscontrole, geleverd via Magazijn en Levering, financieel afgesloten met Factuur en verbeterd via Service.

## Klantstandaarden

**Vastgesteld ontwerpbesluit:** Klantstandaarden zijn klantgebonden randvoorwaarden die doorwerken naar Opdracht, Project, Subproject, Werkorder, Kwaliteitscontrole, Levering en Documentatie.

Afwijkingen van Klantstandaarden moeten expliciet worden vastgelegd. Nieuwe of gewijzigde Klantstandaarden wijzigen historische Opdrachten niet stilzwijgend.

## Verduidelijking Opdracht en Project

**Vastgesteld ontwerpbesluit:** Opdracht is het anker voor commerciële baseline en contractuele traceerbaarheid; Project is de operationele uitvoeringseenheid. Werkorders, Planning, Inkooporders, Productie, Kwaliteitscontroles, Leveringen, Facturen en Servicecases behouden hun eigen businessbetekenis en lifecycle. Relaties met Opdracht geven context, verantwoordelijkheid en herleidbaarheid. Details zoals bewerkingen, normtijden, voorraadmutaties en certificaten lopen via de daarvoor bedoelde tussenconcepten.

**Voorlopige aanname:** interne Projecten zonder Opdracht zijn toegestaan wanneer zij expliciet als intern Project zijn gemarkeerd.

**Open vraag:** wanneer moet een operationele opsplitsing als Subproject worden vastgelegd in plaats van als werkordergroep binnen één Project?

## Projectrelaties

**Vastgesteld ontwerpbesluit:** Project is de operationele uitvoeringseenheid onder Opdracht. Iedere niet-interne Projectrelatie verwijst naar precies één Opdracht als commerciële bron. Werkorders hangen operationeel onder Project of Subproject; een Subproject is een Project met een bovenliggend Project.

Belangrijke Projectrelaties zijn Opdracht, bovenliggend Project, Subproject, Werkorder, Planning, Capaciteit, Document, Revisie, Vrijgave, Afwijking, Meerwerk, Kwaliteitscontrole, Levering, Gebruiker, Klantstandaard, Organisatie en Vestiging. Deze relaties betekenen niet overal eigendom. Opdracht blijft commerciële context; Planning, Capaciteit, Document, Revisie, Vrijgave, Afwijking, Meerwerk, Kwaliteitscontrole en Levering kunnen eigen lifecycle en verantwoordelijkheid houden.

**Voorlopige aanname:** Werkordergroep is voorlopig een ordening binnen Project of Subproject en geen zelfstandig domeinconcept.
