## MILESTONE 1. Inledande vision
* Sätt upp gemensam utvecklings-(och produktions-?)miljö med Docker
* Färdigställ visionsdokument och få det bekräftat av kund
* Gör en mockup för utseendet av react-appen
* Färdigställ en arkitektur för hela systemet

## MILESTONE 2. Integrera servern mot mailen
* Komma åt inkorgen på support@futurum.digital från vår server
* Bli notifierade på vår server när något händer i inkorgen på support@futurum.digital
* Kunna skicka mail från vår server, från support@futurum.digital, till andra mailaddresser
* Ha en whitelist av "tillåtna" mailadresser, och ta olika actions beroende på om adressen som mailet kommer från finns i denna lista (vidarebefodra mail som inte finns i listan till en annan mailaddress?)

## MILESTONE 3. React-app
* Ha ett buildsystem som fungerar med React och Webpack
* Ha identifierat vilka olika components och containers vi behöver
* (Design - etc - tänker att det beror på vad för components och containers vi bestämmer oss för)
* Gränssnitt för att lägga till och ta bort mailadresser från whitelist
* (Auth är ett senare requirement)

## MILESTONE 4. Integrera mail mot databas
* Ha satt upp en MongoDB-databas med dokument för mail
* Spara mail i databasen när de kommer in till servern (titel + body + kund + status + vem som har hand om ärendet)
* Uppdatera databasen när status på ett ärende ändras

## MILESTONE 5. Websockets
* Sätt upp en websocket-kontakt mellan React-appen och servern
* Skicka meddelande genom Websocket när ett mail kommer in på servern
* Uppdatera state i React-appen när ett websocketmeddelande kommer in

## MILESTONE 6. React-server integration
* Skicka ett meddelande till servern när ansvarig och/eller status för ett ärende ändras (görs detta genom ett API-call eller genom websocketen?)
* Skicka meddelande till servern när whitelisten uppdateras