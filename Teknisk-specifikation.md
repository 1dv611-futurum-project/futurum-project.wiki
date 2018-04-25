  ### Produktion
<sub>Applikationen kommer isoleras i en Docker-miljö med fyra kontainrar. En vardera för Node-servern, React-klienten, lokal MongDB och NGINX. Applikationen är då förberedd att produktionssättas lokalt hos Futurum Digital och exponeras genom NGINX.</sub>

  ### Språk och tekniker
<sub>Vi använder Typescript genomgående på både server samt klient.</sub> 

<sub>I samarbete med Futurum Digital har vi valt att använda Node som plattform till Servern och följande bibliotek: Express för hosting och routing, Imap till att hantera mail-trafik in och ut från servern, SocketIO till websocketkommunikation internt mellan klient och server, XOAuth2 för autentisering mot Gmail, Mongoose till dokumentdatabasen och ett antal hjälpbibliotek (se package.json i node foldern).</sub>

<sub>Till att rendera och presentera data på klientsidan har vi valt att använda React och Sass till styling. Genom Wepack-dev-server sköts utvecklingsarbetet smidigt och efterliknar kommande produktionsmiljö.</sub>

  ### Design
<sub>**Databasdesign**</sub>

<sub>MongoDB är en dokumentdatabas som lämpar sig väl till mindre datamängder. Vi har skapat modeller som överensstämmer med dataflödena i applikationen, där uppdelningen är "ticket"-modell, "customer"-modell, "settings"-modell. En "ticket" skapas som ett eget object med kundinformation, datum, status, tilldelning till anställd och en lista utav konversationen.</sub>

<sub>**Arkitekturella mönster**</sub>

<sub>På designnivå har vi strukturerat upp sockethanteringen i ett factorypattern på både server- och klientsida.</sub>

<sub>Klienten är strukturerad enligt klassisk Reactdesign med kontainer- och komponentstruktur, som bygger up en "single-page-application".</sub>

<sub>Eventemitters sköter dataleverens till app.ts som agerar likt ett nav eller en huvudkontroller för hela serverapplikationen. I emailhanteringen har detta implementerats genom events-eventemitter medans socketfactory klassen levererar data genom typade kanaler med callback funktionalitet.</sub>

<sub>För att få så refaktorerbar kod som möjligt har vi hållit oss till att modellera stora delar av koden genom att skapa klasser som ärver av lämpliga och mestadels egenkonstruerade interface.</sub>

***

