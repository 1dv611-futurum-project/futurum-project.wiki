# Iteration 7

## Föregående iteration

### Sammanfattning av föregående iteration
<sub> Vi fokuserade om under den här iterationen, vilket egentligen är första gången vi inte har strikt hållit oss till planen sen projektets början. Målet med iterationen var att färdigställa [Milsten 4](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar#milsten-4-project-phase---elaboration-ut%C3%B6kad-funktionalitet), vilket innebär att databasen ska färdigställas och integreras med Websocketen och mailmodulerna. Vi hade också ett inplanerat kundmöte i mitten av veckan, och tänkte efter det jobba mer med den feedback vi fått från kunden. Detta var anledningen till att vi fokuserade om - vi insåg att det inte var lika givande att ha ett möte med kunden precis innan funktionaliteten var klar. Vi bokade därför om kundmötet till måndagen i början av nästa iteration, och valde att arbeta mindre under den här iterationen. Detta betyder att vi har mer tid över till nästa iteration när kunden har utfört ett användartest av hela systemet, och vi kan då koncentrera oss på att lösa problem på ett mer fokuserat och effektivt sätt än om vi hade demonstrerat ett halvfärdigt system för kunden. Den funktionalitet vi har fått klar är, utöver tidigare färdigställd funktionalitet, att mail sparas ner i databasen när de kommer in på gmailservern samt sparas undan när vi skickar mail som svar från vår applikation, och att vi kan skicka mail från klienten via servern som svar på ett pågående ärende, samt skicka statusuppdateringar från klienten som mail ut till kunden. Assignees för ett ärende lagras också i databasen och uppdateras vid ändringar på klienten. Vi har också testat att få upp systemet på ett rent operativsystem som ska vara så likt kundens som möjligt, för att bekräfta att det fungerar innan leveransen. Faktiskt arbetad tid den här veckan är alltså lägre än den tid som planerades, och mer tid har lags på produktionssättning och anpassning av systemet. Själva funktionalitetsutvecklingen har tagit ungefär den tid vi trodde, medan bugghantering har flyttats till nästa vecka efter kundmötet. </sub>

### Faktiskt arbetad tid under föregående iteration  
Uppdateras 7/5 efter iterationens slut.
<sub>[Toggl-rapport Iteration 6](reports/toggl_iteration_6.pdf)</sub>

### Totalt arbetad tid i projektet inför nuvarande iteration

|<sub>Iteration</sub>|<sub>Miranda</sub>|<sub>Johan</sub>|<sub>Jesper</sub>|<sub>Molly</sub>|<sub>Totalt</sub>|
|----|----|-----|------------|----------|----|
|<sub>0</sub>|<sub>10.5</sub>|<sub>10.5</sub>|<sub>11</sub>|<sub>14.5</sub>|<sub>46.5</sub>|
|<sub>1</sub>|<sub>22</sub>|<sub>16.5</sub>|<sub>19.5</sub>|<sub>25</sub>|<sub>83</sub>|
|<sub>2</sub>|<sub>20.5</sub>|<sub>13.5</sub>|<sub>21.5</sub>|<sub>31.5</sub>|<sub>87</sub>|
|<sub>3</sub>|<sub>19</sub>|<sub>17</sub>|<sub>19.5</sub>|<sub>20.5</sub>|<sub>76</sub>|
|<sub>4</sub>|<sub>20</sub>|<sub>22.5</sub>|<sub>20</sub>|<sub>20</sub>|<sub>82.5</sub>|
|<sub>5</sub>|<sub>20</sub>|<sub>18.5</sub>|<sub>21</sub>|<sub>27</sub>|<sub>86.5</sub>|
|<sub>6</sub>|<sub>-</sub>|<sub>-</sub>|<sub>-</sub>|<sub>-</sub>|<sub>-</sub>|
|<sub>Total tid</sub>|<sub>112</sub>|<sub>98.5</sub>|<sub>113.5</sub>|<sub>138.5</sub>|<sub>462.5</sub>|

## Denna iteration

### Resterande tid i projektet
<sub>Vi räknar med att vid iterationens början ha cirka 210 timmar kvar i projektet, att spendera över fem veckor. De sista tre veckorna ska spenderas på slutdokumentation, slutrapport, redovisningar och överlämningar av projektet till kund och eventuella problem som uppstår med detta, och där vill vi spara ungefär 20 timmar per gruppmedlem totalt, vilket ger oss 80 timmar över de tre sista veckorna att färdigställa projektet. Vi vill ha denna tid för att säkerställa att vi kan avrunda projektet på ett bra sätt. Det betyder i sin tur att vi har runt 130 timmar kvar över de kommande två veckorna, inkluderat denna Iteration 7, att färdigställa projektets funktionalitet. Det känns rimligt givet den plats vi är på i projektet - vi spenderar denna iteration med att reagera på kundens användartest och buggfixa samt att lägga till de sista små extrafunktionerna som önskats av kund, och iterationen därpå med att felsöka, fixa buggar, göra code reviews och lösa eventuella kvarvarande problem. Den kvarvarande tiden ger oss mellan 60 och 70 timmar per iteration under dessa kommande två iterationer, vilket också passar bra med de röda dagar som kommer att infalla. Projektet känns helt genomförbart under den tid som är kvar.</sub>

### Tidsuppskattad sprint backlog för denna iteration
<sub>[Tasks](https://github.com/1dv611-futurum-project/futurum-project/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22Iteration+7%22+) som planerats för denna iteration finns som issues.</sub>

<sub>Tid anges här som total tid spenderad av alla gruppmedlemmar - ett möte på en timme som alla deltagit på uppskattas alltså ta fyra timmar. Tidsuppskattningen fortsätter på förra veckans spår efter att ha bekräftat med handledaren att vara av det mer generella slaget, eftersom den specifika tidsuppskattningen tar alldeles för lång tid i anspråk i ett grupprojekt där vi inte vet exakt vem som kommer att utföra vilka uppgifter eller hur vi kommer att bryta ner de uppgifter som behöver utföras.</sub>
 
|<sub>Område</sub>|<sub>Requirement ID</sub>|<sub>Vi vill...</sub>|<sub>Så att...</sub>|<sub>Noteringar</sub>|<sub>Appr. Tid(h)</sub>|<sub>Ansvarig</sub>|
|----|-----|------------|----------|-----|-----|-----|
|<sub>Möte</sub>|<sub>-</sub>|<sub>Handledarmöte</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Möte</sub>|<sub>Alla</sub>|<sub>Gruppmöten</sub>|<sub>Vi kommer överens om hur vi ska jobba tillsammans</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Möte</sub>|<sub>Alla</sub>|<sub>Kundmöte</sub>|<sub>Vi gör en delleverans av systemet.</sub>|<sub>-</sub>|<sub>4</sub>|<sub>Alla</sub>| 
|<sub>Applikation</sub>|<sub>15, 16, 17, 18, 19, 20, 24</sub>|<sub>Utveckling av whitelistfuntionaliteten</sub>|<sub>Vi gör oss redo för slutleverans</sub>|<sub></sub>|<sub>10</sub>|<sub>Molly, Johan</sub>|
|<sub>Applikation</sub>|<sub>14, 17, 19, 20, 23, 24</sub>|<sub>Buggar på servern - reaktion på användartester</sub>|<sub>Vi gör oss redo för slutleverans</sub>|<sub></sub>|<sub>10</sub>|<sub>Molly, Johan</sub>|
|<sub>Applikation</sub>|<sub>14, 17, 19, 20, 23, 24</sub>|<sub>Städa upp i kod</sub>|<sub>Vi gör oss redo för slutleverans</sub>|<sub></sub>|<sub>5</sub>|<sub>Alla</sub>|
|<sub>Applikation</sub>|<sub>15, 16, 17, 18, 19, 20, 24</sub>|<sub>Buggar på klienten - kända buggar</sub>|<sub>Vi gör oss redo för slutleverans</sub>|<sub></sub>|<sub>5</sub>|<sub>Jesper</sub>|
|<sub>Applikation</sub>|<sub>14, 17, 19, 20, 23, 24</sub>|<sub>Buggar på klienten - reaktion på användartester</sub>|<sub>Vi gör oss redo för slutleverans</sub>|<sub></sub>|<sub>5</sub>|<sub>Miranda</sub>|
|<sub>Applikation</sub>|<sub>Alla</sub>|<sub>Tester</sub>|<sub>Integrationstester och systemtester formaliseras</sub>|<sub>-</sub>|<sub>8</sub>|<sub>Miranda + Molly</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Gå igenom och fördela ansvar för slutrapporten
</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>5</sub>|<sub>Alla</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Håll dokumentation uppdaterad
</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>8</sub>|<sub>Alla</sub>| 
|<sub>Dokumentation</sub>|<sub>6</sub>|<sub>Skriv iterationsplan för iteration 8</sub>|<sub>Vi följer utvecklingsprocessen</sub>|<sub>-</sub>|<sub>1.5</sub>|<sub>Molly</sub>| 
| | | | |<sub>Total tid i iterationen:</sub>|70| |

### Mål med iterationen
<sub>Den här veckan är veckan när vi fokuserar på att få ihop ett helt system. Målet är att ha ett möte med kunden efter att kunden testat systemet, och sen ägna resten av veckan till att göra småändringar baserat på kundens feedback, städa i koden och fixa detaljerna med den sista funktionaliteten. Vi vill även systematisera våra integrationstester. Vårt mål är att i slutet av veckan ha ett system som fungerar, tester som bevisar att det fungerar, och kunna leverera detta till kunden. Detta ger oss en veckas buffert att fixa eventuella sista problem och förbättra kodkvaliten. Målet är även att ha kommit igång med slutfasen av projektet genom att ha gått igenom vad som behöver göras inför slutrapporten.</sub>

#### Risker som ska hanteras  
* <sub> R1 - Bristande kundengagemang </sub> 
* <sub> R2 - Tidsbrist </sub> 
* <sub> R3 - Sjukdom/närvarobrist </sub> 

#### Uppgifter för att hantera riskerna
* <sub> Kundengagemanget hanteras  som alltid genom ett kundmöte.</sub>
* <sub> Tidsbrist och närvarobrist hanteras genom att vi försöker färdigställa så mycket av funktionaliteten som möjligt nu över denna vecka för att ge oss själva marginal.</sub>
* <sub> Inga andra risker kvarstår.</sub>