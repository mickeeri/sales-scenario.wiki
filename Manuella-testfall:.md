## Testfall m1: 
Navigera till applikationens startsida
#### Beskrivning
Testet säkerställer i sin enkelhet att det visas en sida när användaren besöker startsidan.
 
#### Krav som testas 
 * -

### Förkrav 
 * En version av applikationen finns publicerad på ett webbhotell. 

### Indata
 * Navigera till http://utbildning.fridaholmstrom.se/.

### Utdata
 * En sida med texten “Welcome” visas.
 * En länk “Login” visas. 
 * En länk “Register” visas. 

***

## Testfall m2: 
Logga in som administratör med korrekta uppgifter 
#### Beskrivning
Testfallet undersöker om det går att göra en enkel inloggning och nå administratörspanelen. 

#### Krav som testas
 * 4.1
### Förkrav
 * Navigera till http://utbildning.fridaholmstrom.se/panel/login. 

#### Indata
 * E-post: admin@salesscenario.com
 * Lösenord: 12345

### Utdata
 * Administratörspanelen visas.

### Genomförande
 * Fyll i e-postadress och lösenord enligt indata. Klicka på “Login”. 