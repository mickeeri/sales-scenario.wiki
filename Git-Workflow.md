#Git workflow
Nedan används svengelska termer, vill man se svenska motsvarigheten kan man titta här: [Git på svenska](https://github.com/bjorne/git-pa-svenska)

Erik har spelat in en kort video där han demonstrerar hur nedanstående workflow kan se ut praktiskt, se den [här](https://youtu.be/Nbt7vji9jKQ)

## Ny kod
1. Skapa en ny branch från master (Det går dock att ha nestlade branches, så om man vill testa en grej man känner sig osäker på när man redan befinner sig i en branch fungerar samma logik). **Namnge branches på ett bra sätt!** "test1" är inte ett bra namn, utan namnet bör ha någonting med den funktionaliteten att göra som man skall utveckla. All funktionalitet som ska implementeras finns i Product Backlog med ett unikt idé.

####BL.136 View Player something (ett mycket lämpligt namn på branch)

2. Skriv din kod, men tänk på att bara hålla dig till den del din branch är avsedd för. Vill du göra andra grejer? - Skapa en ny branch specifikt avsedd branch inte är skapad! Gör dina commits och pusha din kod som vanligt, det kommer stanna i din branch. **Gör commits ofta med bra meddelanden**, "Uppdatering" eller "Jag har gjort lite" är inte bra meddelanden.

3. Gör en merge från huvud-branchen (master, om du inte jobbar i nestlade branches) till den branch du jobbar i.
  * Lös eventuella konflikter som uppstår

4. Skapa en pull request på Github.

5. Det är den tekniskt ansvariga som har till uppgift att dra in din kod till masterna. Är det bråttom tar man kontakt med den tekniskt ansvariga för att om möjligt prioritera upp din pull request. 

6. Godkänner tekniskt ansvarige din pull request behöver du inte göra mer. Skulle en konflikt eller dylikt uppstå blir det din uppgift att reda ut denna och därefter göra en ny pull request.

## Redigera/komplettera befintlig kod

Det är det första steget som skiljer sig här:

1. Gör en checkout på den befintliga branchen du vill jobba på. 
Gör sedan en merge från huvud-branchen (master, om du inte jobbar i nestlade branches) till den branch du jobbar i.
  * Lös eventuella konflikter som uppstår
Detta gör man för att se till att koden är uppdaterad innan man börjar göra ändringar.
Sedan fortsätter man som beskrivet ovan

##Om konflikt uppstår vid merging

* Öppna master
* Gör en pull
* Öpnna den branschen som har konflikten
* Merga in master i den 
* Löser konflikten och pushar upp ändringen i branschen, då uppdateras pull requesten till att den kan mergas

## Jobba med Issues
För projektet är två personer utsedda att lägga in issues som har sitt ursprung genom utförda tester. För en effektiv hantering för detta använder utvecklingsteamet githubs funktionalitet för issues. Varje Issue får ett unikt id som man lämpligen anger om man behöver skapa en ny branch för issuen specifikt. Finns det en branch sedan tidigare är det fördelaktigt att använda sig av tidigare branch och märka commit med unikt id för issuen.