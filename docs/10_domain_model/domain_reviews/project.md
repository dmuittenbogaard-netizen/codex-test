---
title: Domain Review - Project
status: draft
owner: Dimstar
last_updated: 2026-07-03
version: 0.1
---

# Domain Review - Project

## 1. Waarom Project bestaat

**Vastgesteld ontwerpbesluit:** Project bestaat naast Opdracht omdat Dimstar commerciële verantwoordelijkheid en operationele uitvoering bewust scheidt. De Opdracht legt vast wat Dimstar met de klant is overeengekomen: klant, scope, prijs, leverbelofte, voorwaarden, acceptatie en commerciële wijzigingen. Het Project organiseert hoe een afgebakend deel van die verplichting daadwerkelijk wordt voorbereid, gepland, uitgevoerd, bewaakt en opgeleverd.

Zonder Project zou de Opdracht alle operationele details moeten dragen: werkorders, planning, technische voorbereiding, voortgang, documenten, afwijkingen, kwaliteitscontroles, levermomenten en dagelijkse verantwoordelijkheid. Daarmee wordt de Opdracht te zwaar en ontstaat het risico dat uitvoeringsbesluiten stilzwijgend commerciële afspraken lijken te wijzigen. Project voorkomt dat. Het maakt uitvoering bestuurbaar zonder de commerciële baseline te overschrijven.

Project is daarom de plek waar rollen als Engineer, Werkvoorbereider, Planner, Productieleider, Kwaliteitsmedewerker, Logistiek en Accountmanager elkaar operationeel vinden. Een Project geeft antwoord op de vraag: welk deel van de klantverplichting voeren we nu uit, wie bewaakt dit, wat is klaar, wat loopt risico en welke beslissingen zijn nodig om te kunnen leveren?

## 2. Definitie van Project

**Vastgesteld ontwerpbesluit:** Een Project is een operationele uitvoeringseenheid binnen een Opdracht waarmee een afgebakend deel van de klantverplichting wordt voorbereid, gepland, uitgevoerd, bewaakt en opgeleverd.

Een Project is wel:

- de operationele context voor planning, werkorders, voortgang, documenten, afwijkingen, kwaliteitscontroles, vrijgaven en levering;
- een bestuurbare eenheid met eigen verantwoordelijke, fase, status, scope en risico's;
- een vertaling van commerciële afspraken naar uitvoerbaar werk;
- een mogelijke parent van Subprojecten;
- waarschijnlijk een operationele Aggregate Root onder Opdracht.

Een Project is niet:

- geen Opdracht: het sluit geen commerciële overeenkomst en wijzigt de geaccepteerde baseline niet;
- geen los Subprojecttype: een Subproject is een Project met een bovenliggend Project;
- geen Werkorder: een Werkorder is uitvoerbaar werk, geen coördinatie-eenheid;
- geen Werkordergroep: een Werkordergroep ordent werkorders zonder eigen volledige projectverantwoordelijkheid;
- geen Planning: planning wijst tijd en capaciteit toe, terwijl Project de operationele scope bewaakt;
- geen Productie: productie is de fysieke uitvoering binnen of vanuit werkorders;
- geen Servicecase: service kan projectcontext hebben, maar behandelt nazorg, garantie of melding;
- geen automatisch Intern project: interne projecten zijn alleen Projecten zonder Opdracht wanneer zij expliciet als intern zijn gemarkeerd.

## 3. Wanneer ontstaat een Project?

**Vastgesteld ontwerpbesluit:** Voor MVP krijgt iedere Opdracht standaard minimaal één Project zodra de Opdracht voor operationele uitvoering wordt vrijgegeven. Dit standaard Project voorkomt dat werkorders direct onder de commerciële Opdracht worden bestuurd.

Een Project kan ontstaan:

- automatisch bij acceptatie of operationele vrijgave van een Opdracht;
- handmatig wanneer één Opdracht meerdere uitvoeringsdelen bevat;
- bij technische splitsing, bijvoorbeeld engineering en productie met eigen aansturing;
- bij locatie-, discipline-, productgroep- of leveringssplitsing;
- bij Meerwerk met operationele impact dat eigen voorbereiding, planning of werkorders vraagt;
- bij interne projecten, mits expliciet als intern gemarkeerd en niet vermengd met klantverplichtingen.

**Voorlopige aanname:** het aanmaken van het standaard Project mag in MVP procesmatig eenvoudig blijven, zolang duidelijk is welke Opdracht de commerciële bron is en wie operationeel verantwoordelijk is.

## 4. Wanneer gebruik je een Subproject?

**Vastgesteld ontwerpbesluit:** Een Subproject is geen apart domeinconcept, maar een Project met een bovenliggend Project. Het gebruikt dezelfde betekenis, lifecycle en basisregels als Project, maar staat lager in de operationele hiërarchie.

Een Subproject is gerechtvaardigd wanneer het onderliggende deel van het werk eigen bestuurbaarheid nodig heeft. Dat is doorgaans het geval bij een eigen planning, eigen verantwoordelijke, eigen budgetbewaking, eigen levermoment, eigen technische scope, eigen werkorders, eigen risico's of eigen klant- of locatieafspraak. Het criterium is niet omvang alleen, maar de vraag of besluitvorming op dat deel anders niet betrouwbaar kan plaatsvinden.

Je maakt geen Subproject wanneer de behoefte alleen ordening is. Als werkorders logisch bij elkaar horen omdat ze dezelfde machine, batch, module, route of week betreffen, maar geen eigen verantwoordelijke, levermoment, risico- of budgetbewaking nodig hebben, volstaat een Werkordergroep. Een Subproject introduceert governance; een Werkordergroep introduceert overzicht.

**Open vraag:** product ownership moet bepalen wanneer Subproject verplicht wordt en wanneer de keuze aan de operationeel verantwoordelijke blijft.

## 5. Project versus Werkorder

**Vastgesteld ontwerpbesluit:** Een Werkorder is geen Project.

Een Project organiseert uitvoering. Het bewaakt scope, voortgang, planning, risico's, documenten, afwijkingen, vrijgaven en verantwoordelijkheden. Het kan meerdere Werkorders bevatten en geeft samenhang aan het werk dat nodig is om een deel van de Opdracht op te leveren.

Een Werkorder is uitvoerbaar werk. Zij bevat instructies, bewerkingen, materiaalbehoefte, machines, medewerkers, normtijden, controles en registraties. Een Werkorder wordt uitgevoerd op de werkvloer of door een team. Zij mag de Projectscope niet zelfstandig wijzigen. Als uitvoerend werk buiten de scope valt, moet dit leiden tot Meerwerk, afwijking of een expliciet besluit voordat het leidend wordt.

## 6. Project versus Werkordergroep

**Voorlopige aanname:** Werkordergroep is voorlopig een ordeningsconcept binnen Project of Subproject en krijgt nog geen eigen conceptdocument. Een Werkordergroep groepeert werkorders wanneer de uitvoering logisch samenhangt, bijvoorbeeld per module, batch, productiegolf, machinegroep, locatie of leverdeel.

Groepering is voldoende wanneer dezelfde projectverantwoordelijke blijft sturen, dezelfde planning leidend blijft, risico's en budget op Projectniveau worden bewaakt en het levermoment niet zelfstandig hoeft te worden bestuurd. Een Subproject is nodig zodra het cluster eigen besluitvorming vraagt: eigen verantwoordelijke, eigen levermoment, eigen klantafspraak, eigen risico's, eigen budgetbewaking of eigen technische vrijgave.

De keuzevraag is praktisch: helpt een groep vooral om werkorders te vinden, of is een aparte operationele eenheid nodig om besluiten te nemen? In het eerste geval is Werkordergroep passend; in het tweede geval Subproject.

## 7. Projecthiërarchie

**Vastgesteld ontwerpbesluit:** De operationele hiërarchie is voor MVP:

```text
Opdracht
  → Project
      → Subproject
          → Werkorder
```

**Vastgesteld ontwerpbesluit:** MVP ondersteunt één hoofdprojectniveau en optioneel één subprojectniveau. Diepere hiërarchieën zijn toekomstig.

Te diepe hiërarchieën veroorzaken onduidelijke verantwoordelijkheid, trage rapportage en discussie over waar voortgang, risico en afwijking moeten worden vastgelegd. Rapportage blijft overzichtelijk wanneer elke laag een duidelijke businessvraag beantwoordt: Opdracht voor commerciële verplichting, Project voor operationele uitvoering, Subproject voor noodzakelijke operationele decompositie en Werkorder voor uitvoerbaar werk.

## 8. Hoofdrelaties

| Relatie | Verplicht | Aantal | Richting | Businessbetekenis | Ontwerpimplicatie |
| --- | --- | --- | --- | --- | --- |
| Opdracht | Ja, behalve intern Project | Precies één | Project → Opdracht | Commerciële bron en traceerbaarheid. | Project mag commerciële baseline niet wijzigen. |
| Bovenliggend Project | Nee | Nul of één | Subproject → Project | Maakt Subproject hiërarchisch onderdeel van Project. | Parent bepaalt context; geen diepe hiërarchie in MVP. |
| Subproject | Nee | Nul of meerdere | Project → Project | Operationele decompositie. | Zelfde concept en regels als Project. |
| Werkorder | Nee bij start, later vaak ja | Meerdere | Project → Werkorder | Uitvoerbaar werk binnen scope. | Werkorders hangen onder Project of Subproject. |
| Planning | Nee | Eén of meerdere planningsmomenten | Planning → Project/Werkorder | Tijd, volgorde en capaciteit. | Planning is eigen stuurinformatie, geen Projectstatus. |
| Capaciteit | Nee | Meerdere | Project/Werkorder → Capaciteit | Benodigde mensen, machines en tijd. | Capaciteit wordt toegewezen via planning en werkorders. |
| Document | Nee | Meerdere | Document → Project | Actuele beslis- en bewijsinformatie. | Documentstatus moet zichtbaar zijn op Project. |
| Revisie | Nee | Meerdere | Revisie → Document/Projectcontext | Beheerst wijziging in technische of beslisinformatie. | Project moet actuele revisies onderscheiden van historie. |
| Vrijgave | Nee, verplicht voor kritieke overgangen | Meerdere | Vrijgave → Project/Werkorder/Document | Besluit dat informatie of resultaat gebruikt mag worden. | Faseovergangen vragen relevante vrijgaven. |
| Afwijking | Nee | Meerdere | Afwijking → Project | Niet-conformiteit of afwijking van afspraak/eis. | Altijd herleidbaar naar Project en Opdracht. |
| Meerwerk | Nee | Meerdere | Meerwerk → Project en Opdracht | Extra scope of impact vanuit uitvoering. | Facturatiegrondslag blijft via Opdracht traceerbaar. |
| Kwaliteitscontrole | Nee, afhankelijk van scope | Meerdere | Kwaliteitscontrole → Project/Werkorder | Aantonen dat resultaat voldoet. | Gereed voor levering vereist relevante controles. |
| Levering | Nee | Eén of meerdere | Levering → Project/Opdracht | Operationele overdracht aan klant of bestemming. | Levering blijft commercieel herleidbaar naar Opdracht. |
| Gebruiker | Ja voor verantwoordelijkheid | Eén of meerdere rollen | Project → Gebruiker/Rol | Operationele eigenaar en betrokkenen. | Project heeft verantwoordelijke rol/gebruiker nodig. |
| Klantstandaard | Nee direct, vaak geërfd | Meerdere | Project → Opdracht → Klantstandaard | Geldende klantregels voor uitvoering. | Afwijkingen mogen niet stilzwijgend ontstaan. |
| Organisatie | Ja via Opdracht of intern Project | Eén | Project → Organisatie | Juridische of organisatorische context. | Nodig voor eigenaarschap en rapportage. |
| Vestiging | Nee, afhankelijk van inrichting | Nul of één primair, meerdere betrokken | Project → Vestiging | Waar uitvoering wordt aangestuurd of plaatsvindt. | Helpt planning, capaciteit en verantwoordelijkheid begrenzen. |

## 9. Klantstandaarden op Projectniveau

**Vastgesteld ontwerpbesluit:** Project erft relevante Klantstandaarden via Opdracht. De Opdracht bepaalt welke klantcontext en standaarden bij acceptatie of wijziging leidend zijn; het Project maakt zichtbaar welke daarvan operationeel gelden voor documenten, kwaliteit, verpakking, levering, toleranties, communicatie en vrijgaven.

Een Project mag Klantstandaarden niet stilzwijgend overschrijven. Projectspecifieke afwijkingen moeten expliciet worden vastgelegd, inclusief reden, verantwoordelijke, goedkeuring en impact. Projectdocumentatie, kwaliteitscontroles en levering moeten zichtbaar maken welke klantstandaarden zijn toegepast en waar bewust is afgeweken.

## 10. Meerwerk op Projectniveau

Meerwerk op Projectniveau ontstaat wanneer uitvoering leidt tot extra werk, aanvullende eisen, gewijzigde technische scope, klantbesluit, vertraging, aanvullende documentatie, extra controle of ander werk buiten de baseline. Het blijft op Opdrachtniveau wanneer de wijziging primair commercieel is en nog geen operationele decompositie vraagt.

**Vastgesteld ontwerpbesluit:** Meerwerk op Projectniveau blijft altijd herleidbaar naar Opdracht. Het kan impact hebben op Projectscope, Subprojecten, Werkorders, Planning, budgetbewaking en facturatie. Operationeel kan Meerwerk extra werkorders of een nieuw Subproject veroorzaken. Commercieel mag het pas facturabel worden wanneer de grondslag op Opdracht of wijzigingsbesluit aantoonbaar is.

## 11. Fase versus Status

**Vastgesteld ontwerpbesluit:** Projectfase en Projectstatus blijven gescheiden.

Fase beschrijft waar het Project zich bevindt in de operationele uitvoering: voorbereiding, engineering, werkvoorbereiding, gepland, in uitvoering, in kwaliteitscontrole, gereed voor levering, geleverd, afgesloten. Fase is procespositie.

Status beschrijft de toestand: concept, actief, wacht op informatie, wacht op materiaal, wacht op klant, geblokkeerd, vertraagd, gereed voor volgende stap, afgerond, gearchiveerd. Status is bestuurlijke conditie.

De scheiding voorkomt ambiguïteit. Een Project kan in werkvoorbereiding zijn en tegelijk wachten op klantinformatie. Een Project kan gepland zijn en tegelijk geblokkeerd door materiaal. Als fase en status worden vermengd, verliezen rapportages hun betekenis en worden escalaties onzichtbaar.

## 12. Levenscyclus van een Project

| Stap | Betekenis | Trigger | Verantwoordelijke rol | Toegestane volgende stappen | Relevante controles |
| --- | --- | --- | --- | --- | --- |
| Concept | Project is bedacht maar nog niet operationeel leidend. | Voorbereiding van Opdracht, intern initiatief of splitsingsvoorstel. | Accountmanager / Projectverantwoordelijke | Aangemaakt vanuit Opdracht, Gearchiveerd | Doel, scope en broncontext bekend. |
| Aangemaakt vanuit Opdracht | Project is gekoppeld aan geaccepteerde Opdracht of expliciet intern gemarkeerd. | Orderacceptatie of operationele vrijgave. | Orderadministratie / Accountmanager | In voorbereiding, Gearchiveerd | Opdracht, verantwoordelijke, minimale scope. |
| In voorbereiding | Scope, aanpak, documenten en afhankelijkheden worden verzameld. | Projectstart. | Projectverantwoordelijke | In engineering, In werkvoorbereiding, Gepland | Klantstandaarden, open informatie, risico's. |
| In engineering | Technische definitie wordt uitgewerkt of gevalideerd. | Engineeringbehoefte vastgesteld. | Engineer | In werkvoorbereiding, In voorbereiding | Revisies, maakbaarheid, technische vrijgave. |
| In werkvoorbereiding | Uitvoering wordt vertaald naar werkorders, routing en instructies. | Technische informatie voldoende. | Werkvoorbereider | Gepland, In engineering | Materiaal, instructies, kwaliteitscriteria, normtijden. |
| Gepland | Werk is ingepland in tijd en capaciteit. | Werkorders gereed voor planning. | Planner | In uitvoering, In werkvoorbereiding | Capaciteit, materiaalstatus, prioriteit, leverdatum. |
| In uitvoering | Werkorders worden uitgevoerd. | Productie- of teamstart. | Productieleider / Teamverantwoordelijke | In kwaliteitscontrole, Gepland | Vrijgegeven instructies, registratie, afwijkingen. |
| In kwaliteitscontrole | Resultaat wordt gecontroleerd tegen eisen en klantstandaarden. | Gereedmelding of controlepunt. | Kwaliteitsmedewerker | Gereed voor levering, In uitvoering | Controleplan, afwijkingen, vrijgaven, documentatie. |
| Gereed voor levering | Resultaat is operationeel gereed en mag worden geleverd na logistieke controle. | Kwaliteits- en documentvrijgave. | Logistiek / Projectverantwoordelijke | Opgeleverd, In kwaliteitscontrole | Leverdocumenten, verpakking, klantstandaarden. |
| Opgeleverd | Projectresultaat is aan klant, locatie of volgende ketenstap overgedragen. | Levering of opleveracceptatie. | Logistiek / Accountmanager | Afgesloten, In uitvoering bij herwerk | Leverbewijs, acceptatie, open restpunten. |
| Afgesloten | Geen actieve operationele verplichtingen binnen Project. | Sluitingsbesluit. | Projectverantwoordelijke / Accountmanager | Gearchiveerd, In voorbereiding bij heropening | Open werkorders, afwijkingen, meerwerk, documenten. |
| Gearchiveerd | Project blijft historisch beschikbaar. | Archiveringsbesluit of retentieproces. | Administratie | Heropening alleen via expliciet besluit | Audittrail en raadpleegbaarheid. |

```mermaid
stateDiagram-v2
    [*] --> Concept
    Concept --> Aangemaakt_vanuit_Opdracht
    Concept --> Gearchiveerd
    Aangemaakt_vanuit_Opdracht --> In_voorbereiding
    Aangemaakt_vanuit_Opdracht --> Gearchiveerd
    In_voorbereiding --> In_engineering
    In_voorbereiding --> In_werkvoorbereiding
    In_voorbereiding --> Gepland
    In_engineering --> In_werkvoorbereiding
    In_engineering --> In_voorbereiding
    In_werkvoorbereiding --> Gepland
    In_werkvoorbereiding --> In_engineering
    Gepland --> In_uitvoering
    Gepland --> In_werkvoorbereiding
    In_uitvoering --> In_kwaliteitscontrole
    In_uitvoering --> Gepland
    In_kwaliteitscontrole --> Gereed_voor_levering
    In_kwaliteitscontrole --> In_uitvoering
    Gereed_voor_levering --> Opgeleverd
    Gereed_voor_levering --> In_kwaliteitscontrole
    Opgeleverd --> Afgesloten
    Opgeleverd --> In_uitvoering
    Afgesloten --> Gearchiveerd
    Gearchiveerd --> [*]
```

## 13. Business Rules voor Project

1. Een Project hoort altijd bij precies één Opdracht, tenzij het expliciet als intern Project is gemarkeerd.
2. Een Opdracht heeft minimaal één Project voor operationele uitvoering.
3. Een Project heeft één actuele fase.
4. Een Project heeft één actuele status.
5. Projectfase en Projectstatus mogen niet dezelfde betekenis dragen.
6. Een Project moet een operationeel verantwoordelijke rol of gebruiker hebben voordat uitvoering start.
7. Een Project kan meerdere Werkorders bevatten.
8. Een Werkorder hangt voor uitvoering onder precies één Project of Subproject.
9. Een Project kan meerdere Subprojecten bevatten.
10. Een Subproject hoort altijd bij precies één bovenliggend Project.
11. Voor MVP mag een Subproject geen eigen Subproject hebben.
12. Een Project mag de commerciële baseline van de Opdracht niet wijzigen.
13. Een Project erft relevante Klantstandaarden via de Opdracht.
14. Een Project mag Klantstandaarden niet stilzwijgend overschrijven.
15. Een afwijking van een Klantstandaard op Projectniveau vereist expliciete vastlegging.
16. Afwijkingen op Projectniveau moeten herleidbaar zijn naar Project en Opdracht.
17. Meerwerk op Projectniveau moet herleidbaar zijn naar Project en Opdracht.
18. Meerwerk mag pas facturabel worden wanneer de commerciële grondslag aantoonbaar is.
19. Werkorders mogen de Projectscope niet wijzigen zonder Meerwerk, afwijking of expliciet besluit.
20. Een Project mag niet naar In uitvoering wanneer benodigde werkorders niet vrijgegeven zijn.
21. Een Project mag niet naar Gereed voor levering wanneer verplichte kwaliteitscontroles openstaan.
22. Een Project mag niet naar Opgeleverd zonder lever- of opleverbewijs waar dat voor de scope vereist is.
23. Een Project mag niet worden afgesloten zolang open Werkorders bestaan, tenzij deze bewust zijn geannuleerd of overgedragen.
24. Een Project mag niet worden afgesloten zolang open kritieke Afwijkingen bestaan zonder besluit.
25. Een Project mag niet worden afgesloten zolang operationeel relevant Meerwerk onbeoordeeld is.
26. Projecten mogen niet fysiek worden verwijderd zodra er uitvoering, documenten, afwijkingen of vrijgaven aan gekoppeld zijn.
27. Projectvoortgang wordt afgeleid uit onderliggende Werkorders, vrijgaven, afwijkingen, kwaliteitscontroles en leveringen.
28. Handmatige voortgangscorrecties moeten traceerbaar zijn met reden en verantwoordelijke.
29. Een geblokkeerd Project moet een blokkadereden, eigenaar en verwachte vervolgstap hebben.
30. Een Project dat wacht op klantinformatie moet zichtbaar maken welke informatie ontbreekt.
31. Een Project dat wacht op materiaal moet zichtbaar maken welke materiaalbehoefte of levering blokkeert.
32. Documenten met actuele beslisbetekenis moeten op Projectniveau onderscheidbaar zijn van historische documenten.
33. Een Project mag alleen worden gearchiveerd wanneer het afgesloten is of bewust als niet-actief is beëindigd.
34. Een intern Project mag niet als klantverplichting worden behandeld zonder expliciete koppeling aan een Opdracht.
35. AI mag Projecten samenvatten, risico's signaleren en voorstellen doen, maar geen kritieke status-, fase- of vrijgavewijziging zelfstandig uitvoeren.

## 14. Aggregate Root-analyse

**Voorlopige conclusie:** Project is waarschijnlijk een operationele Aggregate Root onder Opdracht.

Project is een goede Aggregate Root-kandidaat omdat het eigen identiteit, lifecycle, verantwoordelijkheid en operationele invarianten bewaakt. Binnen Project liggen regels over fase, status, scope, Subprojecten, werkordercontext, voortgang, blokkades, documenten, afwijkingen en operationele afsluiting. Deze regels kunnen niet volledig door Opdracht worden bewaakt zonder de Opdracht te zwaar te maken.

De grens van Project ligt bij operationele uitvoering. Binnen de Project-aggregate kunnen projectidentiteit, operationele scope, fase, status, verantwoordelijke, parent-child-relatie voor Subprojecten, samenvattende voortgang, blokkades, risico's en verwijzingen naar actuele operationele documenten vallen. Werkorders kunnen qua lifecycle eigen aggregates blijven, maar worden in de Projectcontext geplaatst. Afwijking, Meerwerk, Vrijgave, Document, Revisie, Planning, Capaciteit, Kwaliteitscontrole en Levering hebben eigen betekenis en lifecycle en zijn daarom vaak referenties in plaats van eigendom.

Opdracht blijft de commerciële aggregate. Project mag naar Opdracht verwijzen, maar bezit haar niet en wijzigt haar baseline niet. Het model is gezond wanneer Opdracht beslist over commerciële verplichting en Project beslist over operationele uitvoering binnen die verplichting.

## 15. Project in de UX

Wanneer een gebruiker een Project opent, moet direct duidelijk zijn wat wordt uitgevoerd, voor welke Opdracht, wie verantwoordelijk is, in welke fase het Project zit, welke status of blokkade speelt, welke werkorders openstaan, welke documenten actueel zijn, welke klantstandaarden gelden, welke afwijkingen open zijn, welk Meerwerk loopt, wat de planning is, wat risico loopt en wat al klaar is.

Dit is geen schermontwerp maar een besluitvormingsvereiste. De Accountmanager heeft klantafspraak, wijzigingsimpact, Meerwerk en leverbelofte nodig. De Engineer heeft scope, actuele revisies, technische vragen en vrijgaven nodig. De Werkvoorbereider heeft maakbaarheid, instructiestatus, materiaal en kwaliteitscriteria nodig. De Planner heeft werkorders, capaciteit, leverdatum, blokkades en prioriteit nodig. Productie heeft uitvoerbare werkorders en actuele instructies nodig. Kwaliteit heeft normen, controles, afwijkingen en vrijgaven nodig. Logistiek heeft leverstatus, verpakking, documenten en bestemming nodig. Finance heeft Meerwerk, oplevermomenten en facturatiegrondslag nodig. Directie heeft voortgang, risico, marge-impact en escalaties nodig.

## 16. Project en AI

AI kan Project ondersteunen door een projectsamenvatting te maken, risico's te signaleren, ontbrekende informatie te herkennen, voortgang te voorspellen, afwijkingen te clusteren, klantstandaarden te controleren, mogelijk Meerwerk te detecteren, planning-impact te analyseren, documentstatus te bewaken en automatische projectrapportages voor te stellen.

**Vastgesteld ontwerpbesluit:** AI adviseert en signaleert, maar wijzigt geen kritieke status, fase, vrijgave, commerciële grondslag of klantbindende afspraak zonder menselijke controle en traceerbaar besluit.

## 17. Ontwerpbesluiten

- **Vastgesteld ontwerpbesluit:** Project is de operationele uitvoeringseenheid binnen een Opdracht.
- **Vastgesteld ontwerpbesluit:** Project en Opdracht blijven gescheiden.
- **Vastgesteld ontwerpbesluit:** Iedere Opdracht krijgt minimaal één Project voor uitvoering.
- **Vastgesteld ontwerpbesluit:** Subproject is een hiërarchisch Project, geen apart concept.
- **Vastgesteld ontwerpbesluit:** Werkorders hangen onder Project of Subproject.
- **Vastgesteld ontwerpbesluit:** Project erft Klantstandaarden via Opdracht.
- **Vastgesteld ontwerpbesluit:** Project mag Klantstandaarden niet stilzwijgend overschrijven.
- **Vastgesteld ontwerpbesluit:** Meerwerk op Projectniveau blijft herleidbaar naar Opdracht.
- **Vastgesteld ontwerpbesluit:** Projectfase en Projectstatus worden gescheiden.
- **Vastgesteld ontwerpbesluit:** Voor MVP wordt hiërarchie beperkt tot Project plus optioneel Subproject.
- **Vastgesteld ontwerpbesluit:** Project bewaakt operationele voortgang, documenten, afwijkingen en verantwoordelijkheid, maar wijzigt de commerciële baseline niet.

## 18. Open ontwerpvragen

- **Open vraag:** Wanneer is een Subproject verplicht?
- **Open vraag:** Wordt Werkordergroep een formeel domeinconcept?
- **Open vraag:** Hoeveel Projecthiërarchieniveaus ondersteunen we na MVP?
- **Open vraag:** Welke rollen mogen een Project afsluiten of heropenen?
- **Open vraag:** Wanneer mag een Project zonder Opdracht bestaan als intern Project?
- **Open vraag:** Welke project-KPI's zijn MVP?
- **Open vraag:** Hoe worden projectbudget en projectmarge precies bepaald?
- **Open vraag:** Welke vrijgaven zijn minimaal verplicht per Projecttype?
- **Open vraag:** Welke governance geldt voor projectspecifieke afwijkingen van Klantstandaarden?

## 19. Design Authority Reference

### Gerelateerde documenten

- `/docs/00_governance/decision_log.md`
- `/docs/02_business_architecture/business_processes.md`
- `/docs/02_business_architecture/roles.md`
- `/docs/02_business_architecture/personas.md`
- `/docs/02_business_architecture/company_day.md`
- `/docs/10_domain_model/README.md`
- `/docs/10_domain_model/relationships.md`
- `/docs/10_domain_model/business_rules.md`
- `/docs/10_domain_model/lifecycle.md`
- `/docs/10_domain_model/ubiquitous_language.md`
- `/docs/10_domain_model/naming_conventions.md`
- `/docs/10_domain_model/domain_reviews/opdracht.md`
- `/docs/10_domain_model/domain_reviews/project_vs_opdracht.md`

### Gerelateerde concepten

Opdracht, Project, Werkorder, Meerwerk, Document, Planning, Capaciteit, Kwaliteitscontrole, Afwijking, Vrijgave, Revisie, Levering, Klant, Klantstandaard, Organisatie, Vestiging en Gebruiker.

### Gerelateerde Value Stream stappen

Order, Engineer, Prepare, Plan, Source, Make, Check, Deliver, Invoice en Service waar uitvoering, oplevering, facturatie of nazorg Projectcontext nodig heeft.

### Gerelateerde businessregels

Zie `/docs/10_domain_model/business_rules.md`, in het bijzonder de regels over Opdracht, Project, Werkorder, Meerwerk, Klantstandaarden, fase/status, traceerbaarheid, verwijdering, vrijgave en AI.

### Status

Draft.
