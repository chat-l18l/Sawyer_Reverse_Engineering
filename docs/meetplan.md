# Eerste meting: EtherCAT naast Intera

**Onderzoeksvraag (H2):** kunnen we offline uit cyclische procesdata de door Intera gerapporteerde positie van één gewricht reconstrueren? Intera houdt tijdens deze meting de besturing. De opname dient om terugmelding te identificeren; een meelopend veld kan ook een setpoint zijn.

## Opnemen

1. **Leg de uitgangssituatie vast.** Geef de meetrun een ID. Noteer robot- en softwareversies, gewrichtsnamen, actieve bedrijfsmodus en de bestaande Intera-procedure voor het gekozen traject. Controleer met de referentiebediening de stopfunctie en de vrije bewegingsruimte.
2. **Controleer het meetpunt.** Gebruik Wireshark op een capture-interface die het bestaande verkeer daadwerkelijk ziet, bijvoorbeeld via een geschikt passief meetpunt of capture op de master. Een gewone NIC kan frames decoderen; een vrije netwerkpoort geeft niet vanzelf zicht op beide richtingen. Noteer meetpunt, richting, tijdstempelbron en gemelde pakketverliezen.
3. **Neem opstart en stilstand op.** Start de capture vóór initialisatie. Scheid configuratieverkeer van cyclische datagrammen. Noteer ontbrekende fases of richtingen in plaats van ze achteraf in te vullen.
4. **Log een herkenbaar traject.** Log Intera-tijdstempels, gewrichtsnamen, positie, snelheid en gerapporteerd koppel met hun eenheden; bewaar beschikbare setpoints apart. Laat via Intera één gekozen gewricht een kleine, begrensde beweging met stilstand en richtingswisseling uitvoeren. Log ook de overige gewrichten ter vergelijking.
5. **Maak een onafhankelijke controlerun.** Herhaal met hetzelfde gewricht en een ander verloop. Bewaar per run de onbewerkte capture (`.pcapng`), telemetrie en meetnotities bij elkaar of leg een duurzame vindplaats vast.

## Van bytes naar een toetsbare veldbeschrijving

Gebruik de eerste run om klokken uit te lijnen en kandidaatvelden te vinden. Noteer het gebruikte tijdsanker, de geschatte offset en de resterende tijdsonzekerheid. Leg per kandidaat vast: datagram, logisch adres, offset en bitbreedte, richting vanuit de master, bytevolgorde, signedness, schaal, nulpunt, eenheid en gewricht. Vermeld bij welk frame en welke telemetriemonsters een collega de vergelijking kan beginnen.

Leg **vóór** analyse van de controlerun de conversie en toegestane afwijking vast. Onderbouw die grens met de resolutie van het referentiesignaal en de tijdsonzekerheid tijdens beweging. Pas de conversie ongewijzigd toe op de controlerun; rapporteer de maximale afwijking en vergelijk stilstand en beide bewegingsrichtingen. Controleer de richting van het veld en vergelijk waar mogelijk gevraagd en gemeten gedrag. Als setpoint en feedback niet te onderscheiden zijn, blijft de veldfunctie een hypothese.

## Resultaat vastleggen

Gebruik per experiment een kort verslag met **vraag / opstelling en versies / run-ID's en bestanden / methode / resultaat en afwijkingen / conclusie / volgende toets**. Werk daarna de betreffende regel in het [onderzoeksregister](onderzoeksregister.md) bij. Ook een onbruikbare capture is een resultaat: noteer wat ontbrak en welke verandering de volgende run bruikbaar moet maken.
