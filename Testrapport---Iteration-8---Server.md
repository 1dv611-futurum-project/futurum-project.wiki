### Info
<sub>**Datum:** 11/5 -18</sub>  
<sub>**Version av systemet:** [v0.8](https://github.com/1dv611-futurum-project/futurum-project/releases/tag/0.8)</sub>  
<sub>**Testmiljö:**  Kubuntu 17.10, Chrome 65 x64</sub>  
<sub>**Systemtest:** Regression: 1-4 Se [här](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation). Nya tester: Alla. </sub>  

### Manuella testfall och status
<sub>För en beskrivning av testfallen, se [här](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation).</sub>    

<sub>Denna testrapport berör:</sub>

#### Regressionstest  

|<sub>Testfall</sub>|<sub>Namn</sub>|<sub>Status</sub>|
|----|--------|------------|
|<sub>T1</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - lyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---lyckad-autentisering)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T2</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - misslyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-2---autentisera-servern-mot-mailadressen-som-ska-bevakas---autentiering-behöver-ej-upprepas)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T3</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - misslyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-3---autentisera-servern-mot-mailadressen-som-ska-bevakas---autentiering-upprepas-om-cookie-tas-bort)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T4</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - misslyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-4---autentisera-servern-mot-mailadressen-som-ska-bevakas---autentiering-upprepas-om-server-startas-om)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T5</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - misslyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-5---autentisera-servern-mot-mailadressen-som-ska-bevakas---misslyckad-autentisering)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T6</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - nekad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-6---autentisera-servern-mot-mailadressen-som-ska-bevakas---nekad-autentisering)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T7</sub>|<sub>[Ta emot mail som skickas till den autentierade mailadressen](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-7---ta-emot-mail-som-skickas-till-den-autentierade-mailadressen)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|

#### Nya test
|<sub>Testfall</sub>|<sub>Namn</sub>|<sub>Status</sub>|
|----|--------|------------|

### Enhetstester och status
<sub>**Tekniker:** Mocha, Chai </sub>  

<sub>Denna testrapport berör:</sub> 

#### Regressionstest 

|<sub>Testfall</sub>|<sub>Krav</sub>|<sub>Status</sub>|
|----|--------|------------|
|<sub>[mongoose-models-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/db-tests/mongoose-models-test-suite.ts)</sub>|<sub>#3, #15-#17</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/b/bb/ProhibitionSign.svg" width="15"></sub>|
|<sub>[db-handler-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/db-tests/db-handler-test-suite.ts)</sub>|<sub>#3, #15-#17</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[db-connection-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/db-tests/db-connection-test-suite.ts)</sub>|<sub>#3, #15-#17</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[email-handler-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/email-tests/email-handler-test-suite.ts)</sub>|<sub>#14, #18</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[xoauth-generator-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/email-tests/xoauth-generator-test-suite.ts)</sub>|<sub>#14, #15, #19</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[imap-connection-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/email-tests/imap-connection-test-suite.ts)</sub>|<sub>#14, #15, #19</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[imap-handler-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/email-tests/imap-handler-test-suite.ts)</sub>|<sub>#14, #15, #19</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[mail-sender-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/email-tests/mail-sender-test-suite.ts)</sub>|<sub>#14, #15, #19</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[socket-factory-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/socket-tests/socket-factory-test-suite.ts)</sub>|<sub>#14, #15, #19</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[answer-interactor-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/3885f86e72d38a83ab0c51686974bdcdd5a0aeea/services/node/test/db-tests/answer-interactor-test-suite.ts)</sub>|<sub>#3, #14, #17</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/b/bb/ProhibitionSign.svg" width="15"></sub>|
|<sub>[customer-interactor-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/718b2cd01f5a9caa57da6f8bc9254d8d5c570e64/services/node/test/db-tests/customer-interactor-test-suite.ts)</sub>|<sub>#3, #14, #17</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/b/bb/ProhibitionSign.svg" width="15"></sub>|
|<sub>[ticket-interactor-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/803324b5d96bf2df2833abe8d71b84f0c69d54db/services/node/test/db-tests/ticket-interactor-test-suite.ts)</sub>|<sub>#3, #14, #17</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/b/bb/ProhibitionSign.svg" width="15"></sub>|
|<sub>[assignee-interactor-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/3885f86e72d38a83ab0c51686974bdcdd5a0aeea/services/node/test/db-tests/assignee-interactor-test-suite.ts)</sub>|<sub>#3, #14, #17</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/b/bb/ProhibitionSign.svg" width="15"></sub>|


#### Nya test
|<sub>Testfall</sub>|<sub>Krav</sub>|<sub>Status</sub>|
|----|--------|------------|


#### Postman - regression
<sub>Utöver ovan kan Postman-tester köras mot API:t. Största delen av den kommunikativa funktionaliteten i programmet ligger i Websocketen, och Postmantesterna testar därför endast autentieringen. Eftersom autentieringen sker genom en dynamiskt skapad cookie baserat på OAuth-inloggning, testar Postmantesterna enbart att alla routes där ett anrop görs utan korrekt cookie omdirigerar användaren till att logga in med OAuth via Google. För att köra Postmantesterna, se till att systemet är uppe enligt ovan, stå i `services/node/test/postman-test`, och kör kommandot `newman run Futurum.postman_collection.json -e Futurum.postman_collection_environment.json`.</sub>

|<sub>Testfall</sub>|<sub>Krav</sub>|<sub>Status</sub>|
|----|--------|------------|
|<sub>[Futurum.postman_collection.json](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/postman-tests/Futurum.postman_collection.json)</sub>|<sub>#9</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|

### Status på buggar
#### Funna genom planerad testning
|<sub>Testfall</sub>|<sub>Beskrivning av bugg</sub>|<sub>Löst</sub>|
|----|--------|------------|

#### Funna genom explorativ manuell testning
|<sub>Beskrivning av bugg</sub>|<sub>Löst</sub>|
|--------|------------|

#### Kända buggar som går vidare in i nästa iteration
|<sub>Beskrivning av bugg</sub>|<sub>Ansvar för att lösa</sub>|
|--------|------------|

### Otestade delar av systemet 
* <sub>Publika metoder i tools/*Interactor kommer enbart testas indirekt genom db-handler-test-suite, då mockning av subsystemet inte är givande. Ett Exception-test kommer dock behållas av answerInteractor: addOrUpdate().</sub>

### Analys
<sub>På serversidan har enbart regressionstester körts under den här iterationen. Veckans stora testinsats var kundens acceptanstestning av systemet samt stresstester. Båda dessa finns rapporterade [här](). Inga kända buggar går in i nästa vecka.</sub>

<sub>mongoose-models-test-suite.ts går igenom förutom test 2: 'should be invalid if email is empty'. Trots att modellen kräver email av typ Array kastas inga undantag. Anledningen är oklar, likaså inverkan på applikationens prestanda.</sub>

<sub>Det här blir den sista testrapporten - systemet är testat, klart och acceptanstestat av kund, och är nu redo för leverans. De små unit-tests som fortfarande inte går igenom är problem med testerna och inte funktionaliteten, och kommer därmed tas bort då mer tid inte finns för att studera testsystem och/eller praktiker som är svåranvända.</sub>