## Manuella testfall

#### Acceptanstest 1 - Användare ska kunna autentisera sig mot Gmail via OAuth
<sub>**Krav som testas**: Funktionellt krav #25</sub><br>
<sub>**Förkrav**: Rensa webbläsaren från cookies. En korrekt uppsatt .env-fil i node-mappen.</sub><br>
<sub>**Indata**: Lösenordet till dev@futurumdigital.se.</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: Användaren omdirigeras till '/' och "Alla ärenden"-vyn.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Öppna adressen `localhost:8080/` i valfri webbläsare och tryck "Logga in" för att bli omdirigerad till Googles OAuth-tjänst.</sub><br>
<sub>2. Välj dev@futurumdigital.se (Dev Devsson).</sub><br>
<sub>3. Uppge det korrekta lösenordet.</sub><br>
<sub>4. Tillåt applikationen åtkomst till mailadressen.</sub><br>
<sub>5. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 2 - Användare ska kunna hantera registrerade mailadresser
<sub>**Krav som testas**: Funktionellt krav #18</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad.</sub><br>
<sub>**Indata**: Företag: "Företaget", E-post: [En e-postadress som ni har tillgång till och kan logga in på]</sub><br>
<sub>**Utdata**: Bekräftelse från systemet: **"Kunden har lagts till i kundlistan."**</sub><br>
<sub>**Kontroll av efterkrav**: CRUD-funktionalitet för kunder. Kunden dyker upp i kundlistan och mail kan nu tas emot från kunden som nya ärenden i applikationen.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Kundlista" i menyn.</sub><br>
<sub>2a. Tryck på den runda knappen bredvid "Lägg till kund" för att öppna upp två textrutor.</sub><br>
<sub>3. Skriv in indatan.</sub><br>
<sub>4a. Tryck "Lägg till".</sub><br>
<sub>5. Kontrollera förväntat resultat enligt ovan.</sub><br>

<sub>2b. Tryck på redigerings-knappen bredvid en rad för att öppna upp två textrutor.</sub><br>
<sub>3. Skriv in indatan.</sub><br>
<sub>4b. Tryck "Uppdatera".</sub><br>
<sub>5. Kontrollera förväntat resultat enligt ovan.</sub><br>

<sub>2c. Tryck på ta-bort-knappen bredvid en rad.</sub><br>
<sub>5. Kontrollera förväntat resultat enligt ovan.</sub><br>

#### Acceptanstest 3 - Användare ska kunna hantera ansvariga som kan tilldelas ärenden*
<sub>**Krav som testas**: Funktionellt krav #26</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentiserad.</sub><br>
<sub>**Indata**: Namn: "Namn", E-post: [En e-postadress till den ansvarige]</sub><br>
<sub>**Utdata**: Bekräftelse från systemet: **"Den ansvarige har lagts till i listan."**</sub><br>
<sub>**Kontroll av efterkrav**: CRUD-funktionalitet för de ansvariga. Ansvariga dyker upp i listan för ansvariga och ärenden kan nu tilldelas ansvariga i applikationen.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Inställningar" i menyn.</sub><br>
<sub>2a. Tryck på den runda knappen bredvid "Lägg till ansvarig" för att öppna upp två textrutor.</sub><br>
<sub>3. Skriv in indatan.</sub><br>
<sub>4a. Tryck "Lägg till".</sub><br>
<sub>5. Kontrollera förväntat resultat enligt ovan.</sub><br>

<sub>2b. Tryck på redigerings-knappen bredvid en rad för att öppna upp två textrutor.</sub><br>
<sub>3. Skriv in indatan.</sub><br>
<sub>4b. Tryck "Uppdatera".</sub><br>
<sub>5. Kontrollera förväntat resultat enligt ovan.</sub><br>

<sub>2c. Tryck på ta-bort-knappen bredvid en rad.</sub><br>
<sub>5. Kontrollera förväntat resultat enligt ovan.</sub><br>

#### Acceptanstest 4 - Användare ska få in helt nya mail "real-time" som ärenden från registrerade mailadresser
<sub>**Krav som testas**: Funktionellt krav #15</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns en tillagd kund i kundlistan.</sub><br>
<sub>**Indata**: Ett nytt mail med titel: "Vi har lite problem" och meddelandet "Vi har stött på lite problem och behöver hjälp.".</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: Mailet som skickats från den registrerade mailadressen i kundlistan dyker upp i applikationen (i "Alla ärenden"-vyn) som ett nytt ärende inom 60 sekunder.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Logga in på den mail som har lagts till i kundlistan som en registrerad mailadress.</sub><br>
<sub>2. Skapa ett nytt mail med den indata som nämns ovan med dev@futurumdigital.se som mottagare.</sub><br>
<sub>3. Skicka mailet.</sub><br>
<sub>4. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 5 - Användare ska kunna se listade ärenden som inkommit via mail från registrerade mailadresser
<sub>**Krav som testas**: Funktionellt krav #14</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns ett flertal sparade ärenden (repetera Acceptanstest 3 flera gånger med olika indata).</sub><br>
<sub>**Indata**: —</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: De sparade ärenden som finns i databasen går alla att se som olika ärenden ("tickets") i applikationen.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Alla ärenden"-vyn i menyn.</sub><br>
<sub>2. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 6 - Användare ska kunna få upp en vy med detaljerad information om ett ärende
<sub>**Krav som testas**: Funktionellt krav #23</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns ett sparat ärende.</sub><br>
<sub>**Indata**: —</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: En detaljerad vy av ärendet som har klickats på visas med information om skapelsedatum, tilldelning, status på ärende, kund och eventuella skickade meddelanden i ärendet.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Alla ärenden" i menyn.</sub><br>
<sub>2. Välj ett ärende och klicka på ärenderubriken för att tas vidare till ärendets enskilda vy.</sub><br>
<sub>3. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 7 - Användare ska kunna tilldela en ansvarig till ett ärende
<sub>**Krav som testas**: Funktionellt krav #24</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns ett ärende som ej har blivit tilldelat.</sub><br>
<sub>**Indata**: —</sub><br>
<sub>**Utdata**: Bekräftelse från systemet visas — **"Ärendet har tilldelats Sebastian Borgstedt."**</sub><br>
<sub>**Kontroll av efterkrav**: Ärendet har uppdaterats med den nya tilldelningen och ändringen finns kvar även efter en omladdning av sidan.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Alla ärenden" i menyn.</sub><br>
<sub>2. Välj ett kort med "—" där det står Tilldelad. Klicka på ärenderubriken för att tas vidare till ärendets enskilda vy.</sub><br>
<sub>3. Vid "TILLDELAD:", tryck i rutan för att öppna en dropdown-meny.</sub><br>
<sub>4. Välj "Sebastian Borgstedt".</sub><br>
<sub>5. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 8 - Användare ska kunna ändra status på ärenden
<sub>**Krav som testas**: Funktionellt krav #16</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns ett sparat ärende.</sub><br>
<sub>**Indata**: —</sub><br>
<sub>**Utdata**: Bekräftelse från systemet: **"Status på ärendet har uppdaterats."**</sub><br>
<sub>**Kontroll av efterkrav**: Status för ärendet har uppdaterats och ändringen finns kvar även efter en omladdning av sidan.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Alla ärenden" i menyn.</sub><br>
<sub>2. Välj ett ärende och klicka på ärenderubriken för att tas vidare till ärendets enskilda vy.</sub><br>
<sub>3. Tryck på rutan bredvid "STATUS:" för att öppna en dropdown-meny.</sub><br>
<sub>4. Ändra status till "Genomförd".</sub><br>
<sub>5. Tryck "Nej" i den ruta som dyker upp.</sub><br>
<sub>6. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 9 - Användare ska kunna skicka statusuppdateringen till avsändaren
<sub>**Krav som testas**: Funktionellt krav #20</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns ett sparat ärende.</sub><br>
<sub>**Indata**: —</sub><br>
<sub>**Utdata**: Bekräftelse från systemet: **"Status på ärendet har uppdaterats och skickats till kund."**</sub><br>
<sub>**Kontroll av efterkrav**: Status för ärendet har uppdaterats och ett mail har skickats till kundens e-postadress med statusuppdateringen.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Alla ärenden" i menyn.</sub><br>
<sub>2. Välj ett ärende och klicka på ärenderubriken för att tas vidare till ärendets enskilda vy.</sub><br>
<sub>3. Tryck på rutan bredvid "STATUS:" för att öppna en dropdown-meny.</sub><br>
<sub>4. Ändra status till "Påbörjad".</sub><br>
<sub>5. Tryck "Ja, skicka" i den ruta som dyker upp.</sub><br>
<sub>6. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 10 - Användare ska kunna skicka meddelanden till ärendens avsändare via mail
<sub>**Krav som testas**: Funktionellt krav #19</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns ett sparat ärende.</sub><br>
<sub>**Indata**:  
"Hej!  
Vi kikar på ärendet och återkommer så snart som möjligt.  
Mvh Futurum Digital"</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: I applikationen dyker meddelandet upp som ett nytt svar på tråden nedanför ärendeinformationen. Ett mail skickas till kundens e-postadress med meddelandetexten som ett svar på det ursprungliga mailet.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Alla ärenden" i menyn.</sub><br>
<sub>2. Välj ett ärende och klicka på ärenderubriken för att tas vidare till ärendets enskilda vy.</sub><br>
<sub>3. Tryck på den runda knappen bredvid texten "Skriv ett svar" för att öppna upp en textruta.</sub><br>
<sub>4. Skriv in indatan och tryck "Skicka".</sub><br>
<sub>2. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 11 - Användare ska kunna se meddelande-historik av ärenden
<sub>**Krav som testas**: Funktionellt krav #17</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns ett sparat ärende med meddelandehistorik.</sub><br>
<sub>**Indata**: —</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: Meddelandehistoriken för ärendet går att se under ärendeinformationen, med bland annat det svar som skickades i Acceptanstest 9.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Alla ärenden" i menyn.</sub><br>
<sub>2. Välj samma ärende som användes i Acceptanstest 9 och klicka på ärenderubriken för att tas vidare till ärendets enskilda vy.</sub><br>
<sub>3. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 12 - Mail från icke-registrerade avsändare ska vidarebefordras till annan mailadress
<sub>**Krav som testas**: Funktionellt krav #21</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns en uppsatt mailadress i .env-filen under variabeln `IMAP_FORWARDING_ADDRESS`.</sub><br>
<sub>**Indata**: Ett nytt mail med titel: "Testmail" och meddelande: "Det här mailet ska vidarebefordras."</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: Mailet har vidarebefordrats till mailadressen som är definierad i .env-filen.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Logga in på en mail som inte finns registrerad i applikationen i kundlistan.</sub><br>
<sub>2. Skapa ett nytt mail med den indata som nämns ovan med dev@futurumdigital.se som mottagare.</sub><br>
<sub>3. Skicka mailet.</sub><br>
<sub>4. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 13 - Vid oväntade fel ska mail vidarebefordras till annan mailadress
<sub>**Krav som testas**: Funktionellt krav #22</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns en uppsatt mailadress i .env-filen under variabeln `IMAP_FORWARDING_ADDRESS`.</sub><br>
<sub>**Indata**: Ett nytt mail från registrerad e-postadress. Titel: "Testmail 2", Meddelande: "Det här mailet vidarebefordras på grund av databasfel."</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: Mailet som skickades har vidarebefordrats till den mailadress som är definierad i .env-filen på grund av ett databasfel.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Alla ärenden" i menyn.</sub><br>
<sub>2. Stäng ner databasen genom att köra `docker-compose stop futurum-db` i din terminal.</sub><br>
<sub>3. Skicka ett mail från en mailadress som ligger registrerad i kundlistan med indatan.</sub><br>
<sub>4. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 14 - Inkomna mailsvar på trådar ska orsaka notis på klienten
<sub>**Krav som testas**: Funktionellt krav #27</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns ett sparat ärende.</sub><br>
<sub>**Indata**: Meddelande: "Ett svar på meddelandet."</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: En rund cirkel med en mailikon dyker upp i det övre högra hörnet på ärendet i kortvyn för att indikera att ett nytt, oläst mailsvar från kund finns i ärendet.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till "Alla ärenden" i menyn.</sub><br>
<sub>2. Välj ett ärende, och logga in på den mailadress som ärendet är inskickat av (den mailadress som kunden är registrerad på i kundlistan).</sub><br>
<sub>3. Gå in på mailet för ärendet i inkorgen och svara på ärendet med indatan. Skicka mailsvaret.</sub><br>
<sub>4. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 15 - Systemet ska presentera en anpassad vy för statuskod 404
<sub>**Krav som testas**: Funktionellt krav #29</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad.</sub><br>
<sub>**Indata**: —</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: En sida med texten "404 Not Found" visas.</sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Navigera till `localhost:8080/test`.</sub><br>
<sub>2. Kontrollera förväntat resultat enligt ovan.</sub><br><br>

#### Acceptanstest 16 - Systemet ska skicka ut uppdateringar på data till alla uppkopplade klienter
<sub>**Krav som testas**: Funktionellt krav #29</sub><br>
<sub>**Förkrav**: Applikationen är startad och användaren är autentierad. Det finns ett sparat ärende.</sub><br>
<sub>**Indata**: Meddelande: "Ett svar på meddelandet."</sub><br>
<sub>**Utdata**: —</sub><br>
<sub>**Kontroll av efterkrav**: I alla öppna flikar dyker meddelandet upp som ett nytt svar på tråden nedanför ärendeinformationen. </sub><br>
<sub>**Genomförande**:</sub><br>
<sub>1. Öppna applikationen i ytterligare en flik i webbläsaren med där applikationen körs.</sub><br>
<sub>2. Navigera till "Alla ärenden" i menyn.</sub><br>
<sub>3. Välj ett ärende och klicka på ärenderubriken för att tas vidare till ärendets enskilda vy.</sub><br>
<sub>4. Tryck på den runda knappen bredvid texten "Skriv ett svar" för att öppna upp en textruta.</sub><br>
<sub>5. Skriv in indatan och tryck "Skicka".</sub><br>
<sub>6. Kontrollera förväntat resultat enligt ovan.</sub><br><br>