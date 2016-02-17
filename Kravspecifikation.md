# Kravspecifikation

:white_check_mark: = implementerade krav

## Primära aktörer

#### Administratör
Vill kunna genom en administratör panel:  
* redigera text och bild smidigt och enkelt på webbsidan.
* registrera nya experter samt ladda upp tillhörande ljudspår till dem.  
* redigera eller inaktivera säljare och experter vid behov.  

#### Säljare
* Vill kunna lyssna på de olika experterna genom bloggradion.

## Sekundär aktör

#### Expert
* Kunna vidarebefordra ljudfiler samt information till admin.

## Riskkrav
 * Respektive siffra motsvarar kolumn id i [risklistan](https://docs.google.com/spreadsheets/d/1-D76faNc3Kuc74oD8OJzH_HKf5gSesR88i4GvBXw2cM/edit#gid=688292102) för förtydliganden.
  
1. Inlärning Laravel
2. Delegera arbetsuppgifter
3. Utvecklingsmiljö
4. Versionshantering Git
5. Iterationsplanering
6. Hosta applikation
7. Frånvaro
8. Ljuduppspelning
9. Uppladdning ljudspår
10. Projektdeltagare slutar
11. Kundkommunikation
12. Automatiska tester
13. Rättvist fördelad arbetsbörda 

## Kompabilitet
Applikationen ska fungera i samtliga moderna webbläsare samt de olika enheter smartphone, tablets, pc. Js förutsätts aktiverat för att nå samtliga funktioner.

## Användbarhet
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

Applikationen ska vara användarvänligt och modern

## Pålitlighet
* Applikationen skall ej krascha vid normal användning
* Om fel inträffar skall användaren presenteras med ett bra meddelande
* Notis om applikationen ej kan nå servern.

## Prestanda
* Applikationen ska svara snabbt vid sidförfrågan.

## Supportability(Underhåll)
* Admin panel som ger en enklare hantering av applikationen.
* Laravel ger oss ett standardiserad arbetsgång för underlätta underhållning.

## Kvalitétskrav
* Sales Scenarios grafiska profil ska i möjligaste mån efterföljas.

## Framtida funktionalitet (ej i ordning)
1. Användare kan betala en summa för att bli premiumanvändare
2. Premiumanvändare kan chatta med föreläsare.
3. Applikationen har cache för att minnas en användare uppspelning som pausats eller avbrytits.
4. Offline first.
5. Trialfunktion som Premiumanvändare.
7. Ljudspelare minns historik för inloggad användare.
8. Användare kan favoritmarkera experter.
9. Expert kan ladda upp nya ljudfiler.


## Funktionella krav 

#### 1. Ej inloggad användare**
* 01: Registrera ny användare  
  * Användarnamn, Epost, Lösenord
* 02: Användare kan logga in med Användarnamn och lösenord
* 03: Användare kan välja att logga in med alternativet “Kom ihåg mig”
* 04: Användare kan återställa lösenord med sin Epost

#### 2. Bloggradio
* 01: Spela upp mp3 samt mp4 format
* 02: Play/pause/stop ska finnas som val
* 03: Bild och namn ska visas av experten
* 04: Titel på ljudspåret ska visas
* 05: Lista på inlagda ljudspår

#### 3. Inloggad user
* 01: Användare kan redigera sin epost och lösenord
* 02: Inloggad användare kan använda bloggradion.
* 03: Användare kan lista alla experter i bloggradion
* 04 :Användare kan sortera experter i bloggradion efter kunskapsområden

#### 4. Ej inloggad administratör (admin-panel)
* 01: Logga in med Epost och lösenord.

#### 5. Inloggad administratör
* 01: Skapa nya experter
* 02: Kan ladda upp nya ljudfiler som kopplas till expert
* 03: En uppladdad podcast har en titel
* 04: Redigera en användares profil
  * Epost, Lösenord
* 05: Redigera en experts profil
   * Epost, Lösenord, profilbild, länk till hemsida, kunskapsområden, info text.
* 07: Inaktivera användare

#### 6. Expert
* 01: Styrs helt av admin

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
|2-04|:warning:|:warning:|:grey_question:|
|2-05|:warning:|:warning:|:grey_question:|
|3-01|:warning:|:warning:|:grey_question:|
|3-02|:warning:|:warning:|:grey_question:|
|3-03|:warning:|:warning:|:grey_question:|
|3-04|:warning:|:warning:|:grey_question:|
|4-01|:warning:|:warning:|:grey_question:|
|5-01|:warning:|:warning:|:grey_question:|
|5-02|:warning:|:warning:|:grey_question:|
|5-03|:warning:|:warning:|:grey_question:|
|5-04|:warning:|:warning:|:grey_question:|
|5-05|:warning:|:warning:|:grey_question:|
|5-06|:warning:|:warning:|:grey_question:|
|5-07|:warning:|:warning:|:grey_question:|
|6-01|:warning:|:warning:|:grey_question:|