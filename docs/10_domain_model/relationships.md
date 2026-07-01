# Relaties

Dimstar ziet relaties als businessafhankelijkheden: wat moet bekend, vrijgegeven of bewezen zijn voordat de volgende stap betrouwbaar kan beslissen.

```mermaid
erDiagram
    LEAD ||--o{ AANVRAAG : ontstaat_uit
    KLANT ||--o{ CONTACTPERSOON : heeft
    KLANT ||--o{ AANVRAAG : stelt
    AANVRAAG ||--o{ OFFERTE : wordt_beantwoord_met
    OFFERTE ||--o{ OPDRACHT : wordt_geaccepteerd_als
    OPDRACHT ||--o{ PROJECT : kan_worden_bestuurd_als
    OPDRACHT ||--o{ WERKORDER : vraagt
    PROJECT ||--o{ WERKORDER : bundelt
    ARTIKEL ||--o{ STUKLIJST : heeft
    ARTIKEL ||--o{ ROUTING : heeft
    STUKLIJST ||--o{ INKOOPORDER : veroorzaakt_behoefte
    ROUTING ||--o{ WERKORDER : operationaliseert
    WERKORDER ||--o{ PRODUCTIE : wordt_uitgevoerd_in
    MACHINE ||--o{ PRODUCTIE : voert_uit
    RESOURCE ||--o{ PRODUCTIE : voert_uit
    PLANNING ||--o{ WERKORDER : plant
    CAPACITEIT ||--o{ PLANNING : begrenst
    VOORRAAD ||--o{ WERKORDER : voorziet
    LEVERANCIER ||--o{ INKOOPORDER : ontvangt
    INKOOPORDER ||--o{ VOORRAAD : vult_aan
    PRODUCTIE ||--o{ KWALITEITSCONTROLE : wordt_getoetst_door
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

Klantvraag beweegt van Lead naar Aanvraag, Offerte en Opdracht. De Opdracht wordt technisch en operationeel vertaald naar Project, Artikel, Stuklijst, Routing en Werkorder. Werkorders worden gepland tegen Capaciteit, Machine en Resource, gevoed door Voorraad en Inkooporder, uitgevoerd als Productie, getoetst door Kwaliteitscontrole, geleverd via Magazijn en Levering, financieel afgesloten met Factuur en verbeterd via Service.
