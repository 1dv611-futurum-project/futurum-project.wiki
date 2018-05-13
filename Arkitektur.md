<sub>_Märk väl, för vedertagna mjukvarutermer använder vi engelska._</sub>

### <sub>Arkitekturellt signifikanta krav</sub>
* <sub>Klient-server arkitektur</sub>
   * <sub>Komponent pattern - klientsida</sub>
   * <sub>Lagerarkitektur - serversida</sub>
   * <sub>Dependency injection av websocket middleware</sub>
* <sub>Depedency injection av betydelsefulla middleware</sub>
* <sub>Kommunikationsdesign patterns</sub>
   * <sub>Eventemitter pattern</sub>
   * <sub>Callback pattern</sub>
* <sub>Modellering med interface arvsstruktur</sub>
* <sub>Factory designpattern för lämpliga middleware</sub>

<sub>**Futurum Support är en webbapplikation strukturerad i en layered arkitektur och byggd i NodeJS med Express och React genom Typescript, där det arkitekturella mottot är "separation of concern".**</sub>

<sub>_Val av arkitektur och designmönster grundar sig först och främst i kundens önskan att få ett system som liknar organisationens befintliga system i tekniker liksom utseendet. Kunden kan då enklare följa utvecklingsprocessen och får därmed en möjlighet till kontinuerligt inflytande. Det förenklar även framtida vidareutveckling och integration av systemet._</sub>

<sub>En layered arkitektur strukturerad i MVC lämpar sig väl för att skapa en webbapplikation för ärendehantering och gör undersystemens och komponenternas ansvar enkla att separera och utveckla parallelt. För att minimera utvecklingsrisker i gruppen har vi valt att isolera server och klient ifrån varandra i separata docker-containrar, där klienten har fullt ansvar för det grafiska gränssnittet medan servern sköter autentisering, hantering av inkomna mail och datapersistens. Kommunikationen mellan dessa två undersystemen sker genom en Websocket vilket gör det möjligt att i realtid kunna leverera inkomna mail till klienten för snabb administration. </sub>

<sub>För att hedra kundens önskan om att få ett system som är enkelt att underhålla har vi även valt att använda TSlint för genomgående stylistisk/syntaktisk kvalitet.</sub>

***<sub>Övergripande subsystem</sub>***
* <sub>React-klient</sub>
   * <sub>SPA med browser history</sub>
   * <sub>Admin-gränssnitt för ärendehantering</sub>
   * <sub>Eventemitter/receiver genom Websocket till servern</sub>
* <sub>NodeJS-server</sub>
   * <sub>Authentisering genom OAuth2 via Google mail</sub>
   * <sub>IMAP events Google mail</sub>
   * <sub>Databashantering till och från lokal MongoDB</sub>
   * <sub>Eventemitter/receiver genom Websocket till klienten</sub>


### <sub>Övergripande arkitektur</sub>
<sub>_Observera att klassdiagram och skisser till viss del kan skilja sig från nuvarande implementation (se datum). Vid slutleverans av systemet kommer samtliga modeller uppdateras och stämma överens med faktisk implementation._</sub><br>
![Mockup architecture](https://go.gliffy.com/go/share/image/safym22fpbukh9ljeobv.png?utm_medium=live-embed&utm_source=custom "Mockup")
<sub>[***Kommentera***](https://go.gliffy.com/go/share/s88e9hjfbh306wqcfuva) _senast ändrad i iteration 2._</sub>
<br>

![Mockup](https://go.gliffy.com/go/share/image/sr6iclkcbyywsisdyw0a.png?utm_medium=live-embed&utm_source=custom)
<sub>[***Kommentera***](https://go.gliffy.com/go/share/slhwa5vns09dme78nupu) _senast ändrad i iteration 2._</sub>
<br>

### <sub>Klassdiagram</sub>
**<sub>Server</sub>**
![Server](https://go.gliffy.com/go/share/image/s12bghk6ug6ravy6316x.png?utm_medium=live-embed&utm_source=custom)
<sub>_Senast ändrad i iteration 4._</sub>
<br><br><br>
**<sub>Klient</sub>**
![Klient](https://go.gliffy.com/go/share/image/sdo18fasym3ps8o2mj30.png?utm_medium=live-embed&utm_source=custom)
<sub>[***Kommentera***](https://go.gliffy.com/go/share/shaxllsik5dip9p0eiw0) _senast ändrad i iteration 4._</sub>
<br>



### NOTES

Arkitektur: De arkitekturellt signifikanta kraven är mer lösningar på något (okänt krav). Ni kan ställa frågan "varför?" för att ta er upp från lösning till krav. T.ex. "varför vill vi (kunden?) ha client-server arkitektur?"

generellt hoppar man gärna på tekniska lösnignar utan att veta varför. i texten kommer sedan något intressant "kundens önskan att få ett system som liknar organisationens befintliga system" det vill säga det finns ett krav här som är motivet, detta krav kan man också fråga "varför" på, dvs. varför vill man detta -> min gissning är att det ska underlätta underhåll och förståelse vilket ni också nämner.  

"layered arkitekur" -> lagerarkitektur
MVC omnämns utan vidare förklaring, det finns också flera "smaker" av MVC så att bara säga MVC är en risk då det kan tolkas väldigt olika...

Använder man inte helt standardiserad notation i diagram bör man förklara vad de olika delarna betyder. vad betyder t.ex. låset? Vad betyder en pil egentligen? etc. Man behöver också ofta förklara syftet med själva diagrammet övergripande.

Ticket Class Diagram blir jag inte riktigt klok på... är syftet att visa dynamik så bör man ju använda ett interaktionsdiagram

I klassdiagrammen: vad betyder pilarna, vad betyder färgerna
MVC omnämndes men jag kan inte se något ytterligare spår av detta i arkitekturen.