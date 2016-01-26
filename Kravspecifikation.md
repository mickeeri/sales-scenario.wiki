# Kravspecifikation

:white_check_mark: = implementerade krav
:warning: = Ej påbörjat/behandlat/delegerat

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
4. offline first.
5. Trialfunktion som Premiumanvändare.


###Funktionellakrav 

**1. Ej inloggad användare**
* 01: Registrera ny användare
* :white_check_mark: Så här bockar man av krav.
* Användarnamn
* Epost
* Lösenord
* 02: Användare kan logga in med sitt användarnamn och lösenord
* Epost                                                                      /Användarnamn
* Lösenord
* 03: Användare kan välja att logga in med alternativet “Kom ihåg mig”
* 04: Användare kan återställa lösenord med sitt användarnamn


**Inloggad user**
* Användare kan redigera sin epost och lösenord
* Inloggad användare kan använda ljudspelaren.
* Ljudspelare minns historik för inloggad användare. Freebasa! Uppmuntrat
* Användare kan favoritmarkera experter.
* Användare kan lista alla experter
* Användare kan sortera experter efter kunskapsområden

**Inloggad expert**
* Samma funktionalitet som inloggad user (se krav 2)
* Kan ladda upp nya ljudfiler // stefan vill godkänna iaf
* Ändra profilbild
* Ändra länk till hemsida
* Expert skall kunna välja 3st kompetensområden
* Expert skall kunna ändra infotext om sig själv

**Ej inloggad administratör (adimn-panel)**
* Logga in med användarnamn och lösenord.

**Inloggad administratör**
* Kan ladda upp nya ljudfiler som kopplas till expert
* En ljudfil har en titel
* Redigera en experts profilbild
* Redigera en experts länk till hemsida
* Redigera en experts 3 st kompetensområden
* Redigera en experts infotext.
* Redigera användare
* Inaktivera användare

### Funktionella krav: 1

|Id  |Ref|Status |Notis|
|----|------------------|------------|--:|
|1-01|:warning:|:warning:|:grey_question:|
|1-02|:warning:|:warning:|:grey_question:|
|1-03|:warning:|:warning:|:grey_question:|
|1-04|:warning:|:warning:|:grey_question:|

