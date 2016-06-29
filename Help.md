Ukoliko ste nešto sa podacima eksperimentisali i čini vam se da nije više konzistentno stanje uvek možete vratiti na početno stanje pokretanjem sql skripte:
   * SQLScripts/DeleteAllTransactionsData.sql
Ukoliko sa šemom baze nešto ne valja, ne funkcioniše kako treba uvek možete redefinisati šemu sledećim nizom akcija:
   * Dropujte šemu baze
   * Kreirajte šemu baze
   * Pokrenite aplikaciju
   * Pokrenite SQL skriptu (SQLScripts/procedura.sql)
   * Pokrenite SQL skriptu (SQLScripts/TimestampNoDefaultResolver.sql)

**NAPOMENA:** Ne zaboravite setovati vaše kredencijale za bazu unutar "src/main/resource/config/application-dev.yml" konfiguracionog fajla.
**NAPOMENA 2:** Trenutno morate setovati vaše kredencijale i u klasi "scr/main/java/com/mycompany/myapp/web/rest/AnalitikaIzvodaResource.java" na liniji 242
Pogledati trello issue: [LINK](https://trello.com/c/YYrtBxSs/51-softkodirati-kredencijale-baze)