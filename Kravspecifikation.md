# Kravspecifikation

:white_check_mark: = implementerade krav

### Riskkrav
* Fungerande lokal utvecklingsmiljö för pc och mac.
* Smidig ”deploying” mot den server som driftar applikation.
* Hög inlärningskurva med Laravel.
* Delegera arbetsuppgifter till alla.

### Kompabilitet
Applikationen ska fungera i samtliga moderna webbläsare samt de olika enheter smartphone, tablets, pc. Js förutsätts aktiverat för att nå samtliga funktioner.

###Användbarhet
Applikationen skall fungera i senaste version av följande webbläsare
* IE version
* Edge
* Firefox
* Chrome
* Safari
* iOS Safari
* Android Browser
* Chrome for Android
* Opera

Enkel navigation av applikationen  
Podcasten ska vara cool.

###Pålitlighet
* Applikationen skall ej krascha vid normal användning
* Om fel inträffar skall användaren presenteras med ett bra meddelande
* Notis om applikationen ej kan nå servern.

###Prestanda
* Applikationen ska svara snabbt vid sidförfrågan.

###Supportability(Underhåll)
* Admin panel som ger en enklare hantering av applikationen.
* Laravel ger oss ett standardiserad arbetsgång för underlätta underhållning.

###Framtida funktionalitet
1. Användare kan betala en summa för att bli premiumanvändare
2. Premiumanvändare kan chatta med föreläsare.
3. Applikationen har cache för att minnas en användare uppspelning som pausats eller avbrytits.
4. Offline first.
5. Trialfunktion som Premiumanvändare.


###Funktionellakrav 

**1. Ej inloggad användare**
* 01: Registrera ny användare  
  * Användarnamn, Epost, Lösenord
* 02: Användare kan logga in med Epost och lösenord
* 03: Användare kan välja att logga in med alternativet “Kom ihåg mig”
* 04: Användare kan återställa lösenord med sin Epost

**2. Ljud spelare**
* 01: Spela upp mp3 samt mp4 format
* 02: Play/pause/stop ska finnas som val
* 03: En bild på experten ska visas

**3. Inloggad user**
* 01: Användare kan redigera sin epost och lösenord
* 02: Inloggad användare kan använda ljudspelaren.
* 03: Ljudspelare minns historik för inloggad användare. (ej krav extra creed)
* 04: Användare kan favoritmarkera experter. (ej krav extra creed)
* 05: Användare kan lista alla experter
* 06 :Användare kan sortera experter efter kunskapsområden

**4. Ej inloggad administratör (admin-panel)**
* 01: Logga in med Epost och lösenord.

**5. Inloggad administratör**
* 01: Skapa nya experter
* 02: Kan ladda upp nya ljudfiler som kopplas till expert
* 03: En ljudfil har en titel
* 04: Redigera en experts profil
* 05: Redigera användares profil
* 06: Inaktivera/radera användare (ej bestämt)

**6. Inloggad expert** // Ej klart, stefan vill godkänna iaf
* 01: Samma funktionalitet som inloggad user (se krav 2)
* 02: Ändra profilbild
* 03: Ändra länk till hemsida
* 04: Expert skall kunna välja 3st kompetensområden
* 05: Expert skall kunna ändra infotext om sig själv
* 06: Kan ladda upp nya ljudfiler, ej aktiverat


###Funktionella krav listade
:warning: = Ej påbörjat/behandlat/delegerat

|Id  |Ref|Status |Notis|
|----|------------------|------------|--:|
|1-01|:warning:|:warning:|:grey_question:|
|1-02|:warning:|:warning:|:grey_question:|
|1-03|:warning:|:warning:|:grey_question:|
|1-04|:warning:|:warning:|:grey_question:|
|2-01|:warning:|:warning:|:grey_question:|
|2-02|:warning:|:warning:|:grey_question:|
|2-03|:warning:|:warning:|:grey_question:|
|3-01|:warning:|:warning:|:grey_question:|
|3-02|:warning:|:warning:|:grey_question:|
|3-03|:warning:|:warning:|:grey_question:|
|3-04|:warning:|:warning:|:grey_question:|
|3-05|:warning:|:warning:|:grey_question:|
|3-06|:warning:|:warning:|:grey_question:|
|4-01|:warning:|:warning:|:grey_question:|
|5-01|:warning:|:warning:|:grey_question:|
|5-02|:warning:|:warning:|:grey_question:|
|5-03|:warning:|:warning:|:grey_question:|
|5-04|:warning:|:warning:|:grey_question:|
|5-05|:warning:|:warning:|:grey_question:|
|5-06|:warning:|:warning:|:grey_question:|
|6-01|:warning:|:warning:|:grey_question:|
|6-02|:warning:|:warning:|:grey_question:|
|6-03|:warning:|:warning:|:grey_question:|
|6-04|:warning:|:warning:|:grey_question:|
|6-05|:warning:|:warning:|:grey_question:|
|6-06|:warning:|:warning:|:grey_question:|
