# Kravspecifikation

:white_check_mark: = implementerade krav

## Primära aktörer

#### Administratör
Vill kunna genom en administratör panel:  
 1. redigera text och bild smidigt och enkelt på webbsidan.
 2. registrera nya experter samt ladda upp tillhörande ljudspår till dem.  
 3. redigera eller inaktivera säljare och experter vid behov.  

#### Säljare
 1. Vill kunna lyssna på de olika experterna genom bloggradion.

## Sekundär aktör

#### Expert
 1. Kunna vidarebefordra ljudfiler samt information till admin.

## Riskkrav  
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

Ytterligare information finns i [risklistan](https://docs.google.com/spreadsheets/d/1-D76faNc3Kuc74oD8OJzH_HKf5gSesR88i4GvBXw2cM/edit#gid=688292102), för förtydliganden.

## Kompabilitet
 1. Applikationen ska fungera väl för samtliga moderna webbläsare, samt de olika enheter smartphone, tablets, pc. Js 
 2. Applikationen fungerar för olika enheter, såsom smartphone, tablet och pc.
 3. Applikation kräver aktivering av javascript i webbläsaren

## Användbarhet
 * Applikationen skall fungera i senaste version av följande webbläsare
 1. IE version
 2. Edge
 3. Firefox
 4. Chrome
 5. Safari
 6. iOS Safari
 7. Android Browser
 8. Chrome for Android
 9. Opera

Applikationen ska vara användarvänligt och modern

## Pålitlighet
 1. Applikationen skall ej krascha vid normal användning
 2. Om fel inträffar skall användaren presenteras med ett bra meddelande 
 3. Notis om applikationen ej kan nå servern.

## Prestanda
 1. Applikationen ska svara snabbt vid sidförfrågan.

## Supportability(Underhåll)
 1. Admin panel som ger en enklare hantering av applikationen.
 2. Laravel ger oss ett standardiserad arbetsgång för underlätta underhållning.

## Kvalitétskrav
 1. Sales Scenarios grafiska profil ska i möjligaste mån efterföljas.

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

#### 01. Ej inloggad användare**
 * 01.01: Registrera ny användare  
  * Användarnamn, Epost, Lösenord
 * 01.02: Användare kan logga in med Användarnamn och lösenord
 * 01.03: Användare kan välja att logga in med alternativet “Kom ihåg mig”
 * 01.04: Användare kan återställa lösenord med sin Epost

#### 02. Bloggradio
 * 01.01: Spela upp mp3 samt mp4 format
 * 01.02: Play/pause/stop ska finnas som val
 * 01.03: Bild och namn ska visas av experten
 * 01.04: Titel på ljudspåret ska visas
 * 01.05: Lista på inlagda ljudspår

#### 03. Inloggad user
 * 03.01: Användare kan redigera sin epost och lösenord
 * 03.02: Inloggad användare kan använda bloggradion.
 * 03.03: Användare kan lista alla experter i bloggradion
 * 03.04 :Användare kan sortera experter i bloggradion efter kunskapsområden

#### 04. Ej inloggad administratör (admin-panel)
 * 04.01: Logga in med Epost och lösenord.

#### 05. Inloggad administratör
 * 05.01: Skapa nya experter
 * 05.02: Kan ladda upp nya ljudfiler som kopplas till expert
 * 05.03: En uppladdad podcast har en titel
 * 05.04: Redigera en användares profil
  * Epost, Lösenord
 * 05.05: Redigera en experts profil
   * Epost, Lösenord, profilbild, länk till hemsida, kunskapsområden, info text.
 * 05.07: Inaktivera användare

#### 06. Expert
 * 06.01: Styrs helt av admin

###Funktionella krav listade
:warning: = Ej påbörjat/behandlat/delegerat

|Id  |Ref|Status |Notis|
|-----|------------------|------------|--:|
|01.01|:warning:|:warning:|:grey_question:|
|01.02|:warning:|:warning:|:grey_question:|
|01.03|:warning:|:warning:|:grey_question:|
|01.04|:warning:|:warning:|:grey_question:|
|02.01|:warning:|:warning:|:grey_question:|
|02.02|:warning:|:warning:|:grey_question:|
|02.03|:warning:|:warning:|:grey_question:|
|02.04|:warning:|:warning:|:grey_question:|
|02.05|:warning:|:warning:|:grey_question:|
|03.01|:warning:|:warning:|:grey_question:|
|03.02|:warning:|:warning:|:grey_question:|
|03.03|:warning:|:warning:|:grey_question:|
|03.04|:warning:|:warning:|:grey_question:|
|04.01|:warning:|:warning:|:grey_question:|
|05.01|:warning:|:warning:|:grey_question:|
|05.02|:warning:|:warning:|:grey_question:|
|05.03|:warning:|:warning:|:grey_question:|
|05.04|:warning:|:warning:|:grey_question:|
|05.05|:warning:|:warning:|:grey_question:|
|05.06|:warning:|:warning:|:grey_question:|
|05.07|:warning:|:warning:|:grey_question:|
|06.01|:warning:|:warning:|:grey_question:|