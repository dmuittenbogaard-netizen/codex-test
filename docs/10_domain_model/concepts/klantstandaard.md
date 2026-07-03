# Klantstandaard

## Definitie

Een Klantstandaard is een set klantgebonden eisen, voorkeuren, afspraken of normen die automatisch als randvoorwaarde gelden voor Opdrachten, Projecten, Werkorders, Kwaliteit, Levering en Documentatie voor die Klant.

## Business Value

Klantstandaarden voorkomen dat terugkerende klantafspraken per Opdracht opnieuw moeten worden geïnterpreteerd. Zij maken kwaliteitseisen, documentatie-eisen, leverafspraken, toleranties, verpakking, certificaten en communicatieafspraken zichtbaar voordat uitvoering start. Daardoor worden fouten, herstelwerk, discussies en niet-herleidbare uitzonderingen beperkt.

## Levenscyclus

Concept → Beoordeeld → Actief → Gewijzigd → Vervangen → Historisch.

Een Klantstandaard ontstaat wanneer een klantgebonden afspraak vaker of structureel relevant is. Zij wordt actief na beoordeling en vrijgave. Wijzigingen worden als nieuwe of gewijzigde standaard vastgelegd en mogen historische Opdrachten niet stilzwijgend aanpassen.

## Eigenschappen

- Identiteit en herkenbare naam.
- Precies één Klant waarvoor de standaard geldt.
- Type standaard, bijvoorbeeld kwaliteit, documentatie, levering, verpakking, tolerantie, communicatie of certificering.
- Geldigheidsperiode en actuele status.
- Bron van afspraak, besluit of document.
- Relevante instructie, eis, voorkeur of norm.
- Verantwoordelijke eigenaar.
- Afwijkingen, uitzonderingen en goedkeuringscontext.
- Historie van wijzigingen en vervanging.

## Relaties

Klantstandaard hoort bij Klant en werkt door naar Opdracht, Project, Subproject, Werkorder, Kwaliteitscontrole, Levering en Document. De standaard is geen uitvoeringsobject, maar een randvoorwaarde die downstream zichtbaar moet zijn.

## Business Rules

- Een Klant kan meerdere Klantstandaarden hebben.
- Een Klantstandaard hoort altijd bij precies één Klant.
- Een Opdracht erft standaard de actieve Klantstandaarden van de Klant.
- Een Project erft de relevante randvoorwaarden van de Opdracht.
- Een Werkorder erft relevante instructies vanuit Project, Routing en Klantstandaard.
- Afwijking van een Klantstandaard vereist expliciete vastlegging.
- Een Klantstandaard mag historische Opdrachten niet stilzwijgend wijzigen.
- Nieuwe Klantstandaarden gelden alleen voor nieuwe Opdrachten of expliciet bijgewerkte lopende Opdrachten.
- Documentatie-eisen uit Klantstandaarden moeten zichtbaar zijn in Project en Levering.
- Kwaliteitseisen uit Klantstandaarden moeten zichtbaar zijn in Werkorder en Kwaliteitscontrole.

## Gebruikers

Relevante gebruikers zijn Sales, Accountmanager, Calculator, Engineer, Werkvoorbereider, Planner, Productieleider, Operator, Kwaliteitsmedewerker, Logistiek, Finance, Service en Directeur. Zij gebruiken Klantstandaarden om klantcontext, risico's, vrijgavecriteria en uitzonderingen correct toe te passen.

## UX

Gebruikers moeten kunnen zien welke Klantstandaarden op een Opdracht, Project, Werkorder, Kwaliteitscontrole, Levering of Documentatie-eis van toepassing zijn. De UX moet afwijkingen en ontbrekende toepassing zichtbaar maken, zonder dat dit een schermontwerp voorschrijft.

## AI

AI kan Klantstandaarden samenvatten, relevante standaarden signaleren, afwijkingen herkennen en downstream impact uitleggen. AI mag geen Klantstandaard activeren, vervangen of buiten werking stellen zonder traceerbaar besluit.

## Toekomst

Mogelijke uitbreidingen zijn classificatie per standaardtype, vergelijking tussen klanten, automatische controles op documentatie- en kwaliteitseisen en signalering van conflicten tussen klantstandaard, opdrachtbaseline en technische uitvoering.

## Design Authority Reference

**Gerelateerde documenten:** `/docs/10_domain_model/domain_reviews/project_vs_opdracht.md`, `/docs/10_domain_model/relationships.md`, `/docs/10_domain_model/business_rules.md`, `/docs/10_domain_model/lifecycle.md`, `/docs/10_domain_model/ubiquitous_language.md`, `/docs/10_domain_model/concepts/klant.md`, `/docs/10_domain_model/concepts/opdracht.md`, `/docs/10_domain_model/concepts/project.md`, `/docs/10_domain_model/concepts/werkorder.md`, `/docs/10_domain_model/concepts/document.md`, `/docs/10_domain_model/concepts/kwaliteitscontrole.md`, `/docs/10_domain_model/concepts/levering.md`.

**Status:** Foundation met vastgesteld ontwerpbesluit.
