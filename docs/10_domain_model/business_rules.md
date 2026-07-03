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
