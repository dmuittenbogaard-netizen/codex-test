# Naming Conventions

Dimstar gebruikt taal bewust. Naamgeving moet betekenis beschermen over business, UX, AI, API en code heen.

## Richtlijnen per context

- Business: Nederlands, domeintermen uit de Ubiquitous Language.
- Documentatie: Nederlands, één term per begrip.
- UX: Nederlands, herkenbaar voor rollen in een maakbedrijf.
- AI: Nederlands voor uitleg, vragen en adviezen aan gebruikers.
- Code: Engels, consistente vertaling van het domeinbegrip.
- Database: Engels `snake_case` wanneer later een database wordt ontworpen.
- API: Engels, stabiele resource-namen en expliciete businessacties.

## Vaste principes

- Vermijd synoniemen: gebruik `Opdracht`, niet afwisselend order, klantorder en verkooporder in Nederlandse context.
- Gebruik `Werkorder` voor uitvoerbaar productiewerk; gebruik `Opdracht` voor klantverplichting.
- Gebruik `Stuklijst` voor samenstelling en `Routing` voor bewerkingsvolgorde.
- Benoem statussen als businessfeiten, niet als technische flags.
- Revisie, vrijgave, blokkade en afwijking zijn expliciete woorden en mogen niet impliciet worden verstopt.

## Vertaalanker

Nederlandse domeintermen zijn leidend. Engelse technische namen zijn afgeleiden en mogen de businessbetekenis niet veranderen.
