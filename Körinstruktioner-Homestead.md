1. Installera [Virtual Box](https://www.virtualbox.org/wiki/Downloads)

2. Installera [Vagrant](https://www.vagrantup.com/downloads.html) 

3. Om du inte har det tidigare, skapa en ssh-nyckel genom att skriva `ssh-keygen -t rsa -C "din@mailadress.se"` i git bash eller liknande.

4. Klona ner projektets repo. 

6. Öppna kommandotolken (om du har windows) och navigera till mappen /sales-scenario där koden ligger. 

7. Kör `composer update`. Du behöver ha [Composer](https://getcomposer.org/download/) installerat. 

8. Skapa en Homestead.yaml-fil:
 
    * PC (OBS i windows måste kommandotolken (cmd) användas. Övriga kommandon körs nog bäst i git bash.)
       * `vendor\bin\homestead make`
    * MAC   
       * `php vendor/bin/homestead make`
       * _Existerar filen redan innan kommandot har problem uppstått. Inträffar detta så börja om och radera filen php vendor/bin/homestead innan `composer update`. https://laracasts.com/discuss/channels/laravel/help-homestead-per-project-basis-not-creating-vagrantfile-and-homesteadyaml_ 

9. Öppna filen "C:\Windows\System32\drivers\etc\hosts" i Windows, "/etc/hosts i mac". Öppna den som admin i notepad eller liknande.

10. Längst ner, lägg till: "192.168.10.10  homestead.app"

11. Gå tillbaka till konsolen och kör kommandot `vagrant up`. 

12. Om allt fungerar som det ska ska det gå att nå startsidan via http://homestead.app eller http://homestead.app:8000.

13. I projektet finns en fil `.env.example`. Kopiera och döp om den till till bara `.env`. 

14. Fältet `DB_HOST` ska vara `homestead.app`. Fälet `APP_KEY` ska också ändras till ett hemligt värde som alla i gruppen har gemensamt. 

15. Logga in i den virituella maskinen genom att skriva `vagrant shh`.

16. `cd sales-scenario`

17. Kör `php artisan migrate` och databastabellerna som finns i projektets migration files bör skapas. 

18. Kör `php artisan panel:install` och databastabellerna som finns i adminpanelens migration files bör skapas. 

19. `exit` följt av `Vagrant halt` för att avsluta. 