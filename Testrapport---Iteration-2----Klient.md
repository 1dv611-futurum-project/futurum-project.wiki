### Info
<sub>**Datum:** 5/4 -18</sub>  
<sub>**Version av systemet:** [v0.2]()</sub>  
<sub>**Testmiljö:**  Kubuntu 17.10, Chrome 65 x64</sub>

### Testfall och status
<sub>För en beskrivning av testfallen, se [här](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation).</sub>    

<sub>Denna testrapport berör:</sub>  

|<sub>Testfall</sub>|<sub>Namn</sub>|<sub>Status</sub>|
|----|--------|------------|
|<sub>T1</sub>|<sub>[--](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---lyckad-autentisering)</sub>|<sub>--</sub>|

### Enhetstester
<sub>**Tekniker:**  Karma, PhantomJS, Mocha, Chai, Enzyme</sub>  
<sub>**Paket:**  Components</sub>

|<sub>Testfall</sub>|<sub>Status</sub>|<sub>Kommentar</sub>|
|----|--------|------------|
|<sub>[header.test.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/master/services/client/test/components/header.test.tsx)</sub>|<sub>Pass</sub>|<sub>--</sub>|
|<sub>[ticket.test.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/master/services/client/test/components/ticket.test.tsx)</sub>|<sub>Pass</sub>|<sub>--</sub>|
|<sub>[statusSelect.test.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/master/services/client/test/components/statusSelect.test.tsx)</sub>|<sub>Pass</sub>|<sub>--</sub>|

### Otestade delar av systemet
* <sub>Postman eller manuella tester bör användas för att testa de APIet.</sub>  

### Analys
<sub>De delar av systemet som testats med enhetstester är de komponenterna som klienten erhåller. Enhetstesterna är till för att skapa en ram och grundstomme för fortsatt utveckling.</sub>