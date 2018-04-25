# Iteration 6

## Föregående iteration

### Sammanfattning av föregående iteration
<sub>Vi har lyckats med målet att bli färdiga med Elaboration-milstenen. Vår tekniska dokumentation är klar, våra tekniska risker är undanröjda i den mån att alla tekniska lösningar har testats och fungerar, och vår dokumentation inskickad till referentgrupp. Utöver detta har vi satt upp en databas där mail sparas undan när de kommer in från mail-servern, ärenden kan filtreras baserat på status på klienten, och klienten och servern kan kommunicera genom websocketen om statusändringar och att mail ska skickas till kund. Mailmodulen har också färdigställt så att mail också faktiskt kan skickas ut till kunden. Koden har städats upp både på servern och klienten, och tester har skrivits och exekverats för alla färdigställda delar av systemet. </sub>

### Faktiskt arbetad tid under föregående iteration
Uppdateras vid iterationens slut, måndag 30/4.
<sub>[Toggle-rapport Iteration 5](reports/toggl_iteration_5.pdf)</sub>

### Totalt arbetad tid i projektet inför nuvarande iteration

|<sub>Iteration</sub>|<sub>Miranda</sub>|<sub>Johan</sub>|<sub>Jesper</sub>|<sub>Molly</sub>|<sub>Totalt</sub>|
|----|----|-----|------------|----------|----|
|<sub>0</sub>|<sub>10.5</sub>|<sub>10.5</sub>|<sub>11</sub>|<sub>14.5</sub>|<sub>46.5</sub>|
|<sub>1</sub>|<sub>22</sub>|<sub>16.5</sub>|<sub>19.5</sub>|<sub>25</sub>|<sub>83</sub>|
|<sub>2</sub>|<sub>20.5</sub>|<sub>13.5</sub>|<sub>21.5</sub>|<sub>31.5</sub>|<sub>87</sub>|
|<sub>3</sub>|<sub>19</sub>|<sub>17</sub>|<sub>19.5</sub>|<sub>20.5</sub>|<sub>76</sub>|
|<sub>4</sub>|<sub>20</sub>|<sub>22.5</sub>|<sub>20</sub>|<sub>20</sub>|<sub>82.5</sub>|
|<sub>5</sub>|<sub>-</sub>|<sub>-</sub>|<sub>-</sub>|<sub>-</sub>|<sub>-</sub>|
|<sub>Total tid</sub>|<sub>92</sub>|<sub>80</sub>|<sub>92.5</sub>|<sub>111.5</sub>|<sub>376</sub>|

## Denna iteration

### Tidsuppskattad sprint backlog för denna iteration
<sub>[Tasks](https://github.com/1dv611-futurum-project/futurum-project/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22Iteration+6%22+) som planerats för denna iteration finns som issues.</sub>

<sub>Tid anges här som total tid spenderad av alla gruppmedlemmar - ett möte på en timme som alla deltagit på uppskattas alltså ta fyra timmar. Tiduppskattningen fortsätter på förra veckans spår efter att ha bekräftat med handledaren att vara av det mer generella slaget, eftersom den specifika tidsuppskattningen tar alldeles för lång tid i anspråk i ett grupprojekt där vi inte vet exakt vem som kommer att utföra vilka uppgifter eller hur vi kommer att bryta ner de uppgifter som behöver utföras. Mollys totala timmar kan ligga på mellan 14-20 den här veckan beroende på hur mycket arbete som behöver göras med mail-delen av applikationen, vilket är bra eftersom hon gått övertid tidigare.</sub>
 
|<sub>Område</sub>|<sub>Requirement ID</sub>|<sub>Vi vill...</sub>|<sub>Så att...</sub>|<sub>Noteringar</sub>|<sub>Appr. Tid(h)</sub>|<sub>Ansvarig</sub>|
|----|-----|------------|----------|-----|-----|-----|
|<sub>Möte</sub>|<sub>-</sub>|<sub>Redovisning av elaboration</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Möte</sub>|<sub>Alla</sub>|<sub>Gruppmöten</sub>|<sub>Vi kommer överens om hur vi ska jobba tillsammans</sub>|<sub>-</sub>|<sub>8</sub>|<sub>Alla</sub>| 
|<sub>Möte</sub>|<sub>Alla</sub>|<sub>Kundmöte</sub>|<sub>Vi gör en del-leverans av systemet.</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Applikation</sub>|<sub>15, 19, 20</sub>|<sub>Mail - Websocketintegration på servern, maildelen</sub>|<sub>Vi kan kommunicera med klienten över mail</sub>|<sub>Molly står i standby för eventuellt som behöver göras på mailsidan av den här integrationen - vi vet inte riktigt det förrän integrationen har börjat.</sub>|<sub>6.5</sub>|<sub>Molly</sub>| 
|<sub>Applikation</sub>|<sub>15, 19, 20</sub>|<sub>Mail - Websocketintegration på servern, socketdelen</sub>|<sub>Vi kan kommunicera med klienten över mail</sub>|<sub>-</sub>|<sub></sub>|<sub>Johan</sub>|  
|<sub>Applikation</sub>|<sub>Alla</sub>|<sub>Tester</sub>|<sub>Tester skrivs för all kod som redan finns och all ny kod som skrivs.</sub>|<sub>-</sub>|<sub>12</sub>|<sub>Alla</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Håll dokumentation uppdaterad</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>8</sub>|<sub>Alla</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Skriv iterationsplan för iteration 6</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>1.5</sub>|<sub>Molly</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Färdigställ presentation av Elaborationfas.</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>6</sub>|<sub>Molly + Miranda</sub>|
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Gå igenom referentgrupps dokumentation med [Elaborationgranskning](https://docs.google.com/document/d/1Y5wY5yaChtQz4VvmQoJ72TRmtN3wXmoDDyGGFxvdRys/edit) i bakhuvudet.</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>6</sub>|<sub>Johan + Jesper</sub>|
| | | | |<sub>Total tid i iterationen:</sub>| | |

### Mål med iterationen
<sub>Målet med iterationen är att bli färdig med Elaboration-milstenen. Förutom att vår tekninska dokumentation ska vara klar, våra tekninska risker undanröjda och vår dokumentation inskickad till referentgrupp så innebär det här för vår egen del att vi vill ha satt upp en databas där mail sparas undan när de kommer in från mail.servern, att ärenden ska kunna filtreras baserat på status på klienten, och att klienten och servern kan kommunicera genom websocketen om statusändringar och att mail ska skickas till kund. Mail ska också faktiskt skickas ut till kunden. (se Milsten 4 [här](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar))</sub>

#### Risker som ska hanteras 
<sub>   
R2. Tidsbrist.    
R7. Databasproblem.          
R8. Websocket.  
</sub>   

#### Uppgifter för att hantera riskerna
* <sub>Kommunicera mellan klienten och servern genom en websocket.</sub>
* <sub>Målet att ha undanröjt de tekniska riskerna ger oss gott om tid att lösa eventuella problem som kan (kommer?) uppstå, vilket hjälper mot tidsbristen.</sub>
* <sub>Databasen ska färdigställas och därmed identifieras eventuella databasproblem med många veckor kvar av projektet.</sub>