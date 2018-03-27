#### MILESTONE 1. Project Approval - Inception (Design Approval, Requirements Review, Project Setup)
<sub>**Mål med milestone:** En gemensam fungerande utvecklingsmiljö finns. En struktur för hur vi arbetar med olika features finns. Vi är överens om utseendet på front-end av applikationen och har bekräftat med kunden. Vi har en gemensam vision för projektet som är bekräftad med kunden.</sub>

<sub>**Inom gruppen:**  </sub>  
<sub> * Sätt upp gemensam utvecklings-(och produktions-?)miljö med Docker</sub>  
<sub> * Färdigställ en arkitektur för hela systemet</sub>  
<sub> * Ha ett buildsystem som fungerar med React och Webpack</sub>  
<sub> * Ha identifierat vilka olika components och containers vi behöver</sub>  

<sub>**Mot kunden:**  </sub>  
<sub> * Färdigställ visionsdokument och få det bekräftat av kund</sub>  
<sub> * Gör en mockup för utseendet av react-appen och bekräfta med kund</sub>  
<sub> * Visa arkitektur-diagram över systemet, få bekräftat av kund</sub>  

#### MILESTONE 2. Project Phase - Elaboration (Skeleton) 

**Mål med milestone:** Mail tas emot på Zoho, servern notifieras, klienten notifieras via websocket.

<sub>**Inom gruppen:**  </sub>  
<sub> * Sätta upp vår server som en OAuth-client till Zoho</sub>  
<sub> * Komma åt inkorgen på support@futurum.digital från vår server</sub>  
<sub> * Bli notifierade på vår server när något händer i inkorgen på support@futurum.digital</sub>  
<sub> * Sätt upp en websocket-kontakt mellan React-appen och servern</sub>  
<sub> * Skicka meddelande genom Websocket när ett mail kommer in på servern</sub>  
<sub> * Uppdatera state i React-appen när ett websocketmeddelande kommer in</sub>  

<sub>**Mot kunden:**  </sub>  
<sub> * Del-leverans av systemet, bekräfta att vi är på rätt spår</sub>  

### MILESTONE 3. Expanderad funtionalitet (Ärenden kan filtreras på status på klienten. Status på ärenden kan ändras på klienten, uppdateras då på servern. Mail kan skickas mellan klient, via server, ut till kund.)
* Ha satt upp en MongoDB-databas med dokument för mail
* Spara mail i databasen när de kommer in till servern (titel + body + kund + status + vem som har hand om ärendet)
* Ha klientsidor som visar ärenden baserat på status
* API-endpoints på server som returnerar ärenden baserat på status
Kunna skicka mail från vår server, från support@futurum.digital, till andra mailaddresser, via Zoho API
* API-endpont för att skicka sådana mail
* Klientvy som visar ett enskilt ärende, där ansvarig för, och status på, ärendet kan ändras och en mailkonversion visas, samtmail kan skickas
* Uppdatera databasen när status på ett ärende ändras (API-endpoint snarare än via websocketen, va?)

## MILESTONE 4. Hantering av whitelist (Kundmail kan skötas via klienten och hanteras olika på servern)
* Identifiera hur vi ska spara undan whitelisten. Också MongoDB?
* Sätta upp databashantering för whitelisten
* Sätta upp API-endpoints för att lägga till och ta bort mail från whitelisten
* React-Gränssnitt för att lägga till och ta bort mailadresser från whitelist
* Skicka meddelande till servern när whitelisten uppdateras på klienten
* Enbart skicka mailet vidare från servern till klienten beroende på om avsändaradressen på inkommande mail från finns i whitelist
* Vidarebefodra mail som inte finns i listan till en annan mailaddress

### Senare requirements
* Paginering av ärenden
* Ta bort ärenden
* Sida med inställningar
* Ev statistik på klienten?