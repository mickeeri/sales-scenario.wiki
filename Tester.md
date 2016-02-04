# Tester

### Testspecifikation
Allmänna testprocedurer
Testningen av projektet kommer att genomföras med testfall där mindre delar av systemet testas, men också av systemtester där vi med hjälp av flera testfall testar en specifik del av systemet, exempelvis ett baskrav. Särskild vikt kommer då att läggas vid kvalitetskrav.

### Testmiljö
Testerna kommer att genomföra dels manuell testning, dels automatisk testning med testramverket Integrated.

### Manuella testfall
https://docs.google.com/document/d/12YXIYxiQpARsV1KAs28c30gm0hvcVhgrClsh0txpOfE/edit#heading=h.r0a7hatkrmew

### Automatiska testfall
Testerna körs genom terminalen med kommandot "./vendor/bin/phpunit" för att köra alla tester som är skapade i testmappen, det går även att köra enskilda tester genom att ange sökvägen till test filen efter "./vendor/bin/phpunit"

Exempel på lyckat test av registrering av användare visas nedanför.

![testfall](https://github.com/1dv430/rn222cx-project/blob/master/Dokumentation/Bilder/testfall.png)

De tre ensamma punkterna över texten "Time:" har en betydelse, varje punkt indikerar lyckat test och vid misslyckat test indikeras ett rött "F" eller "E" istället för punkt samt ett felmeddelande.

Automatiska tester kommer finnas från en länk här till google excell

Nedanför är ett exempel på hur det kommer ser ut i excell (artificiell data)

|Test Id|Skapare|Testdata|Metod namn|Kommentar|Resultat|
|----|-------|-------|------|-----------|-----------|
|2-01|RN|Slumpad testdata|Check_if_user_can_register()|artificiell data med faker|Godkänt|
|1-01|RN|username: Roy, password: 1234|Check_if_user_can_login() |Körs samtidigt som första testet|Godkänt|




