### Info
<sub>**Datum:** 4/5 -18</sub>  
<sub>**Version av systemet:** [v0.6](https://github.com/1dv611-futurum-project/futurum-project/releases/tag/0.6)</sub>  
<sub>**Testmiljö:**  Kubuntu 17.10, Chrome 65 x64</sub>  
<sub>**Systemtest:** Regression: 1-4 Se [här](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation).</sub>  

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

#### Nya test
|<sub>Testfall</sub>|<sub>Krav</sub>|<sub>Status</sub>|
|----|--------|------------|
|<sub>[socket-factory-test-suite.ts](https://github.com/1dv611-futurum-project/futurum-project/blob/server/services/node/test/socket-tests/socket-factory-test-suite.ts)</sub>|<sub>#14, #15, #19</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|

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
|<sub>Formaten är olika för datum när de inkommer från mail, sparas i databas och hanteras på klient</sub>| <sub><img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"></sub>|
|<sub>Mailsvar på pågående mailtråd kan inte hanteras av servern</sub>| <sub><img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"></sub>|
|<sub>Statusuppdateringen skickades inte till servern</sub>| <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|

#### Kända buggar som går vidare in i nästa iteration
|<sub>Beskrivning av bugg</sub>|<sub>Ansvar för att lösa</sub>|
|--------|------------|
|<sub>Ibland fungerar inte funktionaliteten att ta bort något från databasen </sub> | <sub>Johan</sub> |
|<sub>Mailsvar på pågående mailtråd kan inte hanteras av servern </sub> | <sub>Molly</sub> |

### Otestade delar av systemet
* <sub>Fler automatiska tester behöver skrivas för integreringen mot databasen allteftersom den utvecklas.</sub> 
* <sub>Integrationstesterna behöver också formaliseras och skrivas ner i form av manuella testfall</sub>

### Analys
<sub>På serversidan har till största delen regressionstester körts medan ny databasfunktionalitet har utvecklats. Initiala tester har lagts upp för att testa websocketen. Veckans stora testinsats är integrationstester av hela systemet inför leverans mot kund - i detta skede har de körts explorativt för att ta de första stegen mot en integration av hela systemet och simulera hur kunden kommer att uppfatta systemet, men de ska utvecklas till att bli formaliserade nedskrivna användartester av hela systemet. Som det är nu är den allmänna känslan att systemet funkar, men eftersom systemet testats så ostrukturerat så kvarstår viss oro som vi hoppas lösa under nästa vecka. Nästa vecka blir också de första användartesterna av systemet utförsa av kund. Kvarstående buggar förs in i [buggprojektet](https://github.com/1dv611-futurum-project/futurum-project/projects/7).</sub>

<sub>mongoose-models-test-suite.ts testar en äldre version av databasmodeller och fungerar inte i denna iteration. Vi planerar att refaktorera test-suiten till slutleverens.</sub>