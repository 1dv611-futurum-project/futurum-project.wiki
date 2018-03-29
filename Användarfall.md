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

# UC2 Lägga till registrerad avsändare
## Förutsättningar
<sub>Användaren är autentiserad ex. UC1</sub>

## Huvudscenario
 <sub>1. Börjar när en användare lägga till en registrerad avsändare</sub><br>
 <sub>2. Systemet frågar om mailadress och företagsnamn till avsändaren</sub><br>
 <sub>3. Användare förser mailadress och företagsnamn</sub><br>
 <sub>4. Systemet registrerar avsändaren och visar ett meddelande om att avsändaren sparats</sub>

## Alternativa scenarion
<sub>4a. Systemet kunde inte registrera avsändaren (adress finns redan, fel format på mailadress, fel format på företagsnamn)</sub><br>
* <sub>I. Systemet visar ett felmeddelande/sub><br>

# UC3 Ändra status på ärende
## Förutsättningar
<sub>Användaren är autentiserad ex. UC1</sub><br>
<sub>Ärendet finns tillgängligt och har en registrerad avsändare ex. UC2</sub>

## Huvudscenario
 <sub>1. Börjar när en användare vill ändra status på ett ärende</sub><br>
 <sub>2. Systemet frågar om status på ärende/ärenden</sub><br>
 <sub>3. Användaren väljer att uppdatera status på ett ärende</sub><br>
 <sub>4. Systemet visar en popup-ruta och frågar om användaren vill skicka ärendeuppdateringen till avsändaren</sub><br>
 <sub>5. Användaren väljer att skicka statusuppdateringen till avsändaren</sub><br>
 <sub>6. Systemet stänger popup-rutan och visar ett meddelande om att statusuppdateringen skickats</sub><br>
 <sub>7. Systemet uppdaterar status på ärendet</sub>

## Alternativa scenarion
<sub>5a. Användaren väljer att inte skicka statusuppdateringen till avsändaren</sub><br>
* <sub>I. Systemet stänger popup-rutan</sub><br>
* <sub>II. Systemet uppdaterar status på ärendet</sub>

<sub>6a. Meddelandet kunde inte skickas</sub><br>
* <sub>I. Systemet stänger popup-rutan och visar ett felmeddelande</sub><br>
* <sub>II. Systemet uppdaterar inte status på ärendet</sub>

# UC4 Skicka meddelande till ärende
## Förutsättningar
<sub>Användaren är autentiserad ex. UC1</sub><br>
<sub>Ärendet finns tillgängligt och har en registrerad avsändare ex. UC2</sub>

## Huvudscenario
 <sub>1. Börjar när en användare vill skicka ett meddelande till avsändaren av ett ärende</sub><br>
 <sub>2. Systemet frågar om meddelande</sub><br>
 <sub>3. Användaren förser ett meddelande</sub><br>
 <sub>4. Systemet skickar meddelandet och visar det skickade meddelandet i meddelandehistoriken</sub>

## Alternativa scenarion
<sub>4a. Meddelandet kunde inte skickas</sub><br>
* <sub>I. Systemet visar ett felmeddelande</sub>