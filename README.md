# Sawyer Reverse Engineering

We bouwen een nieuwe besturingsstack voor de Rethink Robotics Sawyer. De mechanica, actuatoren en sensoren blijven behouden. Het doel is eigen firmware en directe integratie van de motion controllers, met een ROS 2-API waarmee anderen de arm kunnen gebruiken zonder de EtherCAT-indeling van elk gewricht te kennen.

![De Sawyer-robotarm van Rethink Robotics in een industriële opstelling](docs/images/sawyer.jpg)

*Sawyer in een industriële opstelling. Foto: [HAHN Group via Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Der_kollaborative_Roboter_Sawyer_von_Rethink_Robotics_beim_Einsatz_in_der_Industrie.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), verkleind.*

Met dit project hebben we twee doelen:

1. **Leren door te bouwen.** We passen moderne ontwikkel- en meettools toe op een echte robot en leggen onze experimenten zo vast dat een collega of student ze kan herhalen.
2. **Een werkende robot opleveren.** De arm moet via ROS 2 zijn toestand kunnen melden en een begrensde beweging kunnen uitvoeren, zonder voor de besturing afhankelijk te zijn van Intera of een ROS 1-bridge.

## Team en lectoraat

Wij zijn **Edwin en Martin**, engineers en onderzoekers bij het **Fontys Lectoraat High Tech Embedded Software (HTES)**. Het Sawyer-project valt onder dit lectoraat. Onze lector is **Teade Punter**. Hij heeft binnen Fontys twee rollen:

- **Lector High Tech Embedded Software:** hij leidt praktijkgericht onderzoek naar onder meer data engineering, digital twins, AI voor slimme systemen, robotica en cybersecurity in cyberfysieke systemen.
- **Leading lector AI for Society:** hij geeft leiding aan het *Centre of Expertise AI for Society*. Daar werken meerdere kenniskringen samen aan AI-ontwikkeling en aan de ethische, juridische en maatschappelijke aspecten daarvan (ELSA).

## Wat maakt de Sawyer bijzonder?

<img src="docs/images/sawyer.webp" alt="De rode Sawyer-robotarm met een grijper en twee ogen op het scherm" width="300">

De Sawyer is een **cobot**: de oorspronkelijke robot is ontworpen om een werkruimte met mensen te delen. Kenmerkend is de krachtterugkoppeling. De arm kan voelen hoe hard hij tegen een werkstuk drukt en kan een duw van een operator waarnemen, zodat die een handeling kan onderbreken.

De arm heeft **7 vrijheidsgraden**, een reikwijdte van **1 m** en een opgegeven draagvermogen van **4 kg**. De [modelspecificaties](docs/specificaties.md) beschrijven ook de aandrijving, de krachtmeting per gewricht en de camera’s in de kop en de pols.

Ons onderzoek richt zich op de laag van sensoren en motion controllers tot de ROS 2-API. Koppelterugmelding uit een gewricht kunnen lezen hoort daarbij. Beslissen dat een duw betekent ‘onderbreek deze taak’ is gedrag uit een hogere softwarelaag en valt voorlopig buiten het onderzoek. Ook de Intera 5-gebruikersinterface, met cameraherkenning en het via aanwijzen en klikken programmeren van gedragsbomen (*behaviour trees*), valt voorlopig buiten scope. De eigenschappen van de oorspronkelijke cobot zijn geen aangetoonde eigenschappen van onze nieuwe firmware.

## Waar staan we?

We hebben **twee Sawyer-robots**. Beide waren in 2025 operationeel en starten nog op. Of beide armen nu ook met Intera een referentietraject kunnen uitvoeren, moet per exemplaar opnieuw worden vastgesteld. We hebben de SDK-bestanden in ons archief en beschikken over de originele, versleutelde systeemschijven van beide robots. Welke versie- en configuratiegegevens de draaiende systemen via Intera beschikbaar stellen, is nog een open onderzoeksvraag.

In het vooronderzoek is ook een ROS 1–ROS 2-bridge getest. Intera blijft voorlopig onze **meetreferentie**: wat rapporteert de originele besturing terwijl we op de interne bus meekijken? De nieuwe firmware en ROS 2-interface zijn nog niet geïmplementeerd.

**Eerste mijlpaal:** op dezelfde tijdlijn een EtherCAT-opname en Intera-gewrichtstelemetrie vergelijken. Het eerste bruikbare resultaat is één terugmeldveld dat op een tweede opname de positie van het juiste gewricht voorspelt, met bekende eenheid, richting en meetfout.

## Documentatie

| Als je wilt weten … | Begin hier |
| --- | --- |
| Wat we weten, waarop dat berust en welke vragen nog openstaan | [Onderzoeksregister](docs/onderzoeksregister.md) |
| Hoe je de eerste meting uitvoert en een veldkandidaat toetst | [Meetplan: EtherCAT naast Intera](docs/meetplan.md) |
| Hoe we van die meting naar firmware, motion control en ROS 2 komen | [Routekaart en eerstvolgende taken](docs/routekaart.md) |

Nieuw in het project? Begin met het onderzoeksregister. De eerste studentenopdracht is straks offline uitvoerbaar: reconstrueer één gewrichtssignaal uit een opname en vergelijk je resultaat met de Intera-referentie.
