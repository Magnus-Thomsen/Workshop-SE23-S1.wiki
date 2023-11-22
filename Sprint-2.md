### Kravspecifikation
| Krav ID | Navn                     | Beskrivelse                                                                                                                                                                                                                                                                                   |
|---------|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| F01     | Tilføjelse af bygning    | Det skal være muligt at tilføje en bygning til systemet. En bygning er kendetegnet ved et unikt navn,                                                                                                                                                                                         |
| F02     | Fjernelse af bygning     | Det skal være muligt at fjerne en bygning fra systemet, hvorved sensorer og aktuatorer associeret med bygningen også fjernes.                                                                                                                                                                 |
| F03     | Tilføjelse af sensor     | Det skal være muligt at tilføje en sensor til systemet og associere denne med en bygning. En sensor er kendetegnet ved et unikt navn, en type (CO2/Temperatur) og dens nuværende værdi. Værdien er indtil videre bare en dummyværdi, da der i dette system ikke skal interfaces mod hardware. |
| F04     | Fjernelse af sensor      | Det skal være muligt at fjerne en given sensor fra systemet, hvorved den fjernes fra den bygning som den er associeret med.                                                                                                                                                                   |
| F05     | Tilføjelse af aktuator   | Det skal være muligt at tilføje en aktuator til systemet og associere denne med en bygning. En aktuator er kendetegnet ved et unikt navn, en type (kun ventilation indtil videre), og dens nuværende setpunkt.                                                                                |
| F06     | Ændring af aktuatorværdi | Det skal være muligt at ændre setpunkts-værdien for en aktuator.                                                                                                                                                                                                                              |
| F07     | Hent aktuatorværdi       | Det skal være muligt at udlæse setpunktsværdien for en given aktuator.                                                                                                                                                                                                                        |
| F08     | Hent sensorværdi         | Det skal være muligt at udlæse værdien for en given sensor.                                                                                                                                                                                                                                   |
| F09     | Liste over bygninger     | Det skal være muligt at hente en liste over bygninger der er tilføjet til systemet.                                                                                                                                                                                                           |
| F10     | Liste over aktuatorer    | Det skal være muligt at hente en liste over aktuatorer associeret med en given bygning.                                                                                                                                                                                                       |
| F11     | Liste over sensorer      | Det skal være muligt at hente en liste over sensorer associeret med en given bygning.                                                                                                                                                                                                         |
| F11     | Fjernelse af Aktuator    | Det skal være muligt at fjerne en given aktuator fra systemet, hvorved den fjernes fra den bygning som den er associeret med                                                                                                                                                                  |
### Noun/Verb Analyse

| Verb         | Noun              |
|--------------|-------------------|
| Repræsentere | bygning           |
| Associeret   | sensorer          |
| Oversigt     | aktuator          |
| Læs          | system            |
| Mål          | Co2 sensor        |
| Tilføj       | Temperatur sensor |
| Fjern        |                   |

### CRC Kort

| Bygning Handler                                              |                        |
|--------------------------------------------------------------|------------------------|
| **Ansvarsområde**                                            | **Samarbejdspartnere** |
| Lave en oversigt over bygninger                              | Bygning                |
| Tilføj Bygning                                               |                        |
| Fjern Bygning                                                |                        |

| Bygning                                                      |                        |
|--------------------------------------------------------------|------------------------|
| **Ansvarsområde**                                            | **Samarbejdspartnere** |
| Holde styr på hvilket sensorer der er tilknyttet bygningen   | Sensor                 |
| Holde styr på hvilket aktuatorer der er tilknyttet bygningen | Aktuator               |
| Tilføj sensorer og aktuatorer til bygning                    |                        |
| Fjern sensorer og aktuatorer fra bygning                     |                        |

| Sensor              |                        |
|---------------------|------------------------|
| **Ansvarsområde**   | **Samarbejdspartnere** |
| Læs data fra sensor |                        |

| Co2 Sensor              |                        |
|-------------------------|------------------------|
| **Ansvarsområde**       | **Samarbejdspartnere** |
| Opbevarer måling af Co2 |                        |

| Temperatur Sensor            |                        |
|------------------------------|------------------------|
| **Ansvarsområde**            | **Samarbejdspartnere** |
| Opbevar måling af Temperatur |                        |

| Aktuator               |                        |
|------------------------|------------------------|
| **Ansvarsområde**      | **Samarbejdspartnere** |
| Hent data fra aktuator |                        |
| Ændre aktuator værdi   |                        |

### UML Diagram

![](https://github.com/Magnus-Thomsen/Workshop-SE23-S1/blob/main/classDiagram.drawio1.png?raw=true)