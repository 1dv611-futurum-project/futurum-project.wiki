# Futurum

## Kund med kontaktuppgifter
<sub>Uppdragsgivare är *Futurum Digital*<br>
*Kontaktperson:* Anton K. Myrberg, anton@futurum.digital</sub>

## Uppdragstagare med kontaktuppgifter
<sub>Uppdragstagare är: </sub>
* <sub>Johan Söderlund js223zs@student.lnu.se</sub>
* <sub>Miranda Hammarstedt mirandahammarstedt@gmail.com</sub>
* <sub>Jesper Landmér Pedersen jp222vq@student.lnu.se</sub>
* <sub>Molly Arhammar mopooy@gmail.com</sub>

## Bakgrund till projektets uppkomst
<sub>Futurum Digital sköter idag sin kundkontakt genom flera olika kanaler, och det är svårt att hålla koll på status av varje enskilt projekt på ett överskådligt sätt. Futurum önskar sig en lösning för att samla supportärenden och kundkontakt på en plats.</sub>

## Syfte med projektet
<sub>Syftet med projektet är att samla Futurums kundkommunikation på en och samma plats, och därmed förenkla strukturen för att hålla reda på vilket ärende som hanteras av vem och var i processen varje ärende befinner sig. Detta skulle underlätta Futurum Digitals arbete då mindre tid skulle behöva läggas på administrativa uppgifter.</sub>

## Mål med projektet
<sub>Målet med applikationen är att: </sub>
* <sub>Ha en NodeJS-server som:</sub>
   * <sub>Reagerar på mail som skickas till en specifik Futurum-mailadress</sub>
   * <sub>Sparar dessa i en databas</sub>
   * <sub>Kommunicerar via en Websocket med en React-applikation</sub>
* <sub>Ha en React-klient som:</sub>
   * <sub>Visar Futurum inkomna ärenden så snart de kommer in</sub>
* <sub>Ett mail ska skickas tillbaka ut till kunden när status på något av de inkomna ärendena ändras</sub>

## Begränsningar av projektet
<sub>Tekniker som ska användas:</sub>
* <sub>NodeJS</sub>
* <sub>React</sub>
* <sub>Websockets</sub>
* <sub>MongoDB</sub>

<sub>Den färdiga applikationen ska kunna produktionssättas på kontorets Ubuntu 17.10 OS.</sub>

<sub>Övriga begränsningar är den tid som finns tillgänglig under resursplan, samt att baskrav ska uppfyllas.</sub>

## Resursplan
<sub>Projektets tidsresurs är **180** arbetstimmar per projektdeltagare, till en summa av totalt **720** timmar.
Timmarna ska spenderas som **20** timmar per vecka, per person, under projektets gång. </sub>

## Tidsplan för projektet
<sub>Projektet genomförs som en OpenUP-process på macro-nivå, och är uppdelad i fyra cykler: *Inception*, *Elaboration*, *Construction* och *Transition*.</sub>  
<sub>Det finns även ett fastställt [leveransschema](https://github.com/1dv611-futurum-project/futurum-project/wiki/Leveransschema) för leveranser av färdigställd funktionalitet mot kund.</sub>

|<sub>Vecka</sub>|<sub>Milstenar</sub> |<sub>Delresultat</sub> | <sub>Milsten avklarad</sub> |
|----|-----------|-----------|--------------:|
| <sub>13</sub> |<sub>[MILSTEN 1. Project Approval - Inception (Godkännande av design, Kravgranskning, Projektstruktur)](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar#milsten-1-project-approval---inception-godk%C3%A4nnande-av-design-kravgranskning-projektstruktur)</sub>|<br> <sub>Tidsrapporter</sub>|<sub>v. 13 - 30/3 - 18</sub>|
| <sub>14</sub> | <sub>**(Inception avslutad)** <br> [MILSTEN 2. Project Approval - Inception (Stora tekniska hinder borttagna)](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar#milsten-2-project-approval---inception-stora-tekniska-hinder-borttagna)</sub>| <sub>Vision signerat av kund <br> Risklista <br> Kravspecifikation <br> Tidsrapporter</sub> |<sub>v. 14 - 8/4 - 18</sub>|
| <sub>15</sub> | <sub>Förbered Inception-presentation <br> Granska en annan grupps inlämning av Inception-fasen</sub>|<sub><br> Tidsrapporter</sub>|<sub>v. 15 - 11/4 - 18</sub>|
| <sub>16</sub> |<sub>[MILSTEN 3. Project Phase - Elaboration (Skelett)](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar#milsten-3-project-phase---elaboration-skelett)</sub><br><sub>Presentation av Inception-fasen<br> Skicka material till kursledningen för Inception</sub>|<sub>Färdigställt material för Inception</sub><br><sub>Delleverans till kund</sub>|<sub>v. 16 - 21/4 - 18</sub>|
| <sub>17</sub> | <sub>**(Elaboration avslutad)** <br> [MILSTEN 4. Project Phase - Elaboration (Utökad funktionalitet)](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar#milsten-4-project-phase---elaboration-ut%C3%B6kad-funktionalitet)</sub> |  <sub>Testspecifikation <br> Arkitekturdokument och teknisk specifikation <br> Tidsrapporter</sub>            |<sub>v. 18 - 4/5 - 18</sub>|
| <sub>18</sub> |  <sub>Presentation av Elaboration-fasen <br> Skicka material till kursledningen för Elaboration</sub>|<sub>Färdigställt material för Elaboration <br> Tidsrapporter</sub>|<sub>v. 18 - 4/5 - 18</sub>|
| <sub>19</sub> | |<sub><br> Tidsrapporter</sub>|<sub>v. 19 - 11/5 - 18</sub>|
| <sub>20</sub> | <sub>**(Construction avslutad)** <br>[MILSTEN 5. Project Phase - Construction (Felhantering & hantering av oregistrerade kunder)](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar#milsten-5-project-phase---construction-felhantering--hantering-av-oregistrerade-kunder)</sub>          |<sub>Source code <br> Kravspecifikation <br> Testspecifikation <br> Testrapporter <br> Risklista <br> Tidsrapporter <br> Projektplan <br> Vision <br> Arkitektur och teknisk specifikation <br> Slutrapport <br></sub>|<sub>v. 20 - 14/5 - 18</sub>|
| <sub>21</sub> |           |<sub><br> Tidsrapporter</sub>|<sub>v. 21 - 25/5 - 18</sub>|
| <sub>22</sub> |<sub>[MILSTEN 6. Final Approval - Transition (Fas 1)](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar#milsten-6-final-approval---transition-fas-1)<br>Slutpresentation av projekt</sub>|<sub>Färdig programvara till kund<br> Tidsrapporter</sub>|<sub>v. 22 - 30/5 - 18</sub>|
| <sub>23</sub> | <sub>**(Transition avslutad)** <br>[MILSTEN 7. Final Approval - Transition (Fas 2)](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar#milsten-7-final-approval---transition-fas-2)</sub> |<sub>Färdig programvara <br> Kravspecifikation <br> Testspecifikation <br> Testrapporter <br> Risklista <br> Tidrapporter <br> Projektplan <br> Vision <br> Arkitektur och teknisk specifikation <br> Slutrapport <br></sub>|<sub>v. 22 - 30/5 - 18</sub>|

## Kommunikationsplan
### Mot kund
#### Tid
<sub>Kunden är tillgänglig för att svara på frågor samma dag som han kontaktats, om problemet är litet. Större möten bör tidsbokas några dagar i förväg. Inga regelbundna möten är bestämda, men det är en målbild att bekräfta systemets status med kunden någon gång i veckan.</sub>

#### Plats
<sub>Kunden är öppen för kommunikation över mail, telefon, Asana eller Google Hangouts.</sub>

#### Orsak
<sub>Små problem och funderingar i relation till specifika krav tas över Asana, där man kan kommentera på kravet i fråga. Större möten med hela gruppen för del-leveranser av systemet tas över Google Hangouts. </sub>

### Inom utvecklingsgruppen
<sub>Gruppen kommunicerar med Slack som diskussionsverktyg och Github Projects som planeringsverktyg. På måndagar har gruppen ett handledarmöte och utvärderar förra veckans arbete, och i slutet av varje vecka försöker gruppen ha ett samtal över Slack där man utvärderar status på projektet och planerar nästa veckas arbete.</sub>

## Projektorganisation
### Arbetsmetoder
<sub>Projektet genomförs genom en blandning av OpenUP och Kanban som projektmetodik. OpenUP kan bland annat ses i valet och kategoriseringen av [milstenar](https://github.com/1dv611-futurum-project/futurum-project/wiki/Milstenar), och Kanban i hur uppgifter konkretiseras i form av issues och fördelas över samt rör sig genom de olika [Projects](https://github.com/1dv611-futurum-project/futurum-project/projects) som skapats för projektet.</sub> 

### Ansvarsfördelning
<sub>Projektet har en *projektledare*, en *testansvarig*, en *implementationsansvarig* och en *kund- och kravansvarig*. Det är ansvarigs uppgift att strukturera arbetet kring sitt eget ansvarsområde och se till att det är gjort i tid, och allas uppgift att bidra till slutförandet av de arbetsuppgifter som uppstår under varje område.</sub>

<sub>**Kund- och kravansvarig:** Jesper. </sub>   
<sub>**Implementationsansvarig:** Johan.  </sub>  
<sub>**Testansvarig:** Miranda.  </sub>  
<sub>**Projektledare:** Molly. </sub>     

<sub>Dokumentationsansvaret är delat i gruppen, med varje områdesansvarig som huvudansvarstagande för dokumentationen som faller under det området, enligt följande:</sub>

<sub>**Kundansvarig:** Ansvar för kravspecifikationen + vision. </sub> <br>
<sub>**Implementationsansvarig:** Ansvar för arkitektur + teknisk dokumentation.</sub>  
<sub>**Testansvarig:** Ansvarig för testspecifikation.</sub>  
<sub>**Projektledare:** Ansvarig för projektplan + iterationsplanering. </sub> 
  
<sub>**Alla:** Ansvariga för risklista + testrapporter.</sub>  