***

* [Iteration 2](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-2)
* [Iteration 3](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-3)
* [Iteration 4](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-4)
* [Iteration 5](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testrapporter#iteration-5)

***

## Iteration 6
**Datum:** 2016-03-04
**Version:** 

### Manuella tester

### Automatiska tester
<pre>
PHPUnit 4.8.22 by Sebastian Bergmann and contributors.

Time: 7.88 seconds, Memory: 28.00Mb

OK (22 tests, 108 assertions)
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

***

## Iteration 5
**Datum:** 2016-02-28

**Version:** v0.5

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

**Version:** v0.1

### Systemtest

[![testfall][3]][3]
  [3]: ./testrapport_iteration_4.png (testfall)


#### Testmiljö
Mac
* Chrome ver.48.0

PC
* Chrome ver.48.0
* Firefox ver.?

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


**Version:** 0.1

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


**Version:** 0.1

### Systemtest

[![testfall][1]][1]
  [1]: ./testrapport_iteration_2.png (testfall)


#### Testmiljö
Mac
* Chrome ver.48.0

PC
* Chrome ver.48.0
* Firefox ver.?

Android Nexus 6.0
* Chrome ver.48.0

Listade tester fungerar som planerat

#### Analys
Samtliga tester fungerar som planerat.
