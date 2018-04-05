### Syfte och målsättning
<sub>Det slutgiltiga målet med testningen är att vara säkra på att applikationen som levereras i första hand har en fungerande grundfunktionalitet. Prioritering kommer främst att ligga på att leverera den basfunktionalitet som har efterfrågats av kund. Meningen är att testprocessen ska säkerställa att systemet lever upp till de förväntade kraven. Den basfunktionalitet som har efterfrågats av kund är att applikationen ska kunna hantera inkommande mail, att den ska kunna spara mailen på ett korrekt sätt i databasen, och även kommunicera via en websocket till klienten som sedan renderar ut inkomna meddelanden som ärenden.</sub>

### Verktyg
<sub>För att genomföra olika tester kommer vi att använda oss av följande verktyg:</sub>
* <sub>**Postman**, för att testa mot olika api-routes på servern. Förutsättningen för att det här ska fungera är att man har Postman installerat lokalt och även importerat den Postman Collection som följer med systemet.</sub>
* <sub>**Mocha**, för att kunna testa specifika funktioner eller block av kod. För att kunna köra testerna behöver man gå in i en specific Docker container och där i köra `npm run test`.</sub>

### Strategi
<sub>Automatiska tester kommer att användas för att testa basfunktionaliteten beskriven i målsättningen för systemet. Dessa tester kan ses som unit tests och kan testa både mindre, isolerade funktioner eller hela klasser. De automatiserade testerna bör köras varje gång server- eller klientapplikationen startas.</sub>

<sub>Manuella tester genomförs löpande under arbetets gång inom gruppen. Varje gång ny funktionalitet läggs till testas denna först manuellt kontinuerligt under utvecklingens gång innan den anses vara helt färdigställd. Flertalet manuella tester kommer även att behöva genomföras för att kunna simulera att mail inkommer till applikationen.</sub>

<sub>User interface tester genomförs också löpande under utveckling av klienten för att säkerställa att användargränssnittet håller sig tydligt och användarvänligt i enlighet med de kvalitetskrav som har satts upp.</sub>

<sub>Ett begränsat antal användartester kommer att genomföras av kund för att få feedback av de tilltänkta slutanvändarna av systemet. Dessa användartester kommer endast att genomföras vid varje delleverans till kund, och genomförs i den mängd som kunden önskar och hinner med. Resultat från användartester bör prioriteras då de kommer direkt från slutanvändaren.</sub>


## Systemtester
### Systemtest 1 - Funktionellt krav #13
|<sub>ID</sub>|<sub>Testfall</sub>|<sub>Testform</sub>|
|----|--------|------------|
|<sub>T1</sub>|<sub>Testfall 1</sub>|<sub>Manuellt</sub>|
|<sub>T2</sub>|<sub>Testfall 2</sub>|<sub>Automatiskt</sub>|

### Systemtest 2 - Funktionellt krav #14
|<sub>ID</sub>|<sub>Testfall</sub>|<sub>Testform</sub>|
|----|--------|------------|
|<sub>T1</sub>|<sub>Testfall 1</sub>|<sub>Manuellt</sub>|
|<sub>T2</sub>|<sub>Testfall 2</sub>|<sub>Automatiskt</sub>|

## Testfall

#### Testfall 1 - Testnamn
<sub>**Krav som testas**: K1</sub><br>
<sub>**Förkrav**: (ev)</sub><br>
<sub>**Indata**: Vilken indata skall användas?</sub><br>
<sub>**Utdata**: Vilken utdata förväntas?</sub><br>
<sub>**Kontroll av efterkrav**: (ev)</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Först en sak.</sub><br>
<sub>2. Sen en annan.</sub><br><br>


### Manuella tester


### Automatiserade tester


### Användartester