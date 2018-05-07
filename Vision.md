# Futurum

## Introduktion

<sub>Futurum Digital arbetar tillsammans med verksamhetsledare och affärsutvecklare för att digitalisera verksamheter och skapa nya möjligheter för produktutveckling. I takt med en ökad kundkrets har det vuxit fram ett allt större behov för en bättre administration och samverkan kring ärendehantering gentemot klienter.</sub>

## Bakgrund och problembeskrivning

<sub>Bakgrunden till idén om en samlad administrationspanel för klient-ärenden har varit ett ökat behov av en bättre översikt och hantering av ärenden för de ansvariga hos Futurum Digital och deras kundklientel. Målet med projektet är att ta fram en administrationshantering för ärenden och kommunikation med klienter via mail, och det är vår uppgift att skapa en användarvänlig administrationsapplikation i syfte att skapa en god kommunikations- och hanteringskanal till nuvarande eller nya klienter. Applikationen ska spegla inboxen för mail-supporten och skapa ärenden i administrationspanelen baserat på innehållet av mailen. Vid ett nytt mail/ärende så ska avsändaren stämmas av mot en lista av registrerade kunder, och även tillhandahålla en hantering för oregistrerade avsändare eller hantering av oväntade fel.</sub>

<sub>Man kan tänka sig en typisk kund till Futurum Digital som fått något slags system utvecklat till deras verksamhet, och som får tekniska problem på detta system. De mailar då Futurum Digitals mailsupport med en titel om problemet och en vidare beskrivning i texten. Mailet ska vidare dyka upp på administrationspanelen som ett ärende (eller "ticket"), med status, eventuell tilldelad ansvarig och med en översikt om mailets innehåll.</sub>

## Förväntade slutanvändare

<sub>De förväntade användarna av systemet är Futurum Digitals egen personal som hanterar supportärenden gentemot kunder. Den typiska användaren av systemet är en ansvarig för klient-ärenden som vill hålla koll på nyinkomna ärenden, få en översikt av nuvarande ärenden samt på ett enkelt sätt kunna markera slutförda uppdrag.</sub>

## Liknande system

<sub>Det finns en del system för mail-och supportadministration, och generellt kan man likna systemet med de olika "Support Ticket"-applikationer som finns tillgängliga. Några ledande tjänster som erbjuder ett sådant system är:</sub>

* <sub>[Zendesk](https://www.zendesk.com/)</sub>
* <sub>[ManageEngine](https://www.manageengine.com/)</sub>
* <sub>[TeamSupport](https://www.teamsupport.com/)</sub>

<sub>Zendesk är troligtvis den mest etablerade tjänsten. Utöver administration genom mail, så erbjuder de även flera olika tjänster såsom chatt, röstsamtal och olika andra kanaler för kommunikation. I Zendesk skapas "tickets" av inkommande mail, och på de mailen så kan man svara, ändra status och svara med status. Det finns även en stilren översikt på de ärenden som finns tillgängliga. Vi kommer försöka ta med stilrenheten och upplägget på presentationen av ärenden från Zendesk.</sub>

<sub>ManageEngine är ett administrationssystem för "tickets" som är mer inriktat på just IT-ärenden. Utöver liknande tjänster som Zendesk erbjuder, så kan man på ManageEngine även skapa projekt och analyser för vidare arbeten på eventuella ärenden. De tjänster som ManageEngine erbjuder skulle kunna ses som en eventuell påbyggnad på systemet.</sub>

<sub>TeamSupport är en tjänst som är främst inriktad på just support-hantering och kundadministration. Tjänsten erbjuder, utöver vad ovan nämnda tjänster erbjuder, statistik på kunder och ärenden samt To-Do-listor för de som använder tjänsten. TeamSupport är en liten mer avskalad variant av support-hantering, och är kanske det som liknar vår tänkta lösning mest.</sub>

<sub>Styrkan hos de konkurrerande systemen är troligtvis en större erfarenhet av utveckling liksom en större support- och användarbas. Vi kommer ta med oss mycket kring hur ärenden visuellt framställs från de ovan nämnda tjänsterna, men även hur man skulle kunna interagera mot ärenden. Eftersom vår lösning ska vara anpassad för Futurum Digitals önskningar, så är vårt system möjligtvis något mer skräddarsytt för just deras behov, vilket talar för att vår lösning skulle kunna vara den mest tilltalande för just Futurum Digital.</sub>

## Baskrav

<sub>1.</sub> <sub> Föredragna tekniker: Node.js, ReactJS, Websockets, MongoDB</sub><br>
<sub>2.</sub> <sub> Systemet ska presentera en grafiskt tilltalande administrationspanel för hantering av supportärenden</sub><br>
<sub>3.</sub> <sub> Systemet ska skapa ärenden av inkomna mail från registrerade avsändare</sub><br>
<sub>4.</sub> <sub> Användare ska kunna hantera, svara och ändra status på ärenden</sub><br>
<sub>5.</sub> <sub> Systemet ska skicka vidare ärenden till en extern mailserver vid oväntade fel eller oregistrerade avsändare</sub>

## Visuell framställning

<img src="https://i.imgur.com/3dSoQKN.png" width="500">
<img src="https://i.imgur.com/uPgESyG.png" width="500">

<br><sub>_Godkänd av kund 28/3._</sub>