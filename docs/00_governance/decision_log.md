# Decision Log
## Opdracht als commercieel anker, Project als operationele uitvoeringseenheid

**Status:** Vastgesteld ontwerpbesluit.

**Besluit:** Dimstar onderscheidt Opdracht en Project. De Opdracht is het commerciële en contractuele anker. Projecten organiseren de operationele uitvoering binnen een Opdracht. Een Opdracht kan meerdere Projecten bevatten. Een Project kan Subprojecten bevatten. Meerwerk kan onder Opdracht of Project worden geregistreerd, maar blijft altijd herleidbaar naar de Opdracht. Klantstandaarden werken door naar onderliggende uitvoering.

**Motivatie:** Dit model ondersteunt project- en ordergestuurde maakbedrijven waarbij klantafspraken, technische uitvoering, werkorders, meerwerk en service traceerbaar moeten blijven zonder dat de Opdracht een te zwaar uitvoeringsobject wordt.

**Impact:**

- Opdracht en Project blijven aparte domeinconcepten.
- Projecten kunnen hiërarchisch worden.
- Meerwerk krijgt expliciete traceability.
- Klantstandaarden worden een nieuw domeinconcept.
- Werkorders hangen operationeel onder Project/Subproject.

**Voorlopige aanname:** interne projecten zonder Opdracht blijven mogelijk, maar moeten expliciet als intern project worden gemarkeerd.

**Open vraag:** welke governance bepaalt wanneer een lopende Opdracht actief wordt bijgewerkt met nieuwe of gewijzigde Klantstandaarden?


## Project als operationele uitvoeringseenheid

**Status:** Vastgesteld ontwerpbesluit.

**Besluit:** Dimstar definieert Project als de operationele uitvoeringseenheid binnen een Opdracht. Een Opdracht krijgt minimaal één Project. Een Project kan Subprojecten bevatten. Werkorders hangen onder Project of Subproject. Project bewaakt uitvoering, voortgang, planning, documenten, afwijkingen en operationele verantwoordelijkheid, maar wijzigt de commerciële baseline van de Opdracht niet.

**Motivatie:** Deze scheiding voorkomt dat Opdracht te zwaar wordt en maakt het mogelijk om uitvoering, planning en werkorders operationeel te organiseren zonder commerciële afspraken te overschrijven.

**Impact:**

- Project wordt een eigen domeinconcept met operationele verantwoordelijkheid.
- Project wordt waarschijnlijk een operationele Aggregate Root.
- Werkorders worden onder Project/Subproject geplaatst.
- Projecthiërarchie blijft voor MVP beperkt.
- UX, planning, documenten en voortgang worden rond Project georganiseerd.

**Voorlopige aanname:** Project is waarschijnlijk een operationele Aggregate Root onder Opdracht; Werkordergroep blijft voorlopig een ordeningsconcept.

**Open vraag:** product/domain ownership moet bepalen wanneer Subproject verplicht is, welke rollen Projecten mogen afsluiten of heropenen en welke project-KPI's MVP zijn.
