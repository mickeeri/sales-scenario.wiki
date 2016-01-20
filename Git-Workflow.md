#Git workflow
Nedan används svengelska termer, vill man se svenska motsvarigheten kan man titta här: [Git på svenska](https://github.com/bjorne/git-pa-svenska)

Erik har spelat in en kort video där han demonstrerar hur nedanstående workflow kan se ut praktiskt, se den [här](https://youtu.be/Nbt7vji9jKQ)

## Ny kod
1. Skapa en ny branch från master (Det går dock att ha nestlade branches, så om man vill testa en grej man känner sig osäker på när man redan befinner sig i en branch fungerar samma logik). **Namnge branches på ett bra sätt!** "test1" är inte ett bra namn, utan namnet bör ha någonting med den funktionaliteten att göra som man skall utveckla.

2. Skriv din kod, men tänk på att bara hålla dig till den del din branch är avsedd för. Vill du göra andra grejjer? - Skapa en ny branch om det inte finns någon till den delen!

Gör commits och pusha din kod som vanligt, det kommer stanna i din branch. **Gör commits ofta med bra meddelanden**, "Uppdatering" eller "Jag har gjort lite" är inte bra meddelanden.

3. Gör en merge från huvud-branchen (master, om du inte jobbar i nestlade branches) till den branch du jobbar i.
  * Lös eventuella konflikter som uppstår

4. Byt branch till huvud-branchen (master, om du inte jobbar i nestlade branches).

4. Gör en merge från den branchen du jobbade i.

5. Gör en push från huvud-branchen (master, om du inte jobbar i nestlade branches). 

## Redigera/komplettera befintlig kod

Det är det första steget som skiljer sig här:

1. Gör en checkout på den befintliga branchen du vill jobba på. 
Gör sedan en merge från huvud-branchen (master, om du inte jobbar i nestlade branches) till den branch du jobbar i.
  * Lös eventuella konflikter som uppstår
Detta gör man för att se till att koden är uppdaterad innan man börjar göra ändringar.
Sedan fortsätter man som beskrivet ovan


##Hur vi bör jobba
Utöver stegen ovan bör master vara produktions-branchen, d.v.s. det vi kan visa upp kunden varje vecka.

Därför bör vi heller inte skicka all vår kod till den under veckorna, utan vi bör ha en branch per iteration. d.v.s. en som heter "Iteration 1", en som heter "Iteration 2" etc.

###Varför då? 
Vi kan tydligt se hur koden växer fram och se vart vi ligger. Förslagsvis mergas varje iterationsbranch in i master varje fredagsmöte och vi skapar även en branch för nästa iteration som skapas ur föregående branchen.
