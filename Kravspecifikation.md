Riskkrav
Fungerande lokal utvecklingsmiljö för pc och mac.
Smidig ”deploying” mot den server som driftar applikation.
Hög inlärningskurva med Laravel.
Delegera arbetsuppgifter till alla.


Kompabilitet
Applikationen ska fungera i samtliga moderna webbläsare samt de olika enheter smartphone, tablets, pc. Js förutsätts aktiverat för att nå samtliga funktioner.
	
Baskrav

Functionality 
Ej inloggad användare
Registrera ny användare
Användarnamn
Epost
Lösenord
Användare kan logga in med sitt användarnamn och lösenord
Epost                                                                      /Användarnamn
Lösenord
Användare kan välja att logga in med alternativet “Kom ihåg mig”
Användare kan återställa lösenord med sitt användarnamn
Inloggad user
Användare kan redigera sin epost och lösenord
Inloggad användare kan använda ljudspelaren.
Ljudspelare minns historik för inloggad användare. Freebasa! Uppmuntrat
Användare kan favoritmarkera experter.
Användare kan lista alla experter
Användare kan sortera experter efter kunskapsområden
Inloggad expert
Samma funktionalitet som inloggad user (se krav 2)
Kan ladda upp nya ljudfiler // stefan vill godkänna iaf
Ändra profilbild
Ändra länk till hemsida
Expert skall kunna välja 3st kompetensområden
Expert skall kunna ändra infotext om sig själv
Ej inloggad administratör (adimn-panel)
Logga in med användarnamn och lösenord.
Inloggad administratör
Kan ladda upp nya ljudfiler som kopplas till expert
En ljudfil har en titel
Redigera en experts profilbild
Redigera en experts länk till hemsida
Redigera en experts 3 st kompetensområden
Redigera en experts infotext.
Redigera användare
Inaktivera användare

Användbarhet
Usability 
Applikationen skall fungera i senaste version av följande webbläsare
IE version
Edge
Firefox
Chrome
Safari
iOS Safari
Android Browser
Chrome for Android
Enkel navigation av applikationen
Podcasten ska vara cool.
		ex. Sidan ska fungera med tabbar utan att använda mus
		ex. Ser bra ut för Färgblinda
		
		


Pålitlighet
Reliability
Applikationen skall ej krascha vid normal användning
Om fel inträffar skall användaren presenteras med ett bra meddelande
Notis om applikationen ej kan nå servern.

Performance 
Prestanda
Applikationen ska svara snabbt vid sidförfrågan.

Underhåll
Supportability
Admin panel som ger en enklare hantering av applikationen.
Laravel ger oss ett standardiserad arbetsgång för underlätta underhållning.

Framtida funktionalitet
1.Användare kan betala en summa för att bli premiumanvändare
Premiumanvändare kan chatta med föreläsare.
Applikationen har cache för att minnas en användare uppspelning som pausats eller avbrytits.
offline first, cascha ljudformat
Trialfunktion som Premiumanvändare.










##Högriskkrav:

:white_check_mark: = implementerade krav

Tillägg 150607:
[Risklista](https://github.com/1dv430/aa223ig-project/wiki/Risklista)

För projektets genomförande var det primärt att eliminera risker ur prio 1 och 2 i prioritetsordning. Då jag inte dokumenterat detta väljer jag att göra ett sent tillägg.

####Prio 1: -> DONE!
Handlar om att få till en lokal utvecklingsmiljö som lirar bra med publiceringsservern. Lösningen blev att köra en Vagrant med Debian. I denna installerades php, mysql med en fil som genererats med puphnet.com

####Prio 2: -> DONE!
Handlade om att efter att ha efter att ha fått till fungerande system (Prio) skapa en applikationsstruktur för samtlig kod, som kunde ligga som en bas för kommande iterationer under construction.

Nödvändiga högriskkrav (1 & 2) var eliminerade inför construction.
Vad gäller andra högriskkrav så blev dessa ej aktuella för projektet. Men aktualiseras sannolikt i framtiden när applikationen ska göras körbar som app på t.ex android och iphone mm.


###Kravspecifikation

### baskrav: 1
Applikationen kan spara fordonets GPS-position vid en resas startmål resp. slutmål.
Detta ska inledningsvis implementeras med javascript.
 
|Id  |Namn              |Typ		 |Ref|Status |Beskrivning			         |Test|Pri|
|----|------------------|------------|--:|-------|-------------------------------|----|--:|
|1-01|Position init     |Funktionellt| AA|	 100%|Position ska mha js kunna läsas|1-01|5-1|
|1-02|Position skickas  |Funktionellt| AA|   100%|Position mottages på serversida|1-02|5-2|
|1-03|Position spars DB |Funktionellt| AA|   100%|Mottagen (1-02) sparas i DB    |1-03|5-3|


### baskrav: 2
Applikationen kan logga en resa med flera GPS-positioneringar. 
 
|Id  |Namn              |Typ		 |Ref|Status |Beskrivning			         |Test|Pri|
|----|------------------|------------|--:|-------|-------------------------------|----|--:|
|2-01|Position intervall|Funktionellt| AA|	  50%|Krav 1 uförst med intervaller  |2-01|6-1|

### baskrav: 3
Applikationen kan spara fordonets körsträcka vid resans start. 
 
|Id  |Namn              |Typ		 |Ref|Status |Beskrivning			         |Test|Pri|
|----|------------------|------------|--:|-------|-------------------------------|----|--:|
|3-01|Körstr. init      |Funktionellt| AA|	 100%|Körstr. matas in i formulär    |3-01|1-1|
|3-02|Körstr. skickas   |Funktionellt| AA|	 100%|Körstr. mottages på serversida |3-02|1-2|
|3-03|Körstr. sparas DB |Funktionellt| AA|   100%|Körstr. (1-02) sparas i DB     |3-03|1-3|

Not:
Inga tester skrivet med bibliotekt phpUnit. Tester har genomförts manuellt.

### baskrav: 4
Applikationen kan spara fordonets körsträcka vid resans slut. 
 
|Id  |Namn              |Typ		 |Ref|Status |Beskrivning			         |Test|Pri|
|----|------------------|------------|--:|-------|-------------------------------|----|--:|
|4-01|Körstr. init      |Funktionellt| AA|	 100%|Körstr. matas in i formulär    |4-01|2-1|
|4-02|Körstr. skickas   |Funktionellt| AA|   100%|Körstr. mottages på serversida |4-02|2-2|
|4-03|Körstr. sparas DB |Funktionellt| AA|   100%|Körstr. (1-02) sparas i DB     |4-03|2-3|

Not:
Inga tester skrivet med bibliotekt phpUnit. Tester har genomförts manuellt.

### baskrav: 5
5. Applikationen kan dig ett fordons milkostnad baserad på insamlad data.

Baskrav behålls med för avsikt att implementera i efterkommande release.
 
|Id  |Namn              |Typ		 |Ref|Status |Beskrivning			         |Test|Pri|
|----|------------------|------------|--:|-------|-------------------------------|----|--:|
|    |                  |			 |   |	  	 |                               |    |7-1|

### baskrav: 6
6. Applikationen kan sparan körsträckan på ett valt projekt.
 
|Id  |Namn              |Typ		 |Ref|Status |Beskrivning			         |Beroende|Test|Pri|
|----|------------------|------------|--:|-------|-------------------------------|--------|----|--:|
|6-01|Projektresa       |Funktionellt| AA|	 100%|Projekt väljs i dropdown       |    1-02|6-01|3-1|
|6-02|Projekt. skickas  |Funktionellt| AA|	 100%|Projekt. mottages på serversida|    4-XX|6-02|3-2|
|6-03|Proj. sparas i DB |Funktionellt| AA|	 100%|Projekt. mottages på serversida|    4-XX|6-03|3-2|

Not:
Inga tester skrivet med bibliotekt phpUnit. Tester har genomförts manuellt.


### baskrav: 7
7. Applikationen kan visa en total körsträcka för ett valt projekt.
 
|Id  |Namn              |Typ		 |Ref|Status |Beskrivning			         |Beroende|Test|Pri|
|----|------------------|------------|--:|-------|-------------------------------|--------|----|--:|
|7-01|Körsträcka väls   |Funktionellt| AA|	 100%|Projekt väljs i dropdown       |        |7-01|4-1|
|7-02|Körstr visas		|Funktionellt| AA|   100%|Tot. körstr. f. prov. renderas |        |7-02|4-2|

Not:
Inga tester skrivet med bibliotekt phpUnit. Tester har genomförts manuellt.