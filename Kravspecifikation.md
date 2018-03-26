# Kravspecifikation v1.0 2018

## Administrationspanel för hantering av support-ärenden via mail

<sub>Systemet erbjuder en administrationspanel för hantering av support-ärenden på webben. Systemet används av de ansvariga för support-ärenden hos Futurum Digital, och fungerar som en prototyp av företagets framtida support-hantering. Det är därför viktigt att systemet är riktat dels mot användaren men också programmeraren.</sub>

### Process

<sub>Processen och implementation av kraven [kan hittas här](https://github.com/1dv611-futurum-project/futurum-project/projects/2)</sub>

### Specifikationer

#### Begränsningar

|<sub>ID</sub>|<sub>Namn</sub>|<sub>Baskrav</sub>|<sub>Beroenden (ID)</sub>|
|----|-----|------------|-----|
|<sub>#1</sub>|<sub>Systemet ska använda Docker</sub>|<sub>--</sub>|<sub>--</sub>|
|<sub>#2</sub>|<sub>Systemet ska använda Node.js</sub>|<sub>nr.1</sub>|<sub>#1</sub>|
|<sub>#3</sub>|<sub>Systemet ska använda MongoDB</sub>|<sub>nr.1</sub>|<sub>#2</sub>|
|<sub>#4</sub>|<sub>Systemet ska använda ReactJS</sub>|<sub>nr.1</sub>|<sub>#2</sub>|
|<sub>#5</sub>|<sub>Systemet ska använda Websockets</sub>|<sub>nr.1</sub>|<sub>#2</sub>|

#### Projektkrav
|<sub>ID</sub>|<sub>Namn</sub>|<sub>Baskrav</sub>|<sub>Beroenden (ID)</sub>|
|----|-----|------------|-----|
|<sub>#6</sub>|<sub>Dokumentation ska innehålla en Projektplan</sub>|<sub>nr.6</sub>|<sub>--</sub>|
|<sub>#7</sub>|<sub>Dokumentation ska innehålla en Risklista</sub>|<sub>nr.6</sub>|<sub>--</sub>|
|<sub>#8</sub>|<sub>Dokumentation ska innehålla en Vision</sub>|<sub>nr.6</sub>|<sub>--</sub>|
|<sub>#9</sub>|<sub>Dokumentation ska innehålla en Kravspecifikation</sub>|<sub>nr.6</sub>|<sub>#7</sub>|
|<sub>#10</sub>|<sub>Dokumentation ska innehålla en Mjukvaruarkitektur/Teknisk Dokumentation</sub>|<sub>nr.6</sub>|<sub>--</sub>|
|<sub>#11</sub>|<sub>Dokumentation ska innehålla en Testspecifikation </sub>|<sub>nr.6</sub>|<sub>#8</sub>|
|<sub>#12</sub>|<sub>Dokumentation ska innehålla en Testrapport</sub>|<sub>nr.6</sub>|<sub>#10</sub>|
|<sub>#13</sub>|<sub>Dokumentation ska innehålla en Tidsrapport</sub>|<sub>nr.6</sub>|<sub>--</sub>|

#### Kvalitetskrav
|<sub>ID</sub>|<sub>Namn</sub>|<sub>Baskrav</sub>|<sub>Beroenden (ID)</sub>|
|----|-----|------------|-----|
|<sub>#14</sub>|<sub>Systemet ska vara användarvänligt</sub>|<sub>nr.2</sub>|<sub>--</sub>|
|<sub>#15</sub>|<sub>Systemet ska vara säkert</sub>|<sub>nr.2</sub>|<sub>--</sub>|
|<sub>#16</sub>|<sub>Systemet ska följa webbstandarder</sub>|<sub>nr.2</sub>|<sub>--</sub>|
|<sub>#17</sub>|<sub>Systemet ska svara på ny data inom en acceptabel tidsram</sub>|<sub>nr.2</sub>|<sub>--</sub>|
|<sub>#18</sub>|<sub>Systemet ska erbjuda bra svar vid statusuppdatering</sub>|<sub>nr.2</sub>|<sub>--</sub>|

#### Säkerhetskrav
 * <sub>Skydd mot Cross-Site Scripting (XSS)</sub>
 
#### Funktionella krav
 * <sub>Systemet ska använda teknikerna: Node.js, ReactJS, Websockets, MongoDB</sub>