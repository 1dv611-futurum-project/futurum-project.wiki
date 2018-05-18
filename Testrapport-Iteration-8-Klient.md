### Info
<sub>**Datum:** 18/5 -18</sub>  
<sub>**Version av systemet:** [v0.8]()</sub>  
<sub>**Testmiljö:**  Kubuntu 17.10</sub>

### Testfall och status
<sub>För en beskrivning av testfallen, se [här](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation).</sub>    

<sub>Denna testrapport berör:</sub>  

#### Regressionstest 

|<sub>Testfall</sub>|<sub>Namn</sub>|<sub>Status</sub>|
|----|--------|------------|
|<sub>T1</sub>|<sub>[Testfall 1 - Lägga till ny mailadress](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-1---l%C3%A4gga-till-ny-mailadress)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T2</sub>|<sub>[Testfall 2 - Lägga till ny mailadress - felaktig input](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-8---svara-p%C3%A5-ett-%C3%A4rende)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T4</sub>|<sub>[Testfall 4 - Ändra status på ärende - flerkortsvy, uppdatering till kund](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-4---%C3%84ndra-status-p%C3%A5-%C3%A4rende---flerkortsvy-uppdatering-till-kund)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T5</sub>|<sub>[Testfall 5 - Ändra status på ärende - enskild kortvy, utan uppdatering till kund](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-5---%C3%84ndra-status-p%C3%A5-%C3%A4rende---enskild-kortvy-utan-uppdatering-till-kund)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T6</sub>|<sub>[Testfall 6 - Tilldela ärende](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-6---tilldela-%C3%A4rende)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T8</sub>|<sub>[Testfall 8 - Svara på ett ärende](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-8---svara-p%C3%A5-ett-%C3%A4rende)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T9</sub>|<sub>[Testfall 9 - Svara på ett ärende - med radbrytning](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-9---svara-p%C3%A5-ett-%C3%A4rende---med-radbrytning)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|

#### Nya test
|<sub>Testfall</sub>|<sub>Namn</sub>|<sub>Status</sub>|
|----|--------|------------|
|<sub>T3</sub>|<sub>[Testfall 3 - Lägga till ny mailadress - redan registrerad mailadress](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-3---l%C3%A4gga-till-ny-mailadress---redan-registrerad-mailadress)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>T7</sub>|<sub>[Testfall 7 - Tilldela ärende - ta bort tilldelning](https://github.com/1dv611-futurum-project/futurum-project/wiki/Testspecifikation#testfall-7---tilldela-%C3%A4rende---ta-bort-tilldelning)</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|

### Enhetstester
<sub>**Tekniker:**  Karma, chromium-browser, Mocha, Chai, Enzyme</sub>  
<sub>**Paket:**  Components</sub>

#### Regressionstest 

|<sub>Testfall</sub>|<sub>Krav</sub>|<sub>Status</sub>|
|----|--------|------------|
|<sub>[Header.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/Header/Header.unit.spec.tsx)</sub>|<sub>#7</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[Ticket.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/tree/client/services/client/test/components/Ticket)</sub>|<sub>#14</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[AddButton.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/AddButton/AddButton.unit.spec.tsx)</sub>|<sub>#18 - 19</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[ClientList.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/ClientList/ClientList.unit.spec.tsx)</sub>|<sub>#18</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[Message.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/Message/Message.unit.spec.tsx)</sub>|<sub>#19</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[MessageInput.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/MessageInput/MessageInput.unit.spec.tsx)</sub>|<sub>#19</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[TicketOverview.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/TicketOverview/TicketOverview.unit.spec.tsx)</sub>|<sub>#23</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[ClientInput.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/ClientInput/ClientInput.unit.spec.tsx)</sub>|<sub>#18</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[DropDownSelect.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/DropDownSelect/DropDownSelect.unit.spec.tsx)</sub>|<sub>#16, #24</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[Modal.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/Modal/Modal.unit.spec.tsx)</sub>|<sub>#20</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[StatusSelect.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/StatusSelect/StatusSelect.unit.spec.tsx)</sub>|<sub>#16</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|
|<sub>[SnackbarNotice.unit.spec.tsx](https://github.com/1dv611-futurum-project/futurum-project/blob/client/services/client/test/components/SnackbarNotice/SnackbarNotice.unit.spec.tsx)</sub>|<sub>#16</sub>|<sub><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"></sub>|

#### Nya test
|<sub>Testfall</sub>|<sub>Namn</sub>|<sub>Status</sub>|
|----|--------|------------|

### Status på buggar
#### Funna genom planerad testning
|<sub>Testfall</sub>|<sub>Beskrivning av bugg</sub>|<sub>Löst</sub>|
|----|--------|------------|

#### Funna genom explorativ manuell testning
|<sub>Beskrivning av bugg</sub>|<sub>Löst</sub>|
|--------|------------|

#### Kända buggar som går vidare in i nästa iteration
|<sub>Beskrivning av bugg</sub>|<sub>Ansvar för att lösa</sub>|
|--------|------------|


### Otestade delar av systemet
* <sub>Följande testfall: T10</sub> 
* <sub>Enhetstester för StatusColor.tsx, TicketAction.tsx, AssigneeList.tsx, AssigneeInput.tsx</sub>  

### Analys
<sub>Den här iterationen har ytterligare två testfall kunnat gå igenom och därmed återstår det endast ett testfall som ännu inte har fått någon implementerad funktionalitet. Då testfall 10 berör att man ska kunna skicka med formatering i ett meddelande från klienten och det här ses som extrafunktionalitet, så anses det här inte vara någon kritiskt funktionalitet som måste färdigställas och därmed kommer testfall 10 att bortses från inför slutleverans och istället föreslås som vidareutveckling.</sub>

<sub>Inga kända buggar går in i nästa vecka. Veckans stora testinsats genomfördes av kund genom acceptanstesterna, som finns rapporterade i den [fullständiga testrapporten](https://github.com/1dv611-futurum-project/futurum-project/wiki/Fullst%C3%A4ndig-testrapport). Det här kommer vara den sista testrapporten för projektet då systemet nu anses vara så pass vältestat att det är färdigt för leverans. Det saknas ännu några enhetstester för vissa komponenter, men dessa är redan delvis testade genom andra tester eller är endast ett proof of concept och är därför inte kritiska för applikationens helhet.</sub>