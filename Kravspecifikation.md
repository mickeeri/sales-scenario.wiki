# Kravspecifikation

## Primära aktörer

#### Administratör
Ska genom en administratörspanel kunna:  
 1. redigera text och bild smidigt och enkelt på webbsidan.
 2. registrera nya experter samt ladda upp tillhörande ljudspår till dem.  
 3. redigera eller inaktivera säljare.  

#### Säljare
 1. Ska kunna lyssna på de olika experterna genom bloggradion.

## Sekundär aktör

#### Expert
 1. Ska kunna bifoga ljudfiler samt information till administratör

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
 1. Applikationen ska fungera väl för samtliga moderna webbläsare.
 2. Applikationen fungerar för olika enheter (smartphone, tablet och pc).
 3. Applikation kräver aktivering av javascript i webbläsaren.

## Användbarhet
1. Applikationen skall fungera i den senaste versionen av följande webbläsare:

 1. Internet Explorer
 2. Edge
 3. Firefox
 4. Chrome
 5. Safari
 6. iOS Safari
 7. Android Browser
 8. Chrome for Android
 9. Opera

2. Applikationen ska vara användarvänligt och modern.
3. Sales Scenarios grafiska profil ska efterföljas. 

## Pålitlighet
 1. Om fel inträffar skall användaren presenteras med ett bra meddelande. 
 2. Notis om applikationen ej kan nå servern.

## Prestanda
 1. Applikationen ska svara snabbt vid sidförfrågan.

## Supportability(Underhåll)
 1. Adminpanel ska ge en enklare hantering av applikationen.
 2. Laravel ger oss en standardiserad arbetsgång för underlätta underhållning.

## Framtida funktionalitet (ej i ordning)
 1. Användare kan betala en summa för att bli premiumanvändare
 2. Premiumanvändare kan chatta med föreläsare.
 3. Applikationen har cache för att minnas en användare uppspelning som pausats eller avbrutits.
 4. Offline first.
 5. Trialfunktion som Premiumanvändare.
 6. Administratör kan återaktivera användare efter borttagning.
 7. Användare kan favoritmarkera experter.
 8. Expert kan ladda upp nya ljudfiler.  
 9. Implementera SSL.


## Funktionella krav (Prioritering är i nummerordning)

#### 1. Ej inloggad användare [(bk 2.1)](https://github.com/rn222cx/1DV411_Grupp3/wiki/Vision#baskrav)
 <pre>
 1.01 -> Registrera sig på applikationen (Användarnamn, Epost, Lösenord)
 1.02 -> Användare kan logga in med Användarnamn och lösenord
 1.03 -> Användare kan välja att logga in med alternativet “Kom ihåg mig”
 1.04 -> Användare kan återställa lösenord med sin E-post
 </pre>
#### 2. Bloggradio [(bk 2)](https://github.com/rn222cx/1DV411_Grupp3/wiki/Vision#baskrav)
 <pre>
 2.01 -> Spela upp mp3 samt mp4 format
 2.02 -> Ljudspelare med möjlighet att spela och pausa ljuduppspelning
 2.03 -> Bild, namn och info ska visas på experten
 2.04 -> Titel på ljudspåret ska visas
 2.05 -> Lista på inlagda ljudspår
 </pre>
#### 3. Inloggad user [(bk 1, bk 2)](https://github.com/rn222cx/1DV411_Grupp3/wiki/Vision#baskrav)
 <pre>
 3.01 -> Användare kan redigera sin epost och sitt lösenord
 3.02 -> Inloggad användare kan använda bloggradion
 3.03 -> Användare kan lista alla säljexperter
 3.04 -> Användare kan sortera experter i bloggradion efter kunskapsområden
 </pre>
#### 4. Ej inloggad administratör (admin-panel) [(bk 3)](https://github.com/rn222cx/1DV411_Grupp3/wiki/Vision#baskrav)
 <pre>
 4.01 -> Logga in med Epost och lösenord
 4.02 -> Återställa lösenord med E-post.
 </pre>
#### 5. Inloggad administratör [(bk 3)](https://github.com/rn222cx/1DV411_Grupp3/wiki/Vision#baskrav)
 <pre>
 5.01 -> Skapa nya experter
 5.02 -> Kan ladda upp nya ljudfiler som kopplas till expert
 5.03 -> En uppladdad podcast har en titel
 5.04 -> Redigera en användares E-post och lösenord.
 5.05 -> Redigera en experts profil
         (namn, profilbild, länk till hemsida, kunskapsområden, infotext)
 5.07 -> Inaktivera användare
 </pre>

#### 6. Expert [(bk 3)](https://github.com/rn222cx/1DV411_Grupp3/wiki/Vision#baskrav)
 <pre>
 6.01 -> Ska helt administreras av admin
 </pre>
