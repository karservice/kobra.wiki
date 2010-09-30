Lite tankar kring drift av Cobra.

* Cobra måste köras i en egen, skyddad unix-miljö, där root-access finns. VPS eller dedikerad maskin spelar ingen roll, men bör finnas i LiUs nät.
* Domännamn bör ligga under kårservice.se då kårservice kommer förvalta systemet.
* SSL-certifikat för domän måste köpas in, här kan det vara en fördel att lägga det under liu.se ("ca.liu.se":http://ca.liu.se/) men har inte kollat upp saken.
* Driftansvarig måste alltid finnas, någon som kan utveckla koden om förändringar sker i STURE, Oracle eller LiU-kort.
* Mobila klienter bör genomgås varje månad, för säkerhetsuppdateringar samt uppdatering av Cobra-mjukvara.
* Då elektroniska biljetter används, måste databasen replikeras till annan fysisk plats
** Var? Hur?
* Krav på upptid måste definieras