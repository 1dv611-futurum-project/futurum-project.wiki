### Info
<sub>**Datum för överlämning:** 31 maj -18 kl. 09.30</sub>  
<sub>**Mötesplats:** Google Hangouts</sub>  
<sub>**Närvarande:** Anton Myrberg (slutkund), Sebastian Borgstedt (slutkund), utvecklingsgrupp</sub>  
<sub>**Version av systemet:** [v1.0](https://github.com/1dv611-futurum-project/futurum-project/releases/tag/v1.0)</sub>  
<br>
<sub>**Leveransen inkluderar:**</sub>  
* <sub>Tillgång till projektets repositorie med kodbasen på Github</sub>  
* <sub>Överlämningsdokument med levererad funktionalitet</sub>  
* <sub>Tillgång till projektets wiki på Github</sub>  

### Levererad funktionalitet
<sub>Följande funktionalitet kan kopplas till [Kravspecifikationen](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) och levereras till kund under slutleveransen:</sub>

* <sub>Autentisering mot Gmail via OAuth för användning av applikationen</sub>  
* <sub>Listning av alla ärenden</sub>  
* <sub>Filtrering av ärenden på status (Ej påbörjad, Påbörjad, Genomförd, Stängd)</sub>  
* <sub>Lägga till, ta bort och redigera kunder med registrerade mailadresser i kundlistan</sub>  
* <sub>Lägga till, ta bort och redigera ansvariga att tilldela ärenden under Inställningar</sub>  
* <sub>Ta emot mail real-time från registrerade kunder i kundlistan och skapa ärenden av dessa</sub>  
* <sub>Ändra status på ett ärende, både i "Alla ärenden"-vyn och enskild kortvy</sub>  
* <sub>Skicka mail till ärendets kund när en statusändring har gjorts</sub>  
* <sub>Tilldela ett ärende till en ansvarig</sub>  
* <sub>Svara på ett ärende och en mailtråd i den enskilda kortvyn</sub>  
* <sub>Ta emot mailsvar i en tråd i ett ärende från kund</sub>  
* <sub>Få upp en notis på ärenden i "Alla ärenden"-vyn om ett ärende har nya, olästa mailsvar från kund</sub>  
* <sub>Inkomna mail från oregistrerade mailadresser vidarebefordras till en fördefinerad mailadress</sub>  
* <sub>Oväntade fel på servern vid inkomna mail, vidarebefordrar mailen till en fördefinerad mailadress</sub>  

### Förslag på vidareutveckling
<sub>Följande funktionalitet är inte med i slutleveransen och kan istället ses som förslag på vidareutveckling av applikationen:</sub>

* <sub>**Hantering av inkomna mail från oregistrerade mailadresser direkt på klienten**. Skulle kunna implementeras som en "separat inkorg" där man kan välja att lägga till avsändaren som en ny kund i kundlistan eller ta bort mailet från listan. I nuläget finns ingen påbörjad implementation kring det här, utan skulle kräva en omfattande tillbyggnad på klienten för hantering av det här, och även en omstrukturering kring hanteringen av mail från oregistrerade mailadresser på servern.</sub>  
* <sub>**Hantera bifogade filer/bilder i inkomna mailsvar**. I nuläget hanterar inte applikationen bilder eller filer som skickas med i ett mail. Textinnehållet i mailet visas som vanligt och utesluter bara det som bifogats. Här behövs det göras justeringar både på klienten och servern, då framför allt servern som behöver hämta ut innehållet från de inkomna mailen, och kan innebära en del jobb för att få att fungera.</sub>  
* <sub>**Anpassningsbara statusfärger på klienten**. Ett proof of concept av det här finns redan implementerat på klienten och finns i kodbasen för projektet. För att implementera det här krävs framför allt stöd på servern men även vissa justeringar av hanteringen av statusfärger på klienten.</sub>  
* <sub>**Visning av avatarsbilder i meddelandehistoriken i vyn för enskilda ärenden**. Det finns redan stöd för det här på klienten, så det som behövs är egentligen att få ut bilden från mailet på servern, vilket inte bör innefatta någon större arbetsinsats.</sub>  