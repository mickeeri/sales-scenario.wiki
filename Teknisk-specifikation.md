#Teknisk specifikation
##Server
Projektet bygger på en serverapplikation som skrivs i PHP (version 7.*) och utgår ifrån ramverket [Laravel](https://laravel.com/) som följer en MVC-struktur. Därför begränsas applikationen helt och hållet till hur ramverket är uppbyggt.

Applikationen använder sig utav en MySQL-databas för att hantera persistent lagring av data. Se databasmodell [här](https://github.com/rn222cx/1DV411_Grupp3/blob/master/docs/database/DatabaseModel.pdf).

Applikationen hostas publikt på Bineros webbhotell.

##Klient
Serverapplikationen svarar med HTML-sidor som kan presenteras i webbläsare hos användarna. För detta används HTML5- och CSS3-standarder.

För att förbättra användarupplevelsen används JavaScript för att modifiera innehåll på sidan tillsammans med ramverket jQuery(verion 2.1.4).