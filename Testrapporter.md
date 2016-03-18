***

* [Iteration 2](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-2)
* [Iteration 3](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-3)
* [Iteration 4](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-4)
* [Iteration 5](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-5)
* [Iteration 6](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-6)
* [Iteration 7](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-7)
* [Iteration 8](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-8)

***

## Iteration 8

**Datum:** 2016-03-17

**Version:** [v.08](https://github.com/rn222cx/1DV411_Grupp3/releases/tag/v0.8)

##### Testmiljö
* Windows 10, Chrome ver.49.0
* Windows 10, Firefox ver.44.0.2
* [Slutlevererad version av applikationen publicerad på kundens webbhotell](http://blogradio.salesscenario.com/login)

#### Användare
![Iteration 5 Användare testrapport](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration8_user_testrapport.PNG)

#### Administratör
![Testrapport admin](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration8_admin_testrapport.PNG)

#### Säljexpert
![Testrapport iteration 5 expert](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration8_expert_testrapport.PNG)

#### Podcast
![Podcast testrapport iteration 5](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration8_podcast_testrapport.PNG)

#### Ljuduppspelning
Testas i flera enheter och webbläsare. Krav som testas är 2.01 - 2.05. För mer detaljer se [dokument](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=903271585).

![Testrapport ljuduppspelning](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration8_audioplayer_testrapport.PNG)

#### Tester av icke funktionella krav
Genomgång av alla vyer i flera olika enheter och webbläsare. Krav som testas är främst de [icke funktionella kraven](https://github.com/rn222cx/1DV411_Grupp3/wiki/Kravspecifikation#icke-funktionella-krav) i kravspecifikationen. För detaljer se [dokument](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=903271585). Testningen har resulterat i följande issues.
* [Expert-info popup väldigt smal i desktop](https://github.com/rn222cx/1DV411_Grupp3/issues/197)

#### Användartester
Under denna iteration har det även utförts tester med slutanvändare. Rapport från detta finns i externt [pdf-dokument](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/Anv%C3%A4ndartest.pdf).

### Automatiska tester
<pre>
PHPUnit 4.8.22 by Sebastian Bergmann and contributors.

Time: 33.36 seconds, Memory: 34.00Mb

OK (51 tests, 765 assertions)
</pre>

### Analys 

#### Auth
:white_check_mark: test if new user can register

:white_check_mark: test if new user can register without name

:white_check_mark: test if new user can register without email

:white_check_mark: test if new user can register without password

:white_check_mark: test if new user can register without password confirmation

:white_check_mark: can user login

:white_check_mark: invalid user can not login

:white_check_mark: user can not login without password

:white_check_mark: user can not login without username

:white_check_mark: test if user can register with existing email

:white_check_mark: test if user can register with existing username

:white_check_mark: test if user can register with special character in password

:white_check_mark: email is sent when forgot password

#### ExpertPic
:white_check_mark: test expert img is showing

:white_check_mark: test expert img is dummy

#### Explore
:white_check_mark: test explore returns correct url

:white_check_mark: test explore returns 200

:white_check_mark: test expert without podcast does not list

:white_check_mark: test expert with podcast does list

:white_check_mark: test expert view displays expert info and podcast

:white_check_mark: test if valid expert slug dont redirect

:white_check_mark: test if invalid expert slug redirects to explore view

#### ExploreTopics
:white_check_mark: test 5 tags always show

#### MostContributing
:white_check_mark: test expert with most podcasts show

:white_check_mark: test expert not most contributing not show

:white_check_mark: test expert without podcast not show

#### Slug
:white_check_mark: test expert slugs iterates

:white_check_mark: test model with soft delete does not break constraint

:white_check_mark: test tag slugs iterates

:white_check_mark: test podcast slugs iterates

#### SoftDelete
:white_check_mark: test user exists in database after delete

:white_check_mark: test expert exists in database after delete

#### UserProfile
:white_check_mark: test if user can update email

:white_check_mark: try to update user without entering current password

:white_check_mark: try to update user with wrong current password

:white_check_mark: test if user can change password

:white_check_mark: test if user can change to existing email

#### Dashboard
:white_check_mark: test headings and links in dashboard view

#### History
:white_check_mark: test a visit to player adds history

:white_check_mark: test latest history is shown

:white_check_mark: test invalid arguments

:white_check_mark: test history limit

:white_check_mark: test history days

#### Route
:white_check_mark: test get dashboard return 200

:white_check_mark: test get explore return 200

:white_check_mark: test get explore with tag return 200

:white_check_mark: test get expert return 200

:white_check_mark: test get player return 200

:white_check_mark: test get history return 200

:white_check_mark: test get history with parameters return 200

:white_check_mark: test get profile return 200

### Analys 
Efter förra iterationens testning hade vi ganska många problem med css:en men de har vi vid det här laget tagit hand om. Under veckan har vi testat väldigt mycket redan från början. Vi hittade en ganska allvarlig bugg som inte kommit med i tidigare testning, men vi lyckades lösa det problemet. Efter ännu mera testning känns systemet stabilt och redo för slutleverans. 


***

## Iteration 7

**Datum:** 2016-03-11

**Version:** [v.07](https://github.com/rn222cx/1DV411_Grupp3/releases/tag/v0.7)

##### Testmiljö
* Windows 10, Chrome ver.49.0
* Windows 10, Microsoft Edge 20.1
* [Publik version av applikationen](http://utbildning.fridaholmstrom.se/login)

#### Användare
![Iteration 5 Användare testrapport](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration7_user_testrapport.PNG)

#### Administratör
![Testrapport admin](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration7_admin_testrapport.PNG)

#### Säljexpert
![Testrapport iteration 5 expert](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration7_expert_testrapport.PNG)

#### Podcast
![Podcast testrapport iteration 5](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration7_podcast_testrapport.PNG)

#### Ljuduppspelning
Testas i flera enheter och webbläsare. För mer detaljer se [dokument](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=903271585).

![Testrapport ljuduppspelning](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration7_audioplayer_testrapport.PNG)

#### Tester av icke funktionella krav
Genomgång av alla vyer i flera olika enheter och webbläsare. Krav som testas är främst de [icke funktionella kraven](https://github.com/rn222cx/1DV411_Grupp3/wiki/Kravspecifikation#icke-funktionella-krav) i kravspecifikationen. För detaljer se [dokument](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=903271585). Testningen har resulterat i följande issues:

* [Kommer inte åt logout i menyn på mobila enhter.](https://github.com/rn222cx/1DV411_Grupp3/issues/167)
* [Expert-info hamnar fel om för mycket text. ](https://github.com/rn222cx/1DV411_Grupp3/issues/164)
* [Mellanrum mellan innehållet och menylisten i iPad](https://github.com/rn222cx/1DV411_Grupp3/issues/163)
* [Högermarginalen stämmer inte i mobila enheter. ](https://github.com/rn222cx/1DV411_Grupp3/issues/147)
* [För lite utrymme för att stänga popup-ruta](https://github.com/rn222cx/1DV411_Grupp3/issues/168)
* [Svart bakgrund går inte hela vägen ut i player-vyn. ](https://github.com/rn222cx/1DV411_Grupp3/issues/148)


### Automatiska tester
<pre>
PHPUnit 4.8.22 by Sebastian Bergmann and contributors.

Time: 33.5 seconds, Memory: 36.00Mb

OK (54 tests, 763 assertions)
</pre>

#### Auth
:white_check_mark: test if new user can register

:white_check_mark: test if new user can register without name

:white_check_mark: test if new user can register without email

:white_check_mark: test if new user can register without password

:white_check_mark: test if new user can register without password confirmation

:white_check_mark: can user login

:white_check_mark: invalid user can not login

:white_check_mark: user can not login without password

:white_check_mark: user can not login without username

:white_check_mark: test if user can register with existing email

:white_check_mark: test if user can register with existing username

:white_check_mark: test if user can register with special character in password

:white_check_mark: email is sent when forgot password

#### DashboardFunc
:white_check_mark: test expert with most podcasts show

:white_check_mark: test expert not most contributing not show

:white_check_mark: test 5 tags always show

:white_check_mark: test expert without podcast not show

#### ExpertPic
:white_check_mark: test expert img is showing

:white_check_mark: test expert img is dummy

#### Explore
:white_check_mark: test explore returns correct url

:white_check_mark: test explore returns 200

:white_check_mark: test expert without podcast does not list

:white_check_mark: test expert with podcast does list

:white_check_mark: test expert view displays expert info and podcast

:white_check_mark:test if valid expert slug dont redirect

:white_check_mark: test if invalid expert slug redirects to explore view

#### PlayerExtraFunctions
:white_check_mark: test expert with most podcasts show

:white_check_mark: test expert not most contributing not show

:white_check_mark: test 5 tags always show

:white_check_mark: test expert without podcast not show

#### Slug
:white_check_mark: test expert slugs iterates

:white_check_mark: test tag slugs iterates

:white_check_mark: test podcast slugs iterates

#### SoftDelete
:white_check_mark: test user exists in database after delete

:white_check_mark: test expert exists in database after delete

#### UserProfile
:white_check_mark: test if user can update email

:white_check_mark: try to update user without entering current password

:white_check_mark: try to update user with wrong current password

:white_check_mark: test if user can change password

:white_check_mark: test if user can change to existing email

#### Dashboard
:white_check_mark: test headings and links in dashboard view

#### History
:white_check_mark: test a visit to player adds history

:white_check_mark: test latest history is shown

:white_check_mark: test invalid arguments

:white_check_mark: test history limit

:white_check_mark: test history days

#### Route
:white_check_mark: test get dashboard return 200

:white_check_mark: test get explore return 200

:white_check_mark: test get explore with tag return 200

:white_check_mark: test get expert return 200

:white_check_mark:test get player return 200

:white_check_mark:test get history return 200

:white_check_mark: test get history with parameters return 200

:white_check_mark: test get profile return 200

### Analys 
Efter noggrann testning uppfyller applikationen alla funktionella krav. Ljudspelaren fungerar också i alla enheter. Överlag känns systemet stabilt när det gäller det funktionella. Men det som har framkommit i testerna av layout är att det finns problem med vissa vyer i mindre skärmstorlekar. Därför har vi planerat att lägga 20 timmar på att ordna detta nästa iteration. Vi kommer även att publicera och testa kontinuerligt. Dessa åtgärder gör att vi med största sannolikhet kommer att leverera en applikation som fungerar bra och ser bra ut till det slutliga acceptanstestet. 

***
## Iteration 6
**Datum:** 2016-03-06

**Version:** [v.06](https://github.com/rn222cx/1DV411_Grupp3/releases/tag/v0.6)

### Manuella tester

##### Testmiljö
* Windows 10, Chrome ver.48.0
* Windows 10, Firefox ver.44.0
* [Publik version av applikationen](http://utbildning.fridaholmstrom.se/login)

#### Användare
![Iteration 5 Användare testrapport](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration6_user_testrapport.PNG)

#### Administratör
![Testrapport admin](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration6_admin_testrapport.PNG)

#### Säljexpert
![Testrapport iteration 5 expert](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration6_expert_testrapport.PNG)

#### Podcast
![Podcast testrapport iteration 5](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration6_podcast_testrapport.PNG)

#### Ljuduppspelning
Testas i flera enheter och webbläsare. För mer detaljer se [dokument](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=903271585).

![Testrapport ljuduppspelning](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration6_audioplayer_testrapport.PNG)

#### Test av layout
Genomgång av alla vyer i flera olika enheter och webbläsare. För detaljer se [dokument](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=903271585).

![Testrapport layout](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration6_layout_testrapport.PNG)

### Automatiska tester
<pre>
PHPUnit 4.8.22 by Sebastian Bergmann and contributors.

Time: 8.03 seconds, Memory: 30.00Mb

OK (27 tests, 120 assertions)

</pre>
#### Auth
 :white_check_mark: test if new user can register

 :white_check_mark: test if new user can register without name

 :white_check_mark: test if new user can register without email

 :white_check_mark: test if new user can register without password

 :white_check_mark: test if new user can register without password confirmation

 :white_check_mark: can user login

 :white_check_mark: user can not login without password

 :white_check_mark: user can not login without email

 :white_check_mark: email is sent when forgot password

#### DashboardFunc
 :white_check_mark: test expert with most podcasts show

 :white_check_mark: test expert not most contributing not show

 :white_check_mark: test expert without podcast not show

#### ExpertPic
 :white_check_mark: test expert img is showing

 :white_check_mark: test expert img is dummy

#### Explore
 :white_check_mark: test explore returns correrct url

 :white_check_mark: test explore returns 200

 :white_check_mark: test expert without podcast does not list

 :white_check_mark: test expert with podcast does list

 :white_check_mark: test expert view displays expert info and podcast

#### SoftDelete
 :white_check_mark: test user exists in database after delete

 :white_check_mark: test expert exists in database after delete

#### UserProfile
 :white_check_mark: test if user can update email

 :white_check_mark: try to update user without entering current password

 :white_check_mark: try to update user with wrong current password

 :white_check_mark: test if user can change password

 :white_check_mark: test if user can change to existing email

#### Dashboard
 :white_check_mark: test headings and links in dashboard view

### Analys
Vi har skapat fler automatiska och manuella tester. Framför allt har vi arbetat på att rätta till sådant som misslyckades i förra iterationens tester. Bland annat har vi implementerat en ny ljudspelare som enligt vår testning fungerar bra i samtliga enheter. Nytt för den här iterationen är även att vi har arbetat med att gå igenom vyerna i flera olika enheter, detta för att hitta små och stora saker som behöver rättas till. För att testerna ska följas upp bättre lägger vi till fel och anmärkningar som Github Issues. 

***

## Iteration 5
**Datum:** 2016-02-28

**Version:** [v0.5](https://github.com/rn222cx/1DV411_Grupp3/releases/tag/v0.5)

### Manuella tester
##### Testmiljö
* Windows 10, Chrome ver.48.0
* Windows 10, Firefox ver.44.0
* [Publik version av applikationen](http://utbildning.fridaholmstrom.se/login)

#### Användare
![Iteration 5 Användare testrapport](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration5_user_testrapport.PNG)

#### Administratör
![Testrapport admin](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration5_admin_testrapport.PNG)

#### Säljexpert
![Testrapport iteration 5 expert](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration5_expert_testrapport.PNG)

#### Podcast
![Podcast testrapport iteration 5](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration5_podcast_testrapport.PNG)

#### Ljuduppspelning
Testas i flera enheter och webbläsare. För mer detaljer se [dokument](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=903271585).

![Testrapport ljuduppspelning](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/test_reports/iteration5_audioplayer_testrapport.PNG)

### Automatiska tester
<pre>
PHPUnit 4.8.22 by Sebastian Bergmann and contributors.

Time: 6.69 seconds, Memory: 26.00Mb

OK (20 tests, 101 assertions)
</pre>
#### Auth
:white_check_mark:  test if new user can register
 
:white_check_mark: test if new user can register without name
 
:white_check_mark: test if new user can register without email
 
:white_check_mark: test if new user can register without password
 
:white_check_mark: test if new user can register without password confirmation
 
:white_check_mark: can user login
 
:white_check_mark: user can not login without password
 
:white_check_mark: user can not login without email
 
:white_check_mark: email is sent when forgot password

#### Explore 
:white_check_mark: test explore returns correrct url
 
:white_check_mark: test explore returns 200
 
:white_check_mark: test expert without podcast does not list

:white_check_mark:test expert with podcast does list

#### SoftDelete
:white_check_mark: test user exists in database after delete
 
:white_check_mark: test expert exists in database after delete

#### UserProfile
 
:white_check_mark: test if user can update email
 
:white_check_mark: try to update user without entering current password
 
:white_check_mark: try to update user with wrong current password
 
:white_check_mark: test if user can change password
 
:white_check_mark: test if user can change to existing email

### Analys
Den största delen av funktionaliteten finns på plats, men som testerna visar finns det förbättringar som behövs göras. Exempelvis fungerar ljuduppspelning fortfarande dåligt i Android-enheter. En åtgärd kan vara att tillåta fler ljudfilsformat. Gällande de manuella testerna har vi några som inte går igenom, medan vi har sett till att alla automatiska tester får godkänt. 

## Iteration 4
**Datum:** 2016-02-19

**Version:** [v0.4](https://github.com/rn222cx/1DV411_Grupp3/releases/tag/v0.4)

### Systemtest

[![testfall][3]][3]
  [3]: ./testrapport_iteration_4.png (testfall)


#### Testmiljö
Mac
* Chrome ver.48.0

PC
* Chrome ver.48.0
* Firefox

Android Nexus 6.0
* Chrome ver.48.0

### Utökad testmiljö
_Viktiga delar testas i den utökade testmiljön, bestående av gruppmedlemmarnas samtliga enheter. Denna veckan testades ljudspelare i samtliga enheter_

Mobiltelefoner
* iPhone 4
* iPhone 5
* iPhone 6
* Nexus 5
* Oneplus Two
* Sony Xperia z3
* Sony Xperia
* LG G3
* Samsung Galaxy s4 mini
* Samsung Galaxy s6

Tablets
* Xperia z2 tablet
* Samsung Galaxy Galaxytab note 4
* Samsung galaxy tab s
* iPad mini
* iPad 3

Webbläsare i dator
* Edge
* Chrome
* Firefox
* Internet Explorer
* Opera
* Safari

#### Analys
Fokus under iterationen var uppladdning av ljudfiler samt att dessa skulle kunna spelas i de flesta enheter och webbläsare. Utfallet av testerna var att m4a fungerade bra i webbläsare på pc och mac, men ganska dåligt på vissa android-enheter. mp3-filerna fungerade inte i någon enhet. Detta ska felsökas och testas nästa iteration. 

## Iteration 3
**Datum:** 2016-02-12


**Version:** [v0.3](https://github.com/rn222cx/1DV411_Grupp3/releases/tag/v0.3)

#### Systemtest

[![testfall][2]][2]
  [2]: ./testrapport_iteration_3.png (testfall)


#### Testmiljö

#### Testmiljö

Mac
* Chrome ver.48.0

Android Nexus 6.0
* Chrome ver.48.0


#### Analys
Inga automatiska tester är skapade för denna iteration.


## Iteration 2
**Datum:** 2016-02-05

### Systemtest

[![testfall][1]][1]
  [1]: ./testrapport_iteration_2.png (testfall)


#### Testmiljö
Mac
* Chrome ver.48.0

PC
* Chrome ver.48.0
* Firefox

Android Nexus 6.0
* Chrome ver.48.0

#### Analys
Samtliga tester fungerar som planerat.