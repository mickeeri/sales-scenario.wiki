# Testspecifikation

### Allmänna testprocedurer
Testningen av projektet kommer att genomföras med testfall där mindre delar av systemet testas, men också av systemtester där vi, med hjälp av flera testfall, testar en specifik del av systemet; exempelvis ett baskrav. Särskild vikt kommer då att läggas vid kvalitetskrav.

#####Testfördelning
För att skriva tester effektivt kommer den som kodat funktionalitet även att testa sin kod. Testerna kommer dock att granskas och godkännas på gemensamt möte, efter implementation i slutet av veckan, innan ny iterationsplanering.

### Testmiljö
Testerna kommer att bestå dels av manuella tester, dels av automatiska tester där vi använder testramverket Integrated. Vi kommer givetvis att testa såväl i lokal som publik miljö. Testningen kommer att ske i moderna webbläsare på en mängd olika enheter: mobiler, surfplattor, datorer etc. 

### Manuella testfall
[Kalkylblad med manuella tester](https://docs.google.com/spreadsheets/d/1-D76faNc3Kuc74oD8OJzH_HKf5gSesR88i4GvBXw2cM/edit#gid=1342687002)

### Automatiska testfall
Testerna körs genom terminalen med kommandot `./vendor/bin/phpunit` för att köra alla tester som är skapade i testmappen. Det går även att exekvera enskilda tester genom att ange sökvägen till testfilen efter `./vendor/bin/phpunit`

Exempel på lyckat test gällande registrering av användare visas nedan.

![testfall](https://github.com/1dv430/rn222cx-project/blob/master/Dokumentation/Bilder/testfall.png)

De tre ensamma punkterna över texten "Time:" har en betydelse: varje punkt indikerar lyckat test och vid misslyckat test indikeras ett rött "F" eller "E" istället för punkt samt ett felmeddelande.

### Testrapport
[Kalkylblad med testrapport](https://docs.google.com/spreadsheets/d/1-D76faNc3Kuc74oD8OJzH_HKf5gSesR88i4GvBXw2cM/edit#gid=1320472906)

[Testrapporter för varje iteration](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter)

