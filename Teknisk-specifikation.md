##Server
Kunden har idag en befintlig hemsida på Binero, som är skapad i Umbraco - ett CMS som bygger på ASP.NET. Kunden har inget krav på vilken teknik som skall användas, så vi valde att byta kodspråk och ramverk.

Projektet bygger på en serverapplikation som skrivs i PHP (version 7.*) och utgår ifrån ramverket [Laravel](https://laravel.com/) som följer en MVC-struktur. Därför begränsas applikationen helt och hållet till hur ramverket är uppbyggt. En gratis tutorial för att komma igång med Laravel finns [här](https://laracasts.com/skills/laravel).

Applikationen använder sig av en MySQL-databas för att hantera persistent lagring av data. Se databasmodell [här](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/models/DatabaseModel.png).

Applikationen hostas publikt på Bineros webbhotell.

##Klient
Serverapplikationen svarar med HTML-sidor som kan presenteras i webbläsare hos användarna. För detta används HTML5- och CSS3-standarder.

För att förbättra användarupplevelsen används JavaScript för att modifiera innehåll på sidan tillsammans med biblioteket jQuery(verion 2.1.4).

För viss funktionalitet används externa bibliotek, såsom [Slick](http://kenwheeler.github.io/slick/) för bildspel och [Sound Manager 2](http://www.schillmania.com/projects/soundmanager2/) för ljuduppspelning.

##Utvecklingsmiljö
Som utvecklingsmiljö har vi valt att använda oss utav Homestead, som är en Vagrantmaskin. Detta ger en likadan utvecklingsmiljö för alla i projektet, oavsett om utvecklarna använder Mac/Windows/Linux. För dokumentation om hur man kommer igång med homestead med applikationen, [se detta dokument](https://github.com/rn222cx/1DV411_Grupp3/wiki/K%C3%B6rinstruktioner-Homestead)

####Publik delning av utvecklingsmljö för testning
För att underlätta testning av olika enheter i en lokal utvecklings är ett väldigt kraftfullt verktyg att publikt dela ut sin lokala vagrant homestead. Genom att skaffa ett användarkonto hos Hashicorp ges möjligheten, att genom en automatgenererad url, att ansluta till datorer utanför lokalt nätverk.

1. Öppna ett nytt fönster för konsolen/gitbash(PC) eller Terminalen(mac), kör kommandot vagrant shh för att logga in i den virituella maskinen.
2. konsolen/gitbash alt. terminalen, kör kommandot cd sales-scenario för att navigera till rätt mapp.
3. Skapa [konto](https://atlas.hashicorp.com/account/new), hos hashicorp
4. <code>vagrant login</code>
5. <code>vagrant share</code>
6. En åtta timmars giltig url, med http, går nu att nå publikt åtkomlig

##Testning
Automatiska tester skrivs i Laravels miljö Integrated som bygger på PHPUnit. För mer information om tester, se [testspecifikationen](https://github.com/rn222cx/1DV411_Grupp3/wiki/Testspecifikation). Dessa tester finns i [denna katalog](https://github.com/rn222cx/1DV411_Grupp3/tree/master/sales-scenario/tests) i projektet

##Versionshantering
All kod samt de flesta dokument och filer versionshanteras på Github, se [detta dokument](https://github.com/rn222cx/1DV411_Grupp3/wiki/Git-Workflow) för rekommenderat arbetsflöde. För vissa dokument, som mestadels består av tabeller, använder vi Google Sheets. Se dokument som rör risker och planering [här](https://docs.google.com/spreadsheets/d/1-D76faNc3Kuc74oD8OJzH_HKf5gSesR88i4GvBXw2cM/edit#gid=0) och dokument för testning [här](https://docs.google.com/spreadsheets/d/1dDWbZILeAmRntMPzCi-98c64xXvfXwfCxUklWVjcEzI/edit#gid=1422966507) (kräver tillåtelse för att kunna ses).

##Publicering
Efter att varje iteration är avslutad publiceras applikationen publikt, enligt [detta dokument](https://github.com/rn222cx/1DV411_Grupp3/wiki/Publicering-av-applikation), av den tekniskt ansvariga för den veckan. Under utveckling sker publicering på [Binero](http://www.binero.se) på domänen [utbildning.fridaholmstrom.se/](http://utbildning.fridaholmstrom.se/) 

##Modeller
Samtliga modeller finns att tillhandahålla [här](https://github.com/rn222cx/1DV411_Grupp3/tree/master/docs/models)