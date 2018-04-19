# Iteration 5

## Föregående iteration

### Sammanfattning av föregående iteration
<sub>Vi har slutfört det grundläggande arbetet med de sista tekniska riskerna kring websocket och email. Vi har gjort en första leverans till kunden under veckan och fått bra feedback om att vi är på rätt väg. Vi lyckades till slut få upp en websocket som fungerar bra mellan servern och klienten. Vihar också fortsatt med att få klart tester för de redan implementerade delarna av systemet, samt med förbättring av koden som redan finns på plats. Vi har enats om en databasdesign och börjat jobba med modeller för den, och fått upp grundläggande funktionalitet för att skicka, svara på och vidarebefodra mail från servern. Vi har också deltagit i en presentation av Inception-fasen samt granskat en annan grupp. </sub>

### Faktiskt arbetad tid under föregående iteration
(Uppdateras måndag 23/4 efter iterationen är slut.)  
<sub>[Toggle-rapport Iteration 4](reports/toggl_iteration_4.pdf)</sub>

### Totalt arbetad tid i projektet inför nuvarande iteration

|<sub>Iteration</sub>|<sub>Miranda</sub>|<sub>Johan</sub>|<sub>Jesper</sub>|<sub>Molly</sub>|<sub>Totalt</sub>|
|----|----|-----|------------|----------|----|
|<sub>0</sub>|<sub>10.5</sub>|<sub>10.5</sub>|<sub>11</sub>|<sub>14.5</sub>|<sub>46.5</sub>|
|<sub>1</sub>|<sub>22</sub>|<sub>16.5</sub>|<sub>19.5</sub>|<sub>25</sub>|<sub>83</sub>|
|<sub>2</sub>|<sub>20.5</sub>|<sub>13.5</sub>|<sub>21.5</sub>|<sub>31.5</sub>|<sub>87</sub>|
|<sub>3</sub>|<sub>19</sub>|<sub>17</sub>|<sub>19.5</sub>|<sub>20.5</sub>|<sub>76</sub>|
|<sub>4</sub>|<sub>-</sub>|<sub>-</sub>|<sub>-</sub>|<sub>-</sub>|<sub>-</sub>|
|<sub>Total tid</sub>|<sub>72</sub>|<sub>57.5</sub>|<sub>72.5</sub>|<sub>91.5</sub>|<sub>293.5</sub>|

## Denna iteration

### Tidsuppskattad sprint backlog för denna iteration
<sub>[Tasks](https://github.com/1dv611-futurum-project/futurum-project/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22Iteration+4%22+) som planerats för denna iteration finns som issues.</sub>

<sub>Tid anges här som total tid spenderad av alla gruppmedlemmar - ett möte på en timme som alla deltagit på uppskattas alltså ta fyra timmar. Tiduppskattningen fortsätter på förra veckans spår efter att ha bekräftat med handledaren att vara av det mer generella slaget, eftersom den specifika tidsuppskattningen tar alldeles för lång tid i anspråk i ett grupprojekt där vi inte vet exakt vem som kommer att utföra vilka uppgifter eller hur vi kommer att bryta ner de uppgifter som behöver utföras.</sub>
 
|<sub>Område</sub>|<sub>Requirement ID</sub>|<sub>Vi vill...</sub>|<sub>Så att...</sub>|<sub>Noteringar</sub>|<sub>Appr. Tid(h)</sub>|<sub>Ansvarig</sub>|
|----|-----|------------|----------|-----|-----|-----|
|<sub>Möte</sub>|<sub>-</sub>|<sub>Handledarmöte</sub>|<sub>Vi bekräftar att vi är på rätt spår</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Möte</sub>|<sub>Alla</sub>|<sub>Gruppmöten</sub>|<sub>Vi kommer överens om hur vi ska jobba tillsammans</sub>|<sub>-</sub>|<sub>8</sub>|<sub>Alla</sub>| 
|<sub>Möte</sub>|<sub>Alla</sub>|<sub>Kundleverans</sub>|<sub>Vi bekräftar att vi är på rätt spår och får feedback.</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Applikation</sub>|<sub>13-20</sub>|<sub>Component för websocket på klienten</sub>|<sub>Vi kan kommunicera mellan klient och server</sub>|<sub>-</sub>|<sub>15</sub>|<sub>Miranda + Jesper</sub>| 
|<sub>Applikation</sub>|<sub>13-20</sub>|<sub>Websocket-connection startad på servern</sub>|<sub>Klienten och servern kan kommunicera med varandra</sub>|<sub>-</sub>|<sub>15</sub>|<sub>Johan</sub>| 
|<sub>Applikation</sub>|<sub>13-20</sub>|<sub>Integrera websocket på server och klient</sub>|<sub>Klienten och servern kan kommunicera med varandra</sub>|<sub>-</sub>|<sub>10</sub>|<sub>Miranda + Jesper + Johan</sub>| 
|<sub>Applikation</sub>|<sub>16, 17, 20</sub>|<sub>Göra databasmodeller</sub>|<sub>Vi kan spara undan mailärenden</sub>|<sub>-</sub>|<sub>3</sub>|<sub>Molly</sub>| 
|<sub>Applikation</sub>|<sub>Alla</sub>|<sub>Tester</sub>|<sub>Tester skrivs för all kod som redan finns och all ny kod som skrivs.</sub>|<sub>-</sub>|<sub>20</sub>|<sub>Alla</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Håll dokumentation uppdaterad</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>6</sub>|<sub>Alla</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Skriv iterationsplan för iteration 5</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>1.5</sub>|<sub>Molly</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Håll 10 minuters presentation av Inception-fasen.</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>0.5</sub>|<sub>Johan + Jesper</sub>|
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Delta på annan grupps Inception-genomgång.</sub>|<sub>Vi följer utvecklingprocessen.</sub>|<sub>-</sub>|<sub>0.5</sub>|<sub>Miranda + Molly</sub>|
| | | | |<sub>Total tid i iterationen:</sub>| 87.5| |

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