#Instruktioner

1. Öppna WinSCP eller liknande överföringsprogram.
1. Anslut till server och navigera till applikationsroten.
1. För över katalogerna: 
`/app`
`/resources`
`/storage`
1. Navigera till katalogen `/public`, notera att den kan heta `/public_html` på produktionsservern.
1. För över katalogerna: 
`/public/css`
`/public/img`
`/public/js`
`/public/packages`
1. Gå tillbaka till applikationsroten
1. Kolla att filen `.env` har korrekta värden för databasanslutning. Om det ser felaktigt ut, kontakta ansvarig för produktionsservern. Kolla att `APP_ENV` inte har "local" som värde och att `APP_DEBUG` är satt till "false".
1. Exportera den lokala databasen om det har skett migrationer sedan den senaste överföringen.
1. Säkerställ att filen `\vendor\laravel\framework\src\Illuminate\Foundation\Application.php` rad 357  motsvarar `return $this->basePath.DIRECTORY_SEPARATOR.'public_html';` Detta görs för att mapparna `public` resp. `public_html` heter olika lokalt och på servern. (Ändringen bör ej behöva göras vid en vanlig "veckopublicering")

#Överföringar

##2016-02-05 (Erik)

Resultat av Iteration 2 uppladdat, databas uppdaterad, inga felmeddelanden på produktionsserver. 

##2016-02-12 (Erik & Frida)

Resultat av Iteration 3 uppladdat, databas uppdaterad, inga felmeddelanden på produktionsserver. 

##2016-02-17 (Erik)

Masterbranch överförd på uppdrag av projektgruppen för att testa hittills gjorda implementationer då fel uppstått lokalt, databasen är uppdaterad. Inga felmeddelanden på produktionsserver. 

##2016-02-19 (Erik & Frida)

Masterbranchen med hela veckans arbete överförd. Ej databasen då inga ändringar är gjorda sen sist. Felmeddelanden på servern rörande uppdatering av experter i adminpanelen (valideringsregler).

##2016-02-26 (Frida)

Masterbranchen med hela veckans arbete överförd. Databasen är överflyttad i sin helhet. Några fel finns i publiceringen i explore-vyn

##2016-03-03 (Frida)

Masterbranchen med hela veckans arbete överförd. Databasen har inga ändringar och är därför ej överförd denna gång.

##2016-03-04 (Frida)

Ändring av filen `\vendor\laravel\framework\src\Illuminate\Foundation\Application.php` rad 357 till `return $this->basePath.DIRECTORY_SEPARATOR.'public_html';`

##2016-03-09 (Frida)

Masterbranchen med hela veckans arbete överförd. Databasen är överflyttad i sin helhet. Mer uppdateringar kommer läggas upp under morgondagen.

##2016-03-10 (Frida)

Masterbranchen med uppdateringar från igår överförd. Inga felmeddelanden på servern.

##2016-03-14 (Frida)

Masterbranchen med uppdateringar från dagen överförd. Databasen uppdaterad. Inga felmeddelanden på servern.

##2016-03-15 (Frida)

Flertalet små uppdateringar av enskilda filer samt hela Masterbranchen med uppdateringar från dagen överförd. Inga felmeddelanden på servern.


##2016-03-17 (Erik och Frida)

Applikation är publicerad på kundens server med en tom databas. Alla manuella tester har gåtts igenom utan problem.