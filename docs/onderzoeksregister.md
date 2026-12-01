# Onderzoeksregister

De startbron is het door het team aangeleverde Sawyer-vooronderzoek. Bij de start zijn er nog geen captures, versielijsten of meetrapporten in de repository. We gebruiken daarom de volgende statussen:

- **Gerapporteerd:** het team heeft dit vastgesteld of in het vooronderzoek beschreven.
- **Hypothese:** een concrete, toetsbare verwachting voor onze Sawyer.
- **Open:** de informatie ontbreekt en er is nog geen voorkeursantwoord.
- **Geverifieerd:** er is een herleidbare bron of herhaalbare meting voor de beschreven configuratie. Vermeld bij het bijwerken van een regel de revisie, het bewijs en de grenzen van de conclusie.

| ID | Status | Bevinding of vraag | Bewijs of eerstvolgende toets |
| --- | --- | --- | --- |
| R1 | Gerapporteerd | In het vooronderzoek werkten de originele Intera SDK en ROS 1-interface; een ROS 1–ROS 2-bridge is getest. | Leg per geteste robot softwareversies, startprocedure en één referentielog vast. Noteer afzonderlijk wat met de bridge getest is. |
| R2 | Gerapporteerd | Het vooronderzoek beschrijft eigen Rethink-motioncontrollers en Series Elastic Actuators (SEA's). Het team heeft geen openbare firmware- of registerbeschrijving voor deze controllers gevonden. | Inventariseer typeaanduidingen, connectoren en printrevisies per gewricht. Gebruik Baxter als vergelijkingsmateriaal; neem geen registerindeling van Baxter over. |
| R3 | Gerapporteerd | De verbinding tussen hoofdbesturing en gewrichtscontrollers is geïdentificeerd als EtherCAT. | Leg het meetpunt, de zichtbare richtingen en een herkenbaar EtherCAT-frame vast. |
| R4 | Gerapporteerd | Het team heeft twee Sawyer-robots. Beide waren in 2025 operationeel en starten nog op. | Geef elk exemplaar een vaste lab-ID. Registreer per ID en datum afzonderlijk: opstart, beschikbare telemetrie en geslaagde referentiebeweging. |
| R5 | Gerapporteerd | De SDK-bestanden zijn gearchiveerd en de originele, versleutelde systeemschijven van beide robots zijn beschikbaar. | Inventariseer SDK-versies en documentatie in het archief; leg vast welke schijf bij welke lab-ID hoort. |
| R6 | Gerapporteerd | De [modelspecificaties](specificaties.md) noemen onder meer een Harmonic Drive-overbrenging, een optische encoder en krachtmeting per gewricht. | Koppel de modelspecificaties aan documentatie voor de aangetroffen revisies. Leg apart vast welke signalen per gewricht daadwerkelijk uitleesbaar zijn (O3). |
| H1 | Hypothese | Tijdens de opstart is via CANopen over EtherCAT (CoE) ten minste een deel van de PDO-indeling af te leiden uit SDO-verkeer. | Neem de opstart mee. Onderscheid een daadwerkelijk gelezen of geschreven mapping van een vaste indeling. Geen waargenomen SDO is geen bewijs dat CoE ontbreekt. |
| H2 | Hypothese | Cyclische procesdata bevatten een terugmeldveld dat met een vaste conversie overeenkomt met de Intera-positie van één gewricht. | Toets op twee verschillende trajecten volgens het [meetplan](meetplan.md). |
| O1 | Open | Gebruiken de drives het CiA 402-profiel, delen ervan of een eigen profiel? | Zoek bewijs voor specifieke objecten én bijbehorend toestandsgedrag. Alleen CoE of cyclisch verkeer aantreffen bevestigt CiA 402 niet. |
| O2 | Open | Wat zijn de buscyclus, de gewrichtsvolgorde, veldrichtingen, eenheden en variaties tussen revisies? | Meet timing en inventariseer de procesdata per richting, gewricht en revisie. |
| O3 | Open | Welke regelkringen draaien lokaal, welke feedback is beschikbaar en welke beveiligingen blijven actief zonder Intera? | Breng sensor, elastisch element, drive en hoofdbesturing per gewricht in kaart. Scheid gemeten koppel van een schatting; noteer de herkomst van de Intera-referentie. |
| O4 | Open | Op welke controller kan eigen firmware draaien en hoe herstellen we de referentieconfiguratie? | Identificeer processor, programmeerinterface, beschikbare documentatie en herstelmogelijkheid vóór keuze van het firmwaredoel. |
| O5 | Open | Welke versie- en configuratiegegevens zijn via de reguliere interfaces van de opgestarte robots in te zien, en sluiten die aan op het SDK-archief? | Vergelijk wat Intera per robot rapporteert met de gearchiveerde SDK-versies. Dat de robots opstarten toont niet aan dat de schijven los uitleesbaar zijn. |

## Begrippen bij het lezen van een capture

SDO's geven bij CoE toegang tot objecten, bijvoorbeeld voor configuratie. PDO's beschrijven de procesdata die cyclisch worden uitgewisseld. LRD, LWR en LRW zijn EtherCAT-datagramcommando's voor logisch lezen, schrijven of beide. Het commando alleen vertelt niet welke bytes een positie voorstellen. Een opstartopname kan gebruikte objecten laten zien, maar levert niet vanzelf de volledige objectdictionary op.

Bij een SEA zit een elastisch element in de aandrijving. Daardoor hoeven een motorzijdige meting en de gerapporteerde gewrichtshoek niet samen te vallen. Literatuur over SEA-modellering en informatie van voormalige Rethink-engineers zijn zinvolle onderzoekssporen; koppel conclusies over *deze* arm aan een revisie of meting.
