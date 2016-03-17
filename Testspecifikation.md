# Testspecifikation

### Allmänna testprocedurer
Testningen av projektet kommer att genomföras med testfall, där mindre delar av systemet testas, men också av systemtester där vi, med hjälp av flera testfall, testar en specifik del av systemet; exempelvis ett baskrav.

### Testfördelning
För att skriva tester effektivt kommer den som har kodat funktionalitet även att testa sin kod. Testerna kommer dock att granskas och godkännas på gemensamt möte, efter implementation, i slutet av veckan, innan ny iterationsplanering.

### Testmiljö
Testerna kommer att bestå dels av manuella tester, dels av automatiska tester där vi använder testramverket Integrated. Vi kommer givetvis att testa såväl i lokal som publik miljö. Testningen kommer att ske i moderna webbläsare på flera olika enheter: mobiler, surfplattor, datorer etc. 

### Manuella testfall
Manuella tester och hur de utförs beskrivs i [följande dokument](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=1913271607). De är uppdelade efter vilken del av systemet de testar. Kolumnen "Förkrav" specificerar vilka tester eller kriterier som måste uppfyllas innan testet i fråga kan utföras. 

Testernas resultat redovisas i dokumentet [Testrapport](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=1422966507). Utfallet uppdateras under varje iteration. I [testrapporterna på Github](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter) går det att se utfallet för varje enskild iteration.

Vissa funktioner, så som ljuduppspelning, behöver bli testade i flera enheter och webbläsare. Resultatet visas då i följande [dokument](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=903271585). 

### Automatiska testfall
Testerna körs genom att i terminalen ange kommandot `/vendor/bin/phpunit`. Det går även att exekvera enskilda tester genom att ange sökvägen till testfilen efter kommandot. 

Testerna använder sig av en separat databas som enligt standardinställningarna skall heta homestead_test, denna måste skapas manuellt (i din databashanterare såsom PHPMyAdmin), alternativt läggas in i Homestead.yaml om man använder homestead under rubriken "databases". Om du redan har satt upp projektet innan denna databas skapades, behöver du även kopiera över de nya inställningarna från .env.example till din .env-fil.

Vi strävar efter att ha så beskrivande namn på testfunktionerna att de ska vara självdokumenterande. Dessutom går det att ange `/vendor/bin/phpunit --testdox` för att få en lista över testfall med namn och utfall. Detta redovisas i varje iterations testrapport. 

###Användartester
Under slutet av projektet genomförde vi ett mindre användartest för att testa applikationen skarpt mot riktiga användare. Testerna sammanfattas i detta [dokument](
[Kalkylblad med testrapport](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/Anv%C3%A4ndartest.pdf)

[Testrapporter för varje iteration](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter))
### Testrapport
[Kalkylblad med testrapport](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=1422966507)

[Testrapporter för varje iteration](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter)