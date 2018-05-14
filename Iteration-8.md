# Iteration 8

## Föregående iteration

### Sammanfattning av föregående iteration
<sub>Den här veckan var veckan när vi fokuserade på att få ihop ett helt system. Vi genomförde ett möte med kund efter att kunden hade testat systemet, fick feedback, och ägnade sedan resten av veckan till att göra småändringar baserat på kundens respons, städa i koden och fixa detaljerna kring den funktionalitet som är kvar. Vi har fått ihop den sista funktionaliteten med hur mailsvar och ej registrerade avsändare hanteras på servern. Vi har även systematiserat våra integrationstester i den mån att vi har skrivit färdiga testfall för varje delfunktionalitet av systemet som vi har överlämnat till kund för godkännande och acceptanstestning. Vi har nu ett system som fungerar, och tester som bevisar att det fungerar, och är redo för initial slutleverans under nästa vecka. Det här ger oss en veckas buffert att fixa eventuella sista problem och förbättra kodkvalitén. Vi ville även ha gått igenom vad som skulle göras inför slutrapporten, vilket vi har gjort. Som en bonus har vi även kommit igång med skrivandet av slutrapporten och känner oss som är vi är en god bit på väg, samt fördelat ansvar inför slutpresentationen.</sub>

### Faktiskt arbetad tid under föregående iteration 
Rapporten uppdateras 14/5 vid iterationens slut.
<sub>[Toggl-rapport Iteration 7](reports/toggl_iteration_7.pdf)</sub>

### Totalt arbetad tid i projektet inför nuvarande iteration

|<sub>Iteration</sub>|<sub>Miranda</sub>|<sub>Johan</sub>|<sub>Jesper</sub>|<sub>Molly</sub>|<sub>Totalt</sub>|
|----|----|-----|------------|----------|----|
|<sub>0</sub>|<sub>10.5</sub>|<sub>10.5</sub>|<sub>11</sub>|<sub>14.5</sub>|<sub>46.5</sub>|
|<sub>1</sub>|<sub>22</sub>|<sub>16.5</sub>|<sub>19.5</sub>|<sub>25</sub>|<sub>83</sub>|
|<sub>2</sub>|<sub>20.5</sub>|<sub>13.5</sub>|<sub>21.5</sub>|<sub>31.5</sub>|<sub>87</sub>|
|<sub>3</sub>|<sub>19</sub>|<sub>17</sub>|<sub>19.5</sub>|<sub>20.5</sub>|<sub>76</sub>|
|<sub>4</sub>|<sub>20</sub>|<sub>22.5</sub>|<sub>20</sub>|<sub>20</sub>|<sub>82.5</sub>|
|<sub>5</sub>|<sub>20</sub>|<sub>18.5</sub>|<sub>21</sub>|<sub>27</sub>|<sub>86.5</sub>|
|<sub>6</sub>|<sub>11</sub>|<sub>25</sub>|<sub>17</sub>|<sub>19.5</sub>|<sub>72.5</sub>|
|<sub>7</sub>|<sub>17</sub>|<sub>12</sub>|<sub>12</sub>|<sub>20</sub>|<sub>61</sub>|
|<sub>Total tid</sub>|<sub>140</sub>|<sub>135.5</sub>|<sub>142.5</sub>|<sub>178</sub>|<sub>596</sub>|

## Denna iteration

### Resterande tid i projektet
<sub>Vi räknar med att vid iterationens början ha cirka 120 timmar kvar i projektet, att spendera över tre veckor. Denna iteration spenderas på avrundande arbete, och de sista två veckorna ska spenderas på slutdokumentation, slutrapport, redovisningar och överlämningar av projektet till kund och eventuella problem som uppstår med detta. Vi har planerat ungefär 40-50 timmar över kommande vecka, runt 30 timmar att avrunda slutdokumentation samt färdigställa slutredovisning, och sparar 40 timmar i reserv för eventuella kriser som kan uppstå under vägen.  Det känns rimligt givet den plats vi är på i projektet - vi spenderar denna iteration med att felsöka, fixa buggar, göra code reviews och lösa eventuella kvarvarande problem som uppstår i överlämningen till kund.  Projektet känns helt genomförbart under den tid som är kvar.</sub>

### Tidsuppskattad sprint backlog för denna iteration
<sub>[Tasks](https://github.com/1dv611-futurum-project/futurum-project/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22Iteration+7%22+) som planerats för denna iteration finns som issues.</sub>

<sub>Tid anges här som total tid spenderad av alla gruppmedlemmar - ett möte på en timme som alla deltagit på uppskattas alltså ta fyra timmar. Tidsuppskattningen fortsätter på förra veckans spår efter att ha bekräftat med handledaren att vara av det mer generella slaget, eftersom den specifika tidsuppskattningen tar alldeles för lång tid i anspråk i ett grupprojekt där vi inte vet exakt vem som kommer att utföra vilka uppgifter eller hur vi kommer att bryta ner de uppgifter som behöver utföras.</sub>
 
|<sub>Område</sub>|<sub>Requirement ID</sub>|<sub>Vi vill...</sub>|<sub>Så att...</sub>|<sub>Noteringar</sub>|<sub>Appr. Tid(h)</sub>|<sub>Ansvarig</sub>|
|----|-----|------------|----------|-----|-----|-----|
|<sub>Möte</sub>|<sub>-</sub>|<sub>Handledarmöte</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Möte</sub>|<sub>Alla</sub>|<sub>Gruppmöten</sub>|<sub>Vi kommer överens om hur vi ska jobba tillsammans</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Möte</sub>|<sub>Alla</sub>|<sub>Kundmöte</sub>|<sub>Vi gör en initial slutleverans av systemet.</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Genomgång av dokumentation inför [Constructioninlämning](https://docs.google.com/document/u/1/d/1_YyZ-775qTV3pxfVRQpYe7nrlA8NhkOIJhk1oPOe-2o/edit?usp=sharing)</sub>|<sub>Vi följer arbetsprocessen</sub>|<sub></sub>|<sub>5</sub>|<sub>Alla</sub>|
|<sub>Applikation</sub>|<sub>Alla</sub>|<sub>Buggar på servern - reaktion på användartester</sub>|<sub>Vi gör oss redo för slutleverans</sub>|<sub></sub>|<sub>5</sub>|<sub>Molly, Johan</sub>|
|<sub>Applikation</sub>|<sub>Alla</sub>|<sub>Städa upp i kod</sub>|<sub>Vi gör oss redo för slutleverans</sub>|<sub></sub>|<sub>2</sub>|<sub>Alla</sub>|
|<sub>Applikation</sub>|<sub>Alla</sub>|<sub>Buggar på klienten - reaktion på användartester</sub>|<sub>Vi gör oss redo för slutleverans</sub>|<sub></sub>|<sub>5</sub>|<sub>Miranda</sub>|
|<sub>Applikation</sub>|<sub>Alla</sub>|<sub>Tester</sub>|<sub>Integrationstester och systemtester formaliseras</sub>|<sub>-</sub>|<sub>7</sub>|<sub>Miranda</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Uppdatera den tekniska dokumentationen så att den stämmer med den färdiga arkitekturen</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>5</sub>|<sub>Johan</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Håll dokumentation uppdaterad</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Skriv iterationsplan för Iteration 9</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>1.5</sub>|<sub>Molly</sub>| 
| | | | |<sub>Total tid i iterationen:</sub>|46.5| |

### Mål med iterationen
<sub>Den här veckan levererar vi ett färdigt system till kunden och inhämtar eventuell sista feedback. Vi jobbar vidare med slutrapporten, ser över dokumentationen, och avrundar inför Construction-inlämningen. Det här är en väldigt uppsamlande och avrundande vecka, det viktiga är att kunden lyckas få igång applikationen på sitt eget operativsystem och att vi finns där för support kring den processen om så skulle behövas. Det är svårt att tidsuppskatta exakt under denna iteration, eftersom det beror på vad som händer med kundöverlämningen. Om vi får tid över kanske också mer tid läggs på dokumentation för att frigöra tid för annat under kommande veckor. Det här är anledningen till att vi har sparat 30 timmar i reserv, och vi ger oss själva därför en felmarginal i tidsuppskattningen under veckan.</sub>

#### Risker som ska hanteras  
* <sub> R2 - Tidsbrist </sub> 
* <sub> R3 - Sjukdom/närvarobrist </sub> 

#### Uppgifter för att hantera riskerna
* <sub> Den enda risk som i någon mån fortfarande hanteras är tidsbristen. Tidsbrist och närvarobrist hanteras genom att vi har en initial slutleverans av det vi upplever är ett färdigt system en vecka innan deadline, för att ge oss själva marginal att fixa eventuella problem.</sub>
* <sub> Inga andra risker kvarstår.</sub>