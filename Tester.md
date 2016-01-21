# Tester

### Testmiljö
Ska vi använda oss av ett test-ramverk eller ej?

### Lista av testfall

exempel test

a = Check_if_user_can_upgrade_character_and_saves_in_database()

|Typ av test|Testdata|Metod namn|Kommentar|Resultat|
|----|-------|------|----------:|----------:|
|Registrering av användare|Slumpad testdata|a|artificiell användare skapad med Testdummy|Godkänt|
|Skapa stats table vid registrering|stats table default värdern|b|Körs samtidigt som första testet|Godkänt|
|Försök av registrering av existerande användarnamn och epost|'example' 'example@example.com'|c|artificiell användare skapad av Testdummy|Godkänt|
|Logga in och testar samtliga uppgraderingar i sidan user tills guldet tar slut|username='testUser' password='password'|d|Förskapad användare|Godkänt|
|Logga in och köp samtliga föremål i sidan shop och försök att köpa samma föremål igen|username='testUser' password='password'|f|Förskapad användare|Godkänt|
|Logga ut|username='testUser'|g|Förskapad användare|Godkänt|
|Testar att endast inloggade kommer in||h|Testar alla sidor|Godkänt|