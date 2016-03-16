#Git workflow
Nedan används svengelska termer, vill man se svenska motsvarigheten kan man titta här: [Git på svenska](https://github.com/bjorne/git-pa-svenska)

## Ny kod
1. Skapa en ny branch från master. (Det går att ha nestlade branches, så om man vill testa något man känner sig osäker på när man redan befinner sig i en branch fungerar samma logik.) **Namnge branches på ett bra sätt!** "test1" är inte ett bra namn, utan namnet bör ha någonting med den funktionaliteten att göra som man skall utveckla. All funktionalitet som ska implementeras finns i Product Backlog med ett unikt id. **"BL.136 View Player something"** är ett mycket lämpligt namn på en branch.

2. Skriv din kod, men tänk på att bara hålla dig till den del din branch är avsedd för. Vill du göra något annat? - Skapa då en ny branch specifikt avsedd för det. Gör dina commits och pusha din kod som vanligt, det kommer att stanna i din branch. **Gör commits ofta med bra meddelanden**, "Uppdatering" eller "Jag har gjort lite" är inte bra meddelanden.

3. Gör en merge från huvud-branchen (master, om du inte jobbar i nestlade branches) till den branch du jobbar i.
  * Lös eventuella konflikter som uppstår

4. Skapa en pull request på Github.

5. Det är den tekniskt ansvariga som har till uppgift att dra in din kod till mastern. Är det bråttom tar man kontakt med den tekniskt ansvariga för att om möjligt prioritera upp din pull request. 

6. Godkänner tekniskt ansvarige din pull request behöver du inte göra mer. Skulle en konflikt eller dylikt uppstå blir det din uppgift att reda ut denna och därefter commita detta i samma branch. I pull requesten syns då dina ändringar för att konflikten löstes.

## Redigera/komplettera befintlig kod

Det är det första steget som skiljer sig här:

1. Gör en checkout på den befintliga branchen du vill jobba på. 
Gör sedan en merge från huvud-branchen (master, om du inte jobbar i nestlade branches) till den branch du jobbar i.
  * Lös eventuella konflikter som uppstår
Detta gör man för att se till att koden är uppdaterad innan man börjar göra ändringar.
Sedan fortsätter man som beskrivet ovan. 

##Om konflikt uppstår vid mergning

* Öppna master
* Gör en pull
* Öppna den branschen som har konflikten
* Merga in master i den 
* Löser konflikten och pushar upp ändringen i branschen, då uppdateras pull requesten till att den kan mergas

## Issues på Github     
Issues används för att rapportera buggar och annat som ska fixas. När något sådant uppmärksammats lägger man in en issue på detta. För projektet är två projektmedlemmar ansvariga för issueshantering. När någon sedan börjat arbeta med en issue assignar man sig på den. Man blir då ansvarig för att issuen blir gjord och att stänga den.

 