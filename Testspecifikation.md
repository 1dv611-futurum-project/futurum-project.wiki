### Syfte och målsättning
<sub>Det slutgiltiga målet med testningen är att vara säkra på att applikationen som levereras i första hand har en fungerande grundfunktionalitet. Prioritering kommer främst att ligga på att leverera den basfunktionalitet som har efterfrågats av kund. Meningen är att testprocessen ska säkerställa att systemet lever upp till de förväntade kraven. Den basfunktionalitet som har efterfrågats av kund är att applikationen ska kunna hantera inkommande mail, att den ska kunna spara mailen på ett korrekt sätt i databasen, och även kommunicera via en websocket till klienten som sedan renderar ut inkomna meddelanden som ärenden.</sub>

### Verktyg
<sub>För att genomföra olika tester kommer vi att använda oss av följande verktyg:</sub>
* <sub>**Postman**, för att testa mot olika api-routes på servern. Förutsättningen för att det här ska fungera är att man har Postman installerat lokalt och även importerat den Postman Collection som följer med systemet.</sub>
* <sub>**Mocha, Chai och Karma**, för att kunna testa specifika funktioner eller block av kod. För att kunna köra testerna behöver man gå in i en specific Docker container och där i köra `npm run test`.</sub>

### Strategi
<sub>Automatiska tester kommer att användas för att testa basfunktionaliteten beskriven i målsättningen för systemet. Dessa tester kan ses som unit tests och kan testa både mindre, isolerade funktioner eller hela klasser. De automatiserade testerna bör köras varje gång server- eller klientapplikationen startas.</sub>

<sub>Manuella tester genomförs löpande under arbetets gång inom gruppen. Varje gång ny funktionalitet läggs till testas denna först manuellt kontinuerligt under utvecklingens gång innan den anses vara helt färdigställd. Flertalet manuella tester kommer även att behöva genomföras för att kunna simulera att mail inkommer till applikationen.</sub>

<sub>User interface tester genomförs också löpande under utveckling av klienten för att säkerställa att användargränssnittet håller sig tydligt och användarvänligt i enlighet med de kvalitetskrav som har satts upp.</sub>

<sub>Ett begränsat antal användartester kommer att genomföras av kund för att få feedback av de tilltänkta slutanvändarna av systemet. Dessa användartester kommer endast att genomföras vid varje delleverans till kund, och genomförs i den mängd som kunden önskar och hinner med. Resultat från användartester bör prioriteras då de kommer direkt från slutanvändaren.</sub>


### Ansvarsfördelning
<sub>Det övergripande ansvaret som innebär att hålla testspecifikationen uppdaterad, samt se till att testfall skrivs och resultaten rapporteras ligger hos testansvarig (Miranda). Testerna kommer i många fall vara uppdelade mellan klient/server, och därmed ligger också ansvaret för dessa tester hos respektive utvecklingsgrupp. Ansvariga för att skriva och köra tester på servern är i första hand Molly och Johan. Ansvariga för att skriva och köra testfall på klienten är i första hand Miranda och Jesper. Eventuella användartester som kommer behöva göras ansvarar gruppen gemensamt för att genomföra och strukturera upp.</sub>

<sub>Eventuella buggar som upptäcks under testprocessen ska inte pushas upp på Github utan försöka åtgärdas lokalt. Går det inte att åtgärda utan att ta hjälp av annan gruppmedlem som behöver tillgång till samma kod, ska det i så fall skapas en separat branch för att hantera buggen. Branchen får inte mergas in i master förrän buggen är fullständigt åtgärdad. Skulle en bugg mot förmodan hittas i den kod som redan ligger på Github, rapporteras det här i första hand till den som har producerat koden, och i andra hand till nästa medlem som är ansvarig inom området (klient/server). </sub>

## Systemtester
### Systemtest 1: Säkerhet — Kvalitetskrav #8
|<sub>ID</sub>|<sub>Testfall</sub>|<sub>Testform</sub>|<sub>Område</sub>|
|----|--------|------------|---------|
|<sub>T1</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - lyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---lyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T2</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - misslyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---misslyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T3</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - nekad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---nekad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|

### Systemtest 2: Visning av ärenden — Funktionellt krav #13, #16
|<sub>ID</sub>|<sub>Testfall</sub>|<sub>Testform</sub>|<sub>Område</sub>|
|----|--------|------------|---------|
|<sub>T1</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - lyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---lyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T2</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - misslyckad autentisering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---misslyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T3</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - nekad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---nekad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|

### Systemtest 3: Ärendehantering — Funktionellt krav #15, #18, #19
|<sub>ID</sub>|<sub>Testfall</sub>|<sub>Testform</sub>|<sub>Område</sub>|
|----|--------|------------|---------|
|<sub>T1</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - lyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---lyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T2</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - misslyckad autentisering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---misslyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T3</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - nekad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---nekad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|

### Systemtest 4: Hantering av inkommande mail — Funktionellt krav #14, #20, #21
|<sub>ID</sub>|<sub>Testfall</sub>|<sub>Testform</sub>|<sub>Område</sub>|
|----|--------|------------|---------|
|<sub>T1</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - lyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---lyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T2</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - misslyckad autentisering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---misslyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T3</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - nekad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---nekad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|

### Systemtest 5: Registrerade mailadresser — Funktionellt krav #17
|<sub>ID</sub>|<sub>Testfall</sub>|<sub>Testform</sub>|<sub>Område</sub>|
|----|--------|------------|---------|
|<sub>T1</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - lyckad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---lyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T2</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - misslyckad autentisering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---misslyckad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|
|<sub>T3</sub>|<sub>[Autentisera servern mot mailadressen som ska bevakas - nekad autentiering](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---autentisera-servern-mot-mailadressen-som-ska-bevakas---nekad-autentisering)</sub>|<sub>Manuellt</sub>|<sub>Server</sub>|

## Testfall - Server

#### Testfall N - Testnamn
<sub>**Krav som testas**: K1</sub><br>
<sub>**Förkrav**: (ev)</sub><br>
<sub>**Indata**: Vilken indata skall användas?</sub><br>
<sub>**Utdata**: Vilken utdata förväntas?</sub><br>
<sub>**Kontroll av efterkrav**: (ev)</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Först en sak.</sub><br>
<sub>2. Sen en annan.</sub><br><br>


### Manuella tester
#### Testfall 1 - Autentisera servern mot mailadressen som ska bevakas - lyckad autentisering
<sub>**Krav som testas**: #8, #13-#21</sub><br>
<sub>**Förkrav**: -</sub><br>
<sub>**Indata**: .env-fil med variablerna IMAP_CLIENT_ID, IMAP_CLIENT_SECRET och IMAP_USER, kopplade till mailadressen som applikationen kopplas upp mot.</sub><br>
<sub>**Utdata**: Redirect till /</sub><br>
<sub>**Kontroll av efterkrav**: -</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Starta applikationen med docker-compose.</sub><br>
<sub>2. Placera .env-filen i node mappen, bredvid package.json.</sub><br>
<sub>3. Öppna adressen /node/auth/google i valfri webbläsare.</sub><br>
<sub>4. Välj mailen dev@futurumdigital.se.</sub><br>
<sub>5. Uppge det korrekta lösenordet.</sub><br>
<sub>6. Tillåt applikationen åtkomst till mailadressen.</sub><br>
<sub>7. Kontrollera förväntat resultat enligt ovan.</sub><br>
<br>
#### Testfall 2 - Autentisera servern mot mailadressen som ska bevakas - misslyckad autentisering
<sub>**Krav som testas**: #8, #13-#21</sub><br>
<sub>**Förkrav**: -</sub><br>
<sub>**Indata**: .env-fil med variablerna IMAP_CLIENT_ID, IMAP_CLIENT_SECRET och IMAP_USER, kopplade till mailadressen som applikationen kopplas upp mot.</sub><br>
<sub>**Utdata**: Redirect till /node/auth/google/callback?error=access_denied#</sub><br>
<sub>**Kontroll av efterkrav**: -</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Starta applikationen med docker-compose.</sub><br>
<sub>2. Placera .env-filen i node mappen, bredvid package.json.</sub><br>
<sub>3. Öppna adressen /node/auth/google i valfri webbläsare.</sub><br>
<sub>4. Välj mailen dev@futurumdigital.se.</sub><br>
<sub>5. Uppge ett inkorrekt lösenord.</sub><br>
<sub>6. Tillåt applikationen åtkomst till mailadressen.</sub><br>
<sub>7. Kontrollera förväntat resultat enligt ovan.</sub><br>
<br>
#### Testfall 3 - Autentisera servern mot mailadressen som ska bevakas - nekad autentisering
<sub>**Krav som testas**: #8, #13-#21</sub><br>
<sub>**Förkrav**: -</sub><br>
<sub>**Indata**: .env-fil med variablerna IMAP_CLIENT_ID, IMAP_CLIENT_SECRET och IMAP_USER, kopplade till mailadressen som applikationen kopplas upp mot.</sub><br>
<sub>**Utdata**: Redirect till /node/auth/google/callback?error=access_denied#</sub><br>
<sub>**Kontroll av efterkrav**: -</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Starta applikationen med docker-compose.</sub><br>
<sub>2. Placera .env-filen i node mappen, bredvid package.json.</sub><br>
<sub>3. Öppna adressen /node/auth/google i valfri webbläsare.</sub><br>
<sub>4. Välj mailen dev@futurumdigital.se.</sub><br>
<sub>5. Tillåt inte applikationen åtkomst till mailadressen.</sub><br>
<sub>6. Kontrollera förväntat resultat enligt ovan.</sub><br>
<br>


## Testfall - Klient

### Manuella tester

### Användartester