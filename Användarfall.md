# UC1 Autentisera en användare
## Huvudscenario
 <sub>1. Börjar när en användare vill autentisera sig</sub><br>
 <sub>2. Systemet frågar om användaren vill autentisera sig</sub><br>
 <sub>3. Systemet omdirigerar användaren till IMAPs OAuth-tjänst</sub><br>
 <sub>4. IMAPs inloggningstjänst ber om användarnamn och lösenord</sub><br>
 <sub>5. IMAP autentiserar användaren och dirigerar tillbaks användaren till systemet</sub>

## Alternativa scenarion
<sub>5a. Användaren blir inte autentiserad</sub><br>
* <sub>I. IMAP dirigerar tillbaks användaren till systemet</sub><br>
* <sub>II. Systemet visar ett felmeddelande om att autentiseringen misslyckades</sub><br>
* <sub>III. Steg 2 i huvudscenario</sub>