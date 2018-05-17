<sub>**Utförare**: Jesper Pedersen, jp222vq</sub>   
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
* <sub>Installera pluginen [WebsocketSampler](https://github.com/maciejzaleski/JMeter-WebSocketSampler)</sub>
* <sub>Hämta .jmx-filen för stresstesterna ([STRESSTEST.jmx](https://github.com/1dv611-futurum-project/futurum-project/blob/master/test/STRESSTEST.jmx))</sub>
* <sub>Hämta .csv-mockdatan för stresstesterna ([MOCKDATA](https://github.com/1dv611-futurum-project/futurum-project/tree/master/test))</sub>

### Testfall 1 - Åtkomst till servern

<sub>**Beskrivning**: Skapade 1000 klienter som besökte sidan. Testet utfördes med en relativt fylld database. Servern skickade ut 10603 bytes data genom socketen per klient.</sub>   
<sub>**Resultat**: Stötte inte på några fel vid hög belastning på servern och Websocket-kommunikationen.</sub>

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC1%20%C3%85tkomst%20till%20servern/Aggregate%20Report.png)

![Alt text](https://raw.githubusercontent.com/1dv611-futurum-project/futurum-project/master/test/resultat_17_5_2018/TC1%20%C3%85tkomst%20till%20servern/jp%40gc%20-%20Response%20Times%20Over%20Time.png)
