# UC1 Autentisera en användare
## Huvudscenario
 <sub>1. Börjar när en användare vill komma åt applikationen</sub><br>
 <sub>2. Systemet frågar om användaren vill autentisera och tillåta applikationen åtkomst till mailen</sub><br>
 <sub>3. Systemet omdirigerar användaren till Googles OAuth-tjänst</sub><br>
 <sub>4. Googles inloggningstjänst ber om användarnamn och lösenord</sub><br>
 <sub>5. Google autentiserar användaren och dirigerar tillbaka användaren till systemet</sub>

## Alternativa scenarion
<sub>2b. Användaren tillåter inte autentisering</sub><br>
* <sub>I. Google dirigerar tillbaka användaren till systemet</sub><br>
* <sub>II. Systemet visar ett felmeddelande om att autentiseringen inte tilläts</sub><br>
* <sub>III. Steg 2 i huvudscenario</sub>

<sub>5b. Användaren blir inte autentiserad</sub><br>
* <sub>I. Google dirigerar tillbaka användaren till systemet</sub><br>
* <sub>II. Systemet visar ett felmeddelande om att autentiseringen misslyckades</sub><br>
* <sub>III. Steg 2 i huvudscenario</sub>

## [Krav](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) som relaterar till detta scenario
* <sub> #8</sub>
* <sub> #25</sub>

# UC2 Lägga till ny registrerad användare
## Förutsättningar
<sub>Användaren är autentiserad ex. UC1</sub>

## Huvudscenario
 <sub>1. Börjar när en användare vill lägga till en registrerad avsändare</sub><br>
 <sub>2. Systemet frågar om mailadress och företagsnamn till avsändaren</sub><br>
 <sub>3. Användare förser mailadress och företagsnamn</sub><br>
 <sub>4. Systemet registrerar avsändaren och visar ett meddelande om att avsändaren sparats</sub>

## Alternativa scenarion
<sub>4a. Systemet kunde inte registrera avsändaren (adress finns redan, fel format på mailadress, fel format på företagsnamn)</sub><br>
* <sub>I. Systemet visar ett felmeddelande</sub><br>

## [Krav](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) som relaterar till detta scenario
* <sub> #8</sub>
* <sub> #18</sub>
* <sub> #28</sub>

# UC3 Lägga till ny ansvarig
## Förutsättningar
<sub>Användaren är autentiserad ex. UC1</sub>

## Huvudscenario
 <sub>1. Börjar när en användare vill lägga till en ansvarig</sub><br>
 <sub>2. Systemet frågar om mailadress och namn till ansvarige</sub><br>
 <sub>3. Användare förser mailadress och namn</sub><br>
 <sub>4. Systemet registrerar den ansvarige och visar ett meddelande om att den ansvarige sparats</sub>

## Alternativa scenarion
<sub>4a. Systemet kunde inte registrera den ansvarige (adress finns redan, fel format på mailadress, fel format på namn)</sub><br>
* <sub>I. Systemet visar ett felmeddelande</sub><br>

## [Krav](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) som relaterar till detta scenario
* <sub> #8</sub>
* <sub> #26</sub>
* <sub> #28</sub>

# UC4 Användare tar emot ett ärende
## Förutsättningar
<sub>Applikationen är tillåten åtkomst och användaren är autentiserad ex. UC1</sub><br>
<sub>Avsändaren är en registrerad avsändare ex. UC2</sub>

## Huvudscenario
 <sub>1. Börjar när systemet får in ett nytt mail från en registrerad mailadress</sub><br>
 <sub>2. Systemet skapar och presenterar ett ärende</sub><br>
 <sub>3. Systemet skapar en notis om att ett nytt meddelande inkommit</sub><br>

## Alternativa scenarion
<sub>1a. Börjar när systemet får in ett svar på ett mail till ett redan befintligt ärende</sub><br>
* <sub>I. Systemet skapar en notis om att ett nytt meddelande inkommit</sub>

<sub>2a. Systemet kan inte skapa och presentera ärendet</sub><br>
* <sub>I. Systemet visar ett felmeddelande</sub>

## [Krav](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) som relaterar till detta scenario
* <sub> #8</sub>
* <sub> #14</sub>
* <sub> #15</sub>
* <sub> #27</sub>

# UC5 Ändra status på ärende
## Förutsättningar
<sub>Användaren är autentiserad ex. UC1</sub><br>
<sub>Ärendet finns tillgängligt och har en registrerad avsändare ex. UC2, UC4</sub>

## Huvudscenario
 <sub>1. Börjar när en användare vill ändra status på ett ärende</sub><br>
 <sub>2. Systemet frågar om status på ärende/ärenden</sub><br>
 <sub>3. Användaren väljer att uppdatera status på ett ärende</sub><br>
 <sub>4. Systemet visar en popup-ruta och frågar om användaren vill skicka ärendeuppdateringen till avsändaren</sub><br>
 <sub>5. Användaren väljer att skicka statusuppdateringen till avsändaren</sub><br>
 <sub>6. Systemet stänger popup-rutan och visar ett meddelande om att statusuppdateringen skickats</sub><br>
 <sub>7. Systemet uppdaterar status på ärendet och visar ett meddelande om att status har ändrats</sub>

## Alternativa scenarion
<sub>5a. Användaren väljer att inte skicka statusuppdateringen till avsändaren</sub><br>
* <sub>I. Systemet stänger popup-rutan</sub><br>
* <sub>II. Systemet uppdaterar status på ärendet</sub>

<sub>6a. Meddelandet kunde inte skickas</sub><br>
* <sub>I. Systemet stänger popup-rutan och visar ett felmeddelande</sub><br>
* <sub>II. Systemet uppdaterar inte status på ärendet</sub>
* <sub>III. Systemet visar ett felmeddelande</sub>

## [Krav](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) som relaterar till detta scenario
* <sub> #8</sub>
* <sub> #14</sub>
* <sub> #16</sub>
* <sub> #20</sub>
* <sub> #23</sub>
* <sub> #28</sub>

# UC6 Tilldela ett ärende
## Förutsättningar
<sub>Användaren är autentiserad ex. UC1</sub><br>
<sub>Ärendet finns tillgängligt och har en registrerad avsändare ex. UC2, UC4</sub><br>
<sub>Systemet har registrerade ansvariga ex. UC3</sub><br>
<sub>Ärendet presenteras i den detaljerade vyn</sub>

## Huvudscenario
 <sub>1. Börjar när en användare vill lägga till vem som är ansvarig för ett ärende</sub><br>
 <sub>2. Systemet frågar om vem ärendet är tilldelat</sub><br>
 <sub>3. Användaren tilldelar ärendet till en ansvarig</sub><br>
 <sub>4. Systemet uppdaterar vem som är tilldelad ärendet och visar ett meddelande att uppdateringen utförts</sub>

## Alternativa scenarion
<sub>4a. Systemet kunde inte uppdatera tilldelad till ärendet</sub><br>
* <sub>I. Systemet skickar ett felmeddelande</sub><br>

## [Krav](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) som relaterar till detta scenario
* <sub> #8</sub>
* <sub> #23</sub>
* <sub> #24</sub>
* <sub> #28</sub>

# UC7 Skicka meddelande till avsändare av ärende
## Förutsättningar
<sub>Applikationen är tillåten åtkomst och användaren är autentiserad ex. UC1</sub><br>
<sub>Ärendet finns tillgängligt och har en registrerad avsändare ex. UC2, UC4</sub><br>
<sub>Ärendet presenteras i den detaljerade vyn</sub>

## Huvudscenario
 <sub>1. Börjar när en användare vill skicka ett meddelande till avsändaren av ett ärende</sub><br>
 <sub>2. Systemet frågar om meddelande</sub><br>
 <sub>3. Användaren förser systemet med ett meddelande</sub><br>
 <sub>4. Systemet skickar meddelandet, visar det nya skickade meddelandet i meddelande-historiken, och visar ett meddelande om att meddelandet har skickats</sub>

## Alternativa scenarion
<sub>4a. Meddelandet kunde inte skickas</sub><br>
* <sub>I. Systemet visar ett felmeddelande</sub>

## [Krav](https://github.com/1dv611-futurum-project/futurum-project/wiki/Kravspecifikation) som relaterar till detta scenario
* <sub> #8</sub>
* <sub> #17</sub>
* <sub> #19</sub>
* <sub> #23</sub>
* <sub> #28</sub>