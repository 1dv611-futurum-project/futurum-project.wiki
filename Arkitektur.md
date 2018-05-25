<sub>_Märk väl, för vedertagna mjukvarutermer använder vi engelska._</sub>

<sub>**Futurum Ärendehanteringssystem är en webbapplikation strukturerad i en lagerarkitektur och byggd i NodeJS med Express och React genom Typescript, där det arkitekturella mottot är "separation of concern".**</sub>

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

<sub>För att minimera utvecklingsrisker i gruppen har vi valt att isolera server och klient ifrån varandra i separata docker-containrar, där klienten har fullt ansvar för det grafiska gränssnittet medan servern sköter autentisering, hantering av inkomna mail och datapersistens. Kommunikationen mellan dessa två undersystemen sker genom en Websocket vilket gör det möjligt att i realtid kunna leverera inkomna mail till klienten för snabb administration. </sub>

_<sub>Val av arkitektur och designmönster grundar sig först och främst i kundens önskan att få ett system som liknar de system som utvecklas av Futurum Digital. Även tekniska lösningar till projektet har anpassats efter kundens föredragna [tekniker](https://futurum.digital/juniorutvecklare-hos-futurum-digital). Klientsidans utseende har inspirerats av Futurums egna färgsättning och följer även [Material UI's](https://material.io/design/color/the-color-system.html#color-usage-palettes) standard. </sub>_

<sub>Samarbetet med kunden har under utvecklingsprocessen förenklats och stärkts av dessa principer. Det har gett kunden möjlighet till kontinuerligt inflytande genom iterationer och förenklar även framtida vidareutveckling och integration av systemet.</sub>

<sub>Vid val av undersystemens design har kravtäckning varit viktig och nedan följer vilka [baskrav](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) som kan kopplas till vilka designmönster och teknikval.
För att täcka av krav #6 "Systemet ska följa en utvecklingsprocess (separat process med issues)", har vi delat upp applikationen i en lagerbaserad Klient-Server arkitektur för optimal parallel utveckling av separata moduler mellan gruppens utvecklare.
För att hedra kundens önskan om att få ett system som är enkelt att underhålla har vi även valt att använda [TSLint](https://www.npmjs.com/package/tslint) för genomgående stylistisk/syntaktisk kvalitet. Detta hjälper oss även att täcka av krav #10 "Systemet ska följa webbstandarder*". Gemensamt definierade regler har automatiserats genom [konfiguration](https://github.com/1dv611-futurum-project/futurum-project/blob/master/services/node/tslint.json).
För att täcka av krav #15 "Användare ska få in helt nya mail "real-time" som ärenden från registrerade mailadresser", har vi valt att inte nöja oss med HTTP utan uppgraderat till WebsocketStandard för ökad prestanda, till det har vi valt biblioteket SocketIo som är vältestat och på så sätt minskat funktionella risker.
För att täcka av krav #25 "Användare ska kunna autentisera sig mot Gmail via OAuth*", har vi designat emaildelen av systemet till att både passa för nödvändiga bibliotek men även passa in till den realtidsbaserade socket-designen mellan server och klient. En "Event Emitter"-design ansågs lämpa sig bäst på grund av sin flexibilitet i den mening att rätt moduler kan användas av rätt undersystem vid olika händelser, som exempelvis ett inkommet email, utan att skapa ett onödigt omfattande kontroller-lager. </sub>

***<sub>Övergripande undersystem</sub>***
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
<sub>_Senast ändrad i iteration 8._</sub>
<sub>[Server](https://raw.githubusercontent.com/1dv611-futurum-project/dokumentation/master/dokument/arkitektur/class_diagram_node.jpg)</sub>
<br/>
**<sub>Klient</sub>**
![Klient](https://raw.githubusercontent.com/1dv611-futurum-project/dokumentation/master/dokument/arkitektur/class_diagram_react.jpg)
<sub>_Senast ändrad i iteration 8._</sub>
<sub>[Klient](https://raw.githubusercontent.com/1dv611-futurum-project/dokumentation/master/dokument/arkitektur/class_diagram_react.jpg)</sub>

### <sub>Interaktionsdiagram</sub>
**<sub>Sekvensdiagram - ta emot nytt email-ärende från kund</sub>**
![ReceiveEmail](https://raw.githubusercontent.com/1dv611-futurum-project/dokumentation/master/dokument/arkitektur/Sequence_diagram_ReceiveEmail.jpg)
<sub>_Senast ändrad i iteration 8._</sub><br>
_<sub>Sekvensdiagrammet visar hur vi på servern tar emot nya ärenden som email, skapar egendefinierade ärenden av dessa som sparas i databasen och sedan skickas upp över TCP till klientapplikation.</sub>_

**<sub>Sekvensdiagram - ta emot alla ärenden i klienten</sub>**
![ReceiveTickets](https://raw.githubusercontent.com/1dv611-futurum-project/dokumentation/master/dokument/arkitektur/Sequence_diagram_receive_tickets.jpg)
<sub>_Senast ändrad i iteration 8._</sub><br>
_<sub>Sekvensdiagrammet visar hur vi på klienten tar emot alla ärenden som egendefinierade objekt och renderar upp dessa i komponenter. Diagrammet visar även renderingen av relevanta komponenter som sker i anslutning till ärende-eventet.</sub>_