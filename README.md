# Sawyer Reverse Engineering

We bouwen een nieuwe besturingsstack voor de Rethink Robotics Sawyer. De mechanica, actuatoren en sensoren blijven behouden. Het doel is eigen firmware en directe integratie van de motion controllers, met een ROS 2-API waarmee anderen de arm kunnen gebruiken zonder de EtherCAT-indeling van elk gewricht te kennen.

Met dit project hebben we twee doelen:

1. **Leren door te bouwen.** We passen moderne ontwikkel- en meettools toe op een echte robot en leggen onze experimenten zo vast dat een collega of student ze kan herhalen.
2. **Een werkende robot opleveren.** De arm moet via ROS 2 zijn toestand kunnen melden en een begrensde beweging kunnen uitvoeren, zonder voor de besturing afhankelijk te zijn van Intera of een ROS 1-bridge.

## Team en lectoraat

Wij zijn **Edwin en Martin**, engineers en onderzoekers bij het **Fontys Lectoraat High Tech Embedded Software (HTES)**. Het Sawyer-project valt onder dit lectoraat. Onze lector is **Teade Punter**. Hij heeft binnen Fontys twee rollen:

- **Lector High Tech Embedded Software:** hij leidt praktijkgericht onderzoek naar onder meer data engineering, digital twins, AI voor slimme systemen, robotica en cybersecurity in cyberfysieke systemen.
- **Leading lector AI for Society:** hij geeft leiding aan het *Centre of Expertise AI for Society*. Daar werken meerdere kenniskringen samen aan AI-ontwikkeling en aan de ethische, juridische en maatschappelijke aspecten daarvan (ELSA).

## Waar staan we?

Volgens ons vooronderzoek werkt de bestaande arm met Intera en ROS 1. Er is ook een ROS 1–ROS 2-bridge getest. Intera blijft voorlopig onze **meetreferentie**: wat rapporteert de originele besturing terwijl we op de interne bus meekijken? De nieuwe firmware en ROS 2-interface zijn nog niet geïmplementeerd.

**Eerste mijlpaal:** op dezelfde tijdlijn een EtherCAT-opname en Intera-gewrichtstelemetrie vergelijken. Het eerste bruikbare resultaat is één terugmeldveld dat op een tweede opname de positie van het juiste gewricht voorspelt, met bekende eenheid, richting en meetfout.

## Documentatie

| Als je wilt weten … | Begin hier |
| --- | --- |
| Wat we weten, waarop dat berust en welke vragen nog openstaan | [Onderzoeksregister](docs/onderzoeksregister.md) |
| Hoe je de eerste meting uitvoert en een veldkandidaat toetst | [Meetplan: EtherCAT naast Intera](docs/meetplan.md) |
| Hoe we van die meting naar firmware, motion control en ROS 2 komen | [Routekaart en eerstvolgende taken](docs/routekaart.md) |

Nieuw in het project? Begin met het onderzoeksregister. De eerste studentenopdracht is straks offline uitvoerbaar: reconstrueer één gewrichtssignaal uit een opname en vergelijk je resultaat met de Intera-referentie.
