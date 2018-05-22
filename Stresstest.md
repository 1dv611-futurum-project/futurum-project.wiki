<sub>**Utfärdare**: Jesper Pedersen, jp222vq</sub>   
<sub>**Verktyg**: JMeter</sub>   
<sub>**Plugins**: [WebsocketSampler](https://github.com/maciejzaleski/JMeter-WebSocketSampler)</sub>   
<sub>**Krav som uppfylls**: #11</sub>   
<sub>**Krav som ingår**: #14, #16, #18, #19, #24, #26</sub>   

### Steg för reproduktion

#### Systemet

* <sub>Stäng av JWT-verifiering av sockets i både servern och klienten</sub>  
* <sub>Rensa databasen på all data inför varje testfall (förutom vid test för ärende-interaktion)</sub>  
* <sub>Systemet är startat och körs på http://127.0.0.1:8080</sub>

#### JMeter
* <sub>Installera JMeter@3.1</sub>
* <sub>Installera pluginet [WebsocketSampler](https://github.com/maciejzaleski/JMeter-WebSocketSampler)</sub>
* <sub>Hämta .jmx-filen för stresstesterna ([STRESSTEST.jmx](https://github.com/1dv611-futurum-project/futurum-project/blob/master/test/STRESSTEST.jmx))</sub>
* <sub>Hämta .csv-mockdatan för stresstesterna ([MOCKDATA](https://github.com/1dv611-futurum-project/futurum-project/tree/master/test))</sub>

### Testfall 1 - Åtkomst till servern

<sub>**Beskrivning**: Skapade 1000 klienter som besökte sidan. Testet utfördes med en relativt fylld databas. Servern skickade ut 10603 bytes data genom socketen per klient.</sub>   
<sub>**Resultat**: Den höga belastning gav inget negativt utfall på systemet</sub>   
<sub>**Analys**: Stötte inte på några problem alls. Möjligtvis att efter hälften av anropen så började systemet saktas ner väsentligt.</sub>   
<sub>**Felprocent**: 0%</sub>

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC1%20%C3%85tkomst%20till%20servern/Aggregate%20Report.png)

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC1%20%C3%85tkomst%20till%20servern/jp%40gc%20-%20Response%20Times%20Over%20Time.png)

### Testfall 2 - Fyll kundlistan

<sub>**Beskrivning**: Skapade genom Websockets 1000 kunder med användning av mockdatan för kunder.</sub>   
<sub>**Resultat**: 999 av 1000 kunder lades till.</sub>   
<sub>**Analys**: Stötte inte på några större problem med att lägga till kunder.</sub>   
<sub>**Felprocent**: 1,08%</sub>

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC2%20Fyll%20kundlistan/Aggregate%20Report.png)

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC2%20Fyll%20kundlistan/jp%40gc%20-%20Response%20Times%20Over%20Time.png)

### Testfall 3 - Fyll listan för ansvariga

<sub>**Beskrivning**: Skapade genom Websockets 1000 ansvariga med användning av mockdatan för ansvariga.</sub>   
<sub>**Resultat**: 995 av 1000 kunder lades till.</sub>   
<sub>**Analys**: Stötte inte på några större problem med att lägga till ansvariga. Kunde inte hitta några tydliga anledningar till varför felprocenten skiljde sig med 2 procentenheter från TC2. Eftersom felprocenten ändå är såpass låg kommer ingen ytterligare undersökning göras.</sub>   
<sub>**Felprocent**: 3,32%</sub>

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC3%20Fyll%20listan%20f%C3%B6r%20ansvariga/Aggregate%20Report.png)

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC3%20Fyll%20listan%20f%C3%B6r%20ansvariga/jp%40gc%20-%20Response%20Times%20Over%20Time.png)

### Testfall 4 - Skicka meddelanden

<sub>**Beskrivning**: Skapade genom Websockets 1000 mailsvar till ett befintligt ärende.</sub>   
<sub>**Resultat**: Stötte inte på några större problem med Websockets. Servern slutade skicka mailsvar efter 234 mail. 234 av 1000 mail lyckades skickas.</sub>   
<sub>**Analys**: Gmail:s API har en Usage Limit på 250/mail i sekunden per användare, vilket är den troliga förklaringen till felprocenten. Denna Usage Limit kan ökas mot en kostnad om så önskas av kunden.</sub>   
<sub>**Felprocent**: 5,82%</sub>

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC4%20Skicka%20meddelanden/Aggregate%20Report.png)

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC4%20Skicka%20meddelanden/jp%40gc%20-%20Response%20Times%20Over%20Time.png)

### Testfall 5 - Uppdatera status

<sub>**Beskrivning**: JMeter-tråden loopades 1000 ggr och bytte status mellan Påbörjad, Genomförd och Stängd på ett befintligt ärende.</sub>   
<sub>**Resultat**: 998 av 1000 statusbyten genomfördes.</sub>   
<sub>**Analys**: Stötte inte på några större problem med att byta mellan de olika statusarna. De flesta felen hade med att stänga Websocket-kanalen att göra. Eftersom felprocenten var såpass låg kommer inte ytterligare undersökningar göras.</sub>   
<sub>**Felprocent**: 2,05%</sub>

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC5%20Uppdatera%20status/Aggregate%20Report.png)

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC5%20Uppdatera%20status/jp%40gc%20-%20Response%20Times%20Over%20Time.png)

### Testfall 6 - Tilldela ansvarig

<sub>**Beskrivning**: JMeter-tråden loopades 1000 ggr och tilldelade olika ansvariga till ett befintligt ärende.</sub>   
<sub>**Resultat**: 999 av 1000 tilldelningar av ansvariga genomfördes.</sub>   
<sub>**Analys**: Stötte inte på några större problem med att tilldela en ansvarig till ett ärende. De flesta felen hade att göra med att ändra ansvariga att göra. Eftersom felprocenten var såpass låg kommer inte ytterligare undersökningar göras.</sub>   
<sub>**Felprocent**: 2,05%</sub>

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC6%20Tilldela%20ansvarig/Aggregate%20Report.png)

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC6%20Tilldela%20ansvarig/jp%40gc%20-%20Response%20Times%20Over%20Time.png)