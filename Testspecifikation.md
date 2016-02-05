# Testspecifikation

### Allmänna testprocedurer
Testningen av projektet kommer att genomföras med testfall där mindre delar av systemet testas, men också av systemtester där vi med hjälp av flera testfall testar en specifik del av systemet, exempelvis ett baskrav. Särskild vikt kommer då att läggas vid kvalitetskrav.

### Testmiljö
Testerna kommer att bestå dels av manuella tester, dels av automatiska tester där vi använder testramverket Integrated. Vi kommer givetvis att testa såväl i lokal som publik miljö. Testningen kommer att ske i moderna webbläsare på en mängd olika enheter: mobiler, surfplattor, datorer etc. 

### Manuella testfall
[Se dokument](https://docs.google.com/document/d/12YXIYxiQpARsV1KAs28c30gm0hvcVhgrClsh0txpOfE/edit#heading=h.r0a7hatkrmew)

### Automatiska testfall
Testerna körs genom terminalen med kommandot "./vendor/bin/phpunit" för att köra alla tester som är skapade i testmappen. Det går även att exekvera enskilda tester genom att ange sökvägen till testfilen efter "./vendor/bin/phpunit"

Exempel på lyckat test gällande registrering av användare visas nedan.

![testfall](https://github.com/1dv430/rn222cx-project/blob/master/Dokumentation/Bilder/testfall.png)

De tre ensamma punkterna över texten "Time:" har en betydelse, varje punkt indikerar lyckat test och vid misslyckat test indikeras ett rött "F" eller "E" istället för punkt samt ett felmeddelande.

Automatiska tester kommer att finnas från en länk här till google excell

Nedanför är ett exempel på hur det kommer ser ut i excell (artificiell data)

|Test Id|Skapare|Testdata|Metod namn|Kommentar|Resultat|
|----|-------|-------|------|-----------|-----------|
|2-01|RN|Slumpad testdata|Check_if_user_can_register()|artificiell data med faker|Godkänt|
|1-01|RN|username: Roy, password: 1234|Check_if_user_can_login() |Körs samtidigt som första testet|Godkänt|




