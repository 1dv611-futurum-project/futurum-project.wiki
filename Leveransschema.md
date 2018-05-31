<sub>Följande leveranser av färdigställd funktionalitet planeras genomföras mot kund.</sub>

|<sub>Datum</sub>|<sub>Namn</sub>|<sub>Status</sub>|
|-------|------------|-------|
|<sub>18 april 2018</sub>|<sub>[Milsten 3: Delleverans av systemet](https://github.com/1dv611-futurum-project/futurum-project/wiki/leveransschema#milsten-3-delleverans-av-systemet)</sub>|<sub>Genomförd</sub>|
|<sub>7 maj 2018</sub>|<sub>[Milsten 4: Delleverans av systemet](https://github.com/1dv611-futurum-project/futurum-project/wiki/leveransschema#milsten-4-delleverans-av-systemet)</sub>|<sub>Genomförd</sub>|
|<sub>16 maj 2018</sub>|<sub>[Milsten 5: Delleverans av systemet](https://github.com/1dv611-futurum-project/futurum-project/wiki/leveransschema#milsten-5-delleverans-av-systemet)</sub>|<sub>Genomförd</sub>|
|<sub>31 maj 2018</sub>|<sub>[Milsten 6: Slutleverans av systemet](https://github.com/1dv611-futurum-project/futurum-project/wiki/Leveransschema#milsten-6-slutleverans-av-systemet)</sub>|<sub>Genomförd</sub>|

## Milsten 3: Delleverans av systemet
<sub>**Datum för leverans**: 18 april 2018</sub>  
<sub>**Leveranssätt**: Demonstration av applikationen via skärmdelning (Google Hangouts)</sub>

<sub>**Levererad funktionalitet**:  
Klienten har ett fullständigt skelett för React-applikationen enligt design mock-up. Servern är integrerad mot mailservern genom IMAP och kan ta emot nya mail. Klient och server kommunicerar genom en Websocket och inkomna mail dyker upp som nya ärende-kort i realtid på klienten.</sub>

<sub>**Feedback från kund**:  
Kund ansåg att applikationen i sitt nuvarande skede tydligt speglade deras vision och var väldigt positiv efter den genomförda demonstrationen. Ett önskemål om eventuell extrafunktionalitet om tid finnes framkom, och det skulle vara att lägga till möjligheten att hantera eventuella mail som inkommer till servern från oregistrerade mailadresser direkt på klienten. Det här skulle lämpligen ske genom en dialog-ruta som frågar om användaren vill antingen lägga till avsändaren som en ny registrerad mailadress och därmed sedan få upp mailet på klienten, eller avvisa mailadressen och avstå från att visa mailet i applikationen.</sub>

## Milsten 4: Delleverans av systemet
<sub>**Datum för leverans**: 7 maj 2018</sub>  
<sub>**Leveranssätt**: Kund har dragit ner en demo-version av projektet och testat på egen dator</sub>

<sub>**Levererad funktionalitet**:  
Förutom funktionaliteten från föregående leverans: Ärenden, kunder och ansvariga sparas i databasen. Status och tilldelning kan uppdateras på ärenden, och statusuppdateringar kan mailas ut till kund. Kunder kan läggas till och tas bort från kundlistan och inkommande mail tas endast emot från registrerade kunder. Mail från oregistrerade kunder hanteras just nu inte. Ansvariga kan svara på ett ärende direkt i ärendevyn för specifika ärenden.</sub>

<sub>**Feedback från kund**:  
Kund var i det stora hela väldigt nöjd med applikationen och tyckte det var smidigt att dra ner demot med Docker och testa på egen dator. Genom kundens explorativa testning framkom några mindre buggar som projektgruppen inte själva noterat och som antecknades. Kund uttryckte även ett önskemål om att få in alla inkommande mail från oregistrerade kunder i en lista under en separat flik i menyn och där i kunna välja vilka ärenden man vill ta emot eller inte. Projektgruppen meddelade att vi kunde försöka implementera detta om tiden räckte till och det inte innebar en alltför stor ändring i den kod vi redan har.</sub>

## Milsten 5: Delleverans av systemet
<sub>**Datum för leverans**: 16 maj 2018</sub>  
<sub>**Leveranssätt**: Kund har dragit ner master-branchen och kört Docker lokalt på egen dator</sub>

<sub>**Levererad funktionalitet**:  
Förutom funktionaliteten från föregående leverans: Ansvariga kan läggas till och tas bort i inställningar. Mail från oregistrerade kunder vidarebefordras till en fördefinierad mailadress. Även oväntade fel i applikationen vidarebefordras till samma mailadress. Om nya mailsvar finns i ett ärende dyker en notis upp på ärendet i kortvyn.</sub>

<sub>**Feedback från kund**:  
Kund lyckades relativt lindrigt få igång projektet med Docker och docker-compose på sin egen dator och kunde därefter gå igenom de Acceptanstester som hade skickats med inför leveransen. Acceptanstesten speglade de funktionella kraven och gick alla igenom på kunds dator. Kund är fortsatt nöjd med applikationen och hade ingenting ytterligare att anmärka på.</sub>

## Milsten 6: Slutleverans av systemet
<sub>**Datum för leverans**: 31 maj 2018</sub>  
<sub>**Leveranssätt**: Kunden forkar repositoriet för vidare utveckling. </sub>

<sub>**Levererad funktionalitet**:  
Förutom funktionaliteten från föregående leverans: Ett överlämningsdokument presenterades för kunden tillsammans med överlämnandet av det Github-repositorie i vilket projektet utvecklats. </sub>

<sub>**Feedback från kund**:  
Kund bekräftade överlämningen och att den görs genom att repositoriet forkas. Kund uttryckte att hela projektet gått över förväntan, att vi med råge uppnått de mål och visioner kund hade för applikationen, och att vi alla skulle uppskatta att arbeta tillsammans igen. Kund uppfattar att applikationen i det närmaste är produktionsredo och att inget övrigt hade kunnat önskas. Överlämningsdokument presenterades och överlämningen bekräftades.
</sub>

