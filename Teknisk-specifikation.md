  ### Produktion
<sub>Applikationen kommer isoleras i en [Docker](https://www.docker.com/)-miljö med fyra kontainrar. En vardera för Node-servern, React-klienten, lokal MongDB och NGINX. Applikationen är då förberedd att produktionssättas lokalt hos Futurum Digital och exponeras genom [NGINX](https://www.nginx.com/resources/wiki/).</sub>

  ### Språk och tekniker
<sub>Vi använder Typescript genomgående på både server samt klient.</sub> 

<sub>I samarbete med Futurum Digital har vi valt att använda [Node.js](https://nodejs.org/en/about/) som plattform till Servern och följande bibliotek: [Express](https://expressjs.com/) för hosting och routing, Imap till att hantera mail-trafik in från servern, Gmails API för mail-trafik ut från servern, [SocketIo](https://www.npmjs.com/package/socket.io) till websocketkommunikation internt mellan klient och server, XOAuth2 för autentisering mot Gmail, [Mongoose](https://www.npmjs.com/package/mongoose) till dokumentdatabasen och ett antal hjälpbibliotek (se package.json i node foldern).</sub>

<sub>Till att rendera och presentera data på klientsidan har vi valt att använda React och Sass till styling. Genom Wepack-dev-server sköts utvecklingsarbetet smidigt och efterliknar kommande produktionsmiljö.</sub>

#### Teknik-resurser
<sub>**[IMAP](https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol)** - Förkortningen står för Internet Message Access Protocol, och är det standardprotokoll som används av mailklienter för att kommunicera med en mailserver över TCP/IP. I vårt fall är mailservern *gmails* mailserver, och vi använder oss av en IMAP-klient-modul för node.js som en abstraktion över den rena IMAP-kommunikationen för att agera som en klient mot denna mailserver. Dokumentation för denna modul finns [här](https://github.com/mscdex/node-imap), och de enda förkunskaper som behövs för att ta den till sig är en viss förkunskap om [node](https://nodejs.org/en/docs/) och [express](https://expressjs.com/).</sub>

<sub>**[Oauth](https://developers.google.com/gmail/imap/xoauth2-protocol) / [Xoauth2](https://developers.google.com/gmail/imap/xoauth2-protocol#the_sasl_xoauth2_mechanism)** - Autentieringen mot mail-servern görs genom att en Oauth2 Access Token skickas till mail-servern genom googles implementation av en Xoauth2-mekanism (teorin bakom detta går att läsa mer om [här](https://developers.google.com/gmail/imap/xoauth2-protocol#the_sasl_xoauth2_mechanism)). Detta innebär att vi först måste införskaffa en Access Token för det mail-konto vi vill få tillgång till, vilket görs med hjälp av [Passports Oauth2-abstraktion för Google](https://github.com/jaredhanson/passport-google-oauth2). Detta steg fungerar också som en autentiering av att användaren har tillgång till mailadressen mot vilken de vill koppla upp vår applikation. Den Access och Refresh-token vi då får tillgång till transformeras med hjälp av en [oauth2-xoauth modul](https://github.com/andris9/xoauth2) för node.js, och skickas med den ovan nämnda IMAP-modulen. För att lära sig om detta är en viss förståelse om vad ett Oauth2-flow [är](http://www.bubblecode.net/en/2016/01/22/understanding-oauth2/), samt hur [Passport kan hjälpa till med det](http://www.passportjs.org/docs/oauth/) bra. För att göra vår applikation tillen klient i detta oauth-flow behöver den registreras som ett projekt i [Googles Developer Console](https://console.cloud.google.com/). Utöver detta räcker det med att läsa dokumentationen för de använda modulerna, samt [Googles Oauth2/Xoauth-dokumentation](https://developers.google.com/gmail/imap/xoauth2-protocol) om man vill få en förståelse för vad som händer under the hood.</sub>

<sub>**[Gmail-API](https://developers.google.com/gmail/api/guides/)** - För att skicka mail från vår server å användarens vägnar kommunicerar vi direkt med Googles API. För att göra detta behöver Gmail-API:t aktiveras i vårt Google projekt som vi skapade ovan. Vi anväder os sedan av en nodejs-modul som ett abstraction-lager över apit. Dokumentation för denna modul finns [här](https://github.com/google/google-api-nodejs-client/). Mailen [base64](https://en.wikipedia.org/wiki/Base64)-encodas och föjer [RFC2822-standarden](https://tools.ietf.org/html/rfc2822#appendix-A.2). Det bästa sättet att läsa sig om det är att läsa Googles API-dokumentation, läsa modulens dokumentation, titta på RFC-standarden, och prova sig fram.</sub>

  ### Design
<sub>**Databasdesign**</sub>

<sub>[MongoDB](https://www.mongodb.com/what-is-mongodb) är en dokumentdatabas som lämpar sig väl till mindre datamängder. Vi har skapat modeller som överensstämmer med dataflödena i applikationen, där uppdelningen är "ticket"-modell, "customer"-modell, "settings"-modell. En "ticket" skapas som ett eget object med kundinformation, datum, status, tilldelning till anställd och en lista utav konversationen.</sub>

<sub>**Arkitekturella mönster**</sub>

<sub>På designnivå har vi strukturerat upp sockethanteringen i ett [factorypattern](https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)) på både server- och klientsida.</sub>

<sub>Klienten är strukturerad enligt klassisk Reactdesign med kontainer- och komponentstruktur, som bygger up en ["single-page-application"](https://en.wikipedia.org/wiki/Single-page_application).</sub>

<sub>Eventemitters sköter dataleverens till app.ts som agerar likt ett nav eller en huvudkontroller för hela serverapplikationen. I emailhanteringen har detta implementerats genom [events-eventemitter](https://www.npmjs.com/package/EventEmitter) medans socketfactory klassen levererar data genom typade kanaler med callback funktionalitet.</sub>

<sub>För att få så refaktorerbar kod som möjligt har vi hållit oss till att modellera stora delar av koden genom att skapa klasser som ärver av lämpliga och mestadels egenkonstruerade [interface](https://www.typescriptlang.org/docs/handbook/interfaces.html).</sub>

***

