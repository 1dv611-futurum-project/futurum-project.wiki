<sub>_Märk väl, för vedertagna mjukvarutermer använder vi engelska._</sub>

### <sub>Arkitekturellt signifikanta krav</sub>
* <sub>Klient-server arkitektur</sub>
   * <sub>Komponentbaserad arkitektur - klientsida</sub>
   * <sub>Lagerarkitektur - serversida</sub>
   * <sub>Dependency injection av websocket middleware</sub>
* <sub>Depedency injection av betydelsefulla middleware</sub>
* <sub>Kommunikationsdesign patterns</sub>
   * <sub>Eventemitter pattern</sub>
   * <sub>Callback pattern</sub>
* <sub>Modellering med interface arvsstruktur</sub>
* <sub>Factory designpattern för lämpliga middleware</sub>

<sub>**Futurum Support är en webbapplikation strukturerad i en lagerarkitektur och byggd i NodeJS med Express och React genom Typescript, där det arkitekturella mottot är "separation of concern".**</sub>

<sub>_Val av arkitektur och designmönster grundar sig först och främst i kundens önskan att få ett system som liknar de system som utvecklas av Futurum Digital. Även val av till projektet har anpassats efter kundens föredragna [tekniker](https://futurum.digital/juniorutvecklare-hos-futurum-digital). Klientensidans utseende har inspirerats av Futurums egna färgsättning och följer även [Material Designs](https://material.io/design/color/the-color-system.html#color-usage-palettes) standard. 

Samarbetet med kunden har under utvecklingsprocessen förenklats och stärkts av dessa principer. Det har gett kunden möjlighet till kontinuerligt inflytande genom iterationer och förenklar även framtida vidareutveckling och integration av systemet._</sub>

<sub>Vid val av sub-systemens design har kravtäckning varit viktig och nedan följer vilka [baskrav](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) som kan kopplas till vilka designmönster och teknikval.
För att täcka av krav #6 "Systemet ska följa en utvecklingsprocess (separat process med issues)", har vi delat upp applikationen i en lagerbaserad Klient-Server arkitektur för optimal parallel utveckling av separata moduler mellan gruppens utvecklare.
För att täcka av krav #10 "Systemet ska följa webbstandarder*", har vi varit nogranna med att hålla en genomgående standard med Typescript och [TSLint](https://www.npmjs.com/package/tslint) med gemensamt definierade [regler](https://github.com/1dv611-futurum-project/futurum-project/blob/master/services/node/tslint.json).
För att täcka av krav #15 "Användare ska få in helt nya mail "real-time" som ärenden från registrerade mailadresser", har vi valt att inte nöja oss med HTTP utan uppgraderat till WebsocketStandard för ökad prestanda, till det har vi valt biblioteket SocketIo som är vältestat och på så sätt minskat funktionella risker.
För att täcka av krav #25 "Användare ska kunna autentisera sig mot Gmail via OAuth*", har vi designat emaildelen av systemet till att både passa för nödvändiga bibliotek men även passa in till den realtidsbaserad socket-design mellan server och klient. En "Event Emitter"-Design ansågs lämpa sig bäst pga sin flexibilitet i den mening att rätt moduler kan användas av rätt sub-systemet vid olika händelser som exempelvis ett inkommet email, utan att skapa ett onödigt omfattande kontroller-lager. </sub>

<sub>En lagerarkitektur lämpar sig väl för att skapa en webbapplikation för ärendehantering och gör undersystemens och komponenternas ansvar enkla att separera och utveckla parallelt. För att minimera utvecklingsrisker i gruppen har vi valt att isolera server och klient ifrån varandra i separata docker-containrar, där klienten har fullt ansvar för det grafiska gränssnittet medan servern sköter autentisering, hantering av inkomna mail och datapersistens. Kommunikationen mellan dessa två undersystemen sker genom en Websocket vilket gör det möjligt att i realtid kunna leverera inkomna mail till klienten för snabb administration. </sub>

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


### <sub>Klassdiagram</sub>
***<sub>Syftena med klassdiagrammen är att åskådliggöra systemets struktur genom att visa klasser och moduler och deras viktigaste egenskaper och metoder, samt inbördes relationer.</sub><br/><br/>***
_<sub>Klassdiagrammen följer inte till fullo standard UML-notation. Därför listas nedan en förklaring av symboler: </sub><br/>_
* <sub>Helfärgad pil - Visar på ägande och eller beroende mellan två klasser eller moduler, där objektet som är ägare pekar ut sina objekt.</sub>
* <sub>Färgsättnig</sub>
   * <sub>Blå - Klass</sub>
   * <sub>Mörkblå - Kärnan i applikationen</sub>
   * <sub>Grön - Interface</sub>
   * <sub>Rosa - Enum</sub>
   * <sub>Röd - Server</sub>

**<sub>Server</sub>**
![Server](https://raw.githubusercontent.com/1dv611-futurum-project/dokumentation/master/dokument/arkitektur/class_diagram_node.jpg)
<sub>_Senast ändrad i iteration 7._</sub>
<sub>[Server](https://raw.githubusercontent.com/1dv611-futurum-project/dokumentation/master/dokument/arkitektur/class_diagram_node.jpg)</sub>
<br/>
**<sub>Klient</sub>**
![Klient](https://raw.githubusercontent.com/1dv611-futurum-project/dokumentation/master/dokument/arkitektur/class_diagram_react.jpg)
<sub>_Senast ändrad i iteration 7._</sub>
<sub>[Klient](https://raw.githubusercontent.com/1dv611-futurum-project/dokumentation/master/dokument/arkitektur/class_diagram_react.jpg)</sub>
<br/>


### NOTES

KOPPLA KRAV till val av arkitektur
Svara på varför, varför och åter varför? Vi gjort våra val!

Arkitektur: De arkitekturellt signifikanta kraven är mer lösningar på något (okänt krav). Ni kan ställa frågan "varför?" för att ta er upp från lösning till krav. T.ex. "varför vill vi (kunden?) ha client-server arkitektur?"

generellt hoppar man gärna på tekniska lösnignar utan att veta varför. i texten kommer sedan något intressant "kundens önskan att få ett system som liknar organisationens befintliga system" det vill säga det finns ett krav här som är motivet, detta krav kan man också fråga "varför" på, dvs. varför vill man detta -> min gissning är att det ska underlätta underhåll och förståelse vilket ni också nämner.  


MVC omnämns utan vidare förklaring, det finns också flera "smaker" av MVC så att bara säga MVC är en risk då det kan tolkas väldigt olika...

Använder man inte helt standardiserad notation i diagram bör man förklara vad de olika delarna betyder. vad betyder t.ex. låset? Vad betyder en pil egentligen? etc. Man behöver också ofta förklara syftet med själva diagrammet övergripande.

Ticket Class Diagram blir jag inte riktigt klok på... är syftet att visa dynamik så bör man ju använda ett interaktionsdiagram

I klassdiagrammen: vad betyder pilarna, vad betyder färgerna
MVC omnämndes men jag kan inte se något ytterligare spår av detta i arkitekturen.