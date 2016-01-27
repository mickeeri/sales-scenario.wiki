##Funktionella krav

//Andréas har börjat peta med detta :)
Pre och Post tillhör nog usecase-delen....

1. **En ny användare registrerar sig** 
  
  * _Pre:_ 
    * En besökare kommer till webbapplikationen "Sales Scenario"
    * En användare vill bli registrerad i systemt för att få tillgång till dess tjänster

   * **Registrera ny användare**
     * Användarnamn         
     * Epost 
     * Lösenord 
 
  * _Post:_ 
     * Sales Scenario har en ny användare registrerad i systemet

2. **En befintlig användare loggar in**
   * Pre: 
     * Krav 1 
     * Användaren är utloggad
     
   * **Användaren loggar in**    
     * Epost/Användarnamn
     * Lösenord
     * Användare kan återställa lösenord med sitt användarnamn
   
   * Post: Den befintliga användare är inloggad på eget konto

3. **Användare kan välja att logga in med alternativet “Kom ihåg mig”**
   * Pre: 
     * Krav 1,2
    
   * **Användaren markerar checkbox**
     * Användare markera checkbox
 
   * Post: Användaren är fortsatt inloggad efter att webbläsaren startats om
