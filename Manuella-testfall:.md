## Testfall m1: 
Navigera till applikationens startsida

#### Beskrivning
Testet säkerställer i sin enkelhet att det visas en sida när användaren besöker startsidan.
 
### Krav som testas 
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

### Krav som testas
 * 4.1

### Förkrav
 * Navigera till http://utbildning.fridaholmstrom.se/panel/login. 

### Indata
 * E-post: admin@salesscenario.com
 * Lösenord: 12345

### Utdata
 * Administratörspanelen visas.

### Genomförande
 * Fyll i e-postadress och lösenord enligt indata. Klicka på “Login”. 

***

## Testfall m3: Inloggning som administratör med felaktiga uppgifter

### Beskrivning 
Testfallet undersöker vad som händer om man använder felaktiga inloggningsuppgifter i inloggningen till administratörspanelen. 

## Krav som testas
 * 4.1

## Förkrav
 * Navigera till http://utbildning.fridaholmstrom.se/panel/login.

## Indata
 * E-post: admin@salesscenario.com
 * Lösenord: abc

## Utdata
 * Felmeddelande. “Either Password or username is not correct!!”. 
 * Ej inloggad. 

## Genomförande
Fyll i e-postadress och lösenord. Klicka på “Login”. 

***

## Testfall m4: 
Inloggad Administratör kan skapa nya experter
### Beskrivning
Testfallet undersöker om den inloggade administratören kan skapa en ny expert

### Krav som testas
 * 5.1

### Förkrav
 * Testfall m2

### Indata
 * Klicka på knapp för att skapa ny expert

### Utdata
 * Den registrerade experten visas i lista.

### Genomförande
 * Klicka på knappen för att skapa en ny expert.

***

## Testfall m5: 
Inloggad Administratör kan ladda upp nya ljudfiler

### Beskrivning
Testfallet undersöker om den inloggade administratören ladda upp en ljudfil  som associeras till vald expert.

### Krav som testas
5.2
### Förkrav
 * Testfall m2

Indata
Klicka på knapp för att skapa ny expert
Utdata
Den registrerade experten visas i lista.
Genomförande
Gå till administrationspanelen. Därefter klicka på knappen för att skapa en ny expert.