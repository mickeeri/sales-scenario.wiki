Kontrollera att följande program är installerade:
* [Virtual Box](https://www.virtualbox.org/wiki/Downloads)
* [Vagrant](https://www.vagrantup.com/downloads.html) 
* [Composer](https://getcomposer.org/download/)

1. Om du inte har det sedan tidigare, skapa en ssh-nyckel genom att skriva `ssh-keygen -t rsa -C "din@mailadress.se"` i git bash eller liknande.

2. Klona ner projektets repo. 

3. Öppna kommandotolken (eller motsvarande) och navigera till mappen /sales-scenario där koden ligger. 

4. Kör `composer update`.

5. Skapa en Homestead.yaml-fil:
 
    * PC (OBS i windows måste kommandotolken (cmd) användas. Övriga kommandon körs nog bäst i git bash.)
       * `vendor\bin\homestead make`
    * MAC   
       * `php vendor/bin/homestead make`
       * _Existerar filen redan innan kommandot har problem uppstått. Inträffar detta så börja om och radera filen php vendor/bin/homestead innan `composer update`. https://laracasts.com/discuss/channels/laravel/help-homestead-per-project-basis-not-creating-vagrantfile-and-homesteadyaml_ 

6. Öppna filen "C:\Windows\System32\drivers\etc\hosts" i Windows, "/etc/hosts i mac". Öppna den som admin i notepad eller liknande.

7. Längst ner, lägg till: "192.168.10.10  homestead.app"

8. Gå tillbaka till konsolen och kör kommandot `vagrant up`. 

9. Om allt fungerar som det ska ska det gå att nå startsidan via http://homestead.app eller http://homestead.app:8000.

10. I projektet finns en fil `.env.example`. Kopiera och döp om den till till bara `.env`. 

11. Fältet `DB_HOST` ska vara `homestead.app`. Fälet `APP_KEY` ska också ändras till ett hemligt värde. Fråga någon i gruppen om du behöver `APP_KEY`.

12. Logga in i den virituella maskinen genom att skriva `vagrant shh`.

13. Kör `cd sales-scenario`

14. Kör `php artisan migrate`. Databastabellerna som finns i projektets `migration files` bör skapas. 

15. Kör `php artisan panel:install`. Databastabellerna som finns i adminpanelens migration files bör skapas. 

16. Kör `exit` följt av `Vagrant halt` för att avsluta. 