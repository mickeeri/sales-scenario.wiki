Kontrollera att följande program är installerade:
* [Virtual Box](https://www.virtualbox.org/wiki/Downloads)
* [Vagrant](https://www.vagrantup.com/downloads.html)
* [Composer](https://getcomposer.org/download/)

1. Om du inte har det sedan tidigare, skapa en ssh-nyckel genom att skriva `ssh-keygen -t rsa -C "din@mailadress.se"` i git bash eller liknande.

2. Klona ner projektets repo. 

3. Öppna en kommandotolk och navigera till mappen /sales-scenario där koden ligger.  

4. Kör `composer update`.

5. Skapa en Homestead.yaml-fil:
 
    * PC (OBS i windows måste kommandotolken (cmd) användas. Övriga kommandon körs nog bäst i git bash.)
       * `vendor\bin\homestead make`
    * MAC   
       * `php vendor/bin/homestead make`
    * _Existerar filen redan innan kommandot har problem uppstått. Inträffar detta så börja om och radera filen php vendor/bin/homestead innan `composer update`. Se [här](https://laracasts.com/discuss/channels/laravel/help-homestead-per-project-basis-not-creating-vagrantfile-and-homesteadyaml) för mer info._ 

6. Öppna filen "C:\Windows\System32\drivers\etc\hosts" i Windows, "/etc/hosts i mac". Öppna den som admin i notepad eller liknande.

7. Längst ner i filen, lägg till: "192.168.10.10  homestead.app"

8. I konsolen, kör kommandot `vagrant up`. 

9. Kontroller att startsidan nu går att nå via http://homestead.app eller http://homestead.app:8000.

10. I projektet finns en fil `.env.example`. Kopiera och döp om den till till bara `.env`. 

11. I filen `.env` skall fältet`DB_HOST` vara `homestead.app`. Fälet `APP_KEY` ska ändras till ett hemligt värde. Fråga någon i gruppen om värdet.

12. I konsolen, kör kommandot `vagrant shh` för att logga in i den virituella maskinen.

13.  I konsolen, kör kommandot `cd sales-scenario` för att navigera till rätt mapp.

14.  I konsolen, kör kommandot `php artisan migrate` för att skapa databastabellerna i projektets `migration files`. 

15.  I konsolen, kör kommandot `php artisan panel:install` för att skapa databastabellerna i adminpanelens `migration files`.

_Nu är allt klart och du är redo att köra igång_
###För att avsluta
* Kör `exit` följt av `Vagrant halt` för att avsluta.   
  

##Publik delning av utvecklingsmljö på MAC
För att underlätta testning av olika enheter i en lokal utvecklings är ett väldigt kraftfullt verktyg att publikt dela ut sin lokala vagrant homestead. Genom att skaffa ett användarkonto hos Hashicorp ges möjligheten, att genom en automatgenererad url, att ansluta till datorer utanför lokalt nätverk.

1. Skapa [konto](https://atlas.hashicorp.com/account/new), hos hashicorp
2. Öppna ett nytt i Terminalen, kör kommandot vagrant shh för att logga in i den virituella maskinen.
3. Terminalen, kör kommandot cd sales-scenario för att navigera till rätt mapp.
4. Kör kommandot <code>vagrant login</code>.
5. Kör kommandot <code>vagrant share</code>.
6. En åtta timmars giltig url, med http, är nu publikt åtkomlig.
