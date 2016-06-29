## Workflow za pokretanje aplikacije:

1. Klonirati repozitorijum.
2. Otvoriti maven projekat.
3. Pokrenuti MySQL server.
4. Napraviti šemu baze podataka.
5. U konfiguracionom fajlu src/main/resource/config/application-dev.yml podesti url baze podataka i kredencijale
6. Pokrenuti main iz klase src/main/java/com/mycompany/myapp/PinfProApp.java
7. Pokrenuti sledeće sql skripte iz foldera SQLScripts:
   * TimestampNoDefaultResolver.sql
   * procedura.sql