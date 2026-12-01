# Routekaart

De werkvolgorde wordt bepaald door aantoonbare resultaten. De originele Intera-opstelling blijft het vergelijkingspunt. Een geslaagde decoder voor terugmelding bewijst nog niet dat we het bijbehorende gewricht kunnen aansturen.

| Fase | Werk | Klaar wanneer |
| --- | --- | --- |
| 1. Referentie en inventaris | Beschrijf de werkende Intera-opstelling, hardware per gewricht en verbindingen. | De tweede engineer kan de referentierun herhalen en de gebruikte robot- en softwareversies aanwijzen. |
| 2. Bus en telemetrie | Neem initialisatie, stilstand en bekende beweging op; vergelijk EtherCAT met Intera. | Eén terugmeldveld is op een onafhankelijke run getoetst. Onbekende velden staan expliciet als onbekend in de mapping. |
| 3. Hardwareabstractie | Bouw een offline decoder en daarna een alleen-lezen interface voor gewrichtstoestand. Leg per signaal naam, eenheid, tijd en geldigheid vast. | Dezelfde opname levert dezelfde gewrichtstoestand op; ontbrekende of verouderde feedback wordt als zodanig gemeld. |
| 4. Firmware en motion controller | Kies op basis van de hardware-inventaris een firmwaredoel. Leg vast waar bemonstering, de regelkring, limieten en stopafhandeling draaien. Begin op een herstelbare proefopstelling met één controller. | Opstart, ontbrekende feedback, communicatieverlies en herstel zijn op de proefopstelling getest voordat de arm met eigen firmware beweegt. |
| 5. Integratie op de arm | Verifieer één gewricht met begrensde beweging; breid daarna per gewricht uit. Vergelijk gevraagde en gemeten beweging met de referentie. | Een beschreven meerassig traject is herhaalbaar; stoppen en opnieuw vrijgeven hebben aantoonbaar het bedoelde gedrag. |
| 6. ROS 2 en onderwijs | Definieer het publieke contract voor gewrichtstoestand, trajectopdrachten, annulering en fouten. Beoordeel of `ros2_control` aansluit. Lever een offline oefening en een voorbeeld voor de arm. | Een student kan de oefening zonder robot uitvoeren en een andere engineer kan via de gedocumenteerde API het referentietraject uitvoeren zonder kennis van PDO-offsets. |

## Eerst oppakken

- [ ] Geef beide Sawyers een lab-ID, koppel hun originele schijven aan die ID's en inventariseer het SDK-archief (**R4**, **R5**).
- [ ] Controleer per robot de huidige Intera-/ROS-versies en telemetrie. Leg de procedure en het resultaat van een referentietraject per getest exemplaar vast (**R1**, **O5**).
- [ ] Maak een topologieschets met controlleraanduidingen en het beoogde meetpunt (**R2**, **R3**).
- [ ] Controleer zichtbaarheid en timing op dat meetpunt, en maak de twee runs uit het [meetplan](meetplan.md) (**H1**, **H2**).
- [ ] Laat de tweede engineer de veldconversie uit het meetverslag op de controlerun toepassen; werk daarna het [register](onderzoeksregister.md) bij.

**Projectafspraak voor de implementatiefase:** alle code moet voldoen aan de nog toe te voegen teamnormen. Het vastleggen van die normen, het agentgeheugen en de agentregels is een afzonderlijke teamtaak vóór de eerste codebijdrage.
