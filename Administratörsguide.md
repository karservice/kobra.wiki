Adminverktyget finns på https://kobra.karservice.se/admin/.

# Huvudkoncept
## Föreningskonton
Varje förening som vill använda Kobra behöver ha ett motsvarande föreningskonto, i adminverktyget kallat *organization*. Varje föreningskonto har ett namn och en uppsättning *föreningsadministratörer*, som får använda Kobra å föreningens vägnar. Detta innebär att de får söka upp studenter, registrera rabatter, se sammanställningar och *lägga till eller ta bort föreningsadministratörer*. Detta innebär att de flesta föreningar kan sköta tillgången till systemet helt själva.

Det finns inget krav på att ett föreningskonto motsvarar exakt en juridisk förening, men det är antagligen bäst att försöka sträva efter detta i största möjliga mån.

## Användarkonton
Alla vanliga studenter kan logga in på Kobra med sitt eget LiU-id. För att kunna lägga in en person som föreningsadministratör måste hen först ha loggat in en gång just med sitt LiU-id. Därefter kan en annan person som är föreningsadministratör lägga in den nya sådana via https://kobra.karservice.se/manage/organizations-events/. Alternativt kan till exempel kårexpeditionen göra det via föreningens sida i adminverktyget (https://kobra.karservice.se/admin/kobra/organization/).

Förslagsvis uppmanas föreningarna att själva sköta delegeringen av konton.

## Evenemang och biljettyper
*Observera att detta inte behövs för att kontrollera kårmedlemskap. Då behövs bara ett föreningskonto och att personen är inlagd som föreningsadministratör för detta.*

Med ett *evenemang* (*event*) menas vanligtvis *ett biljettsläpp*. Biljettyper (*ticket types*) avser å andra sidan de faktiska tillfällena som ger kårrabatt. En festhelg som har både kravall och eftersläpp olika dagar motsvaras alltså av ett evenemang (till exempel "Draget 2017") med två biljettyper ("Fredag" respektive "Lördag"). Evenemang som bara har ett tillfälle som ger kårrabatt behöver ha en biljettyp definierad.

Det är bara systemadministratörer (dvs. till exempel kårexpeditionen) som kan lägga upp evenemang och biljettyper.

# Udda användningsfall
## Skapa API-användare
Olika föreningar kan tänkas vilja ha tillgång till Kobras API (Application Programming Interface) för att till exempel integrera med egna tjänster. Detta kräver en API-nyckel, vilken kan skapas på följande sätt:
1. Börja på https://kobra.karservice.se/admin/.
2. Klicka på *Add* rakt till höger om *Users*.
3. Ange föreningens eller kontaktpersonens namn och e-postadress.
4. Klicka på *SAVE*.
5. Under rubriken *API tokens*, klicka på *Add another API token*.
6. Klicka på *Save and continue editing*.
7. Under rubriken *API tokens* finns nu en lång, slumpmässig sträng av tecken. Kopiera den och var noga med att få med exakt alla tecken. Den kan till exempel klistras in i ett svarsmail.
8. Återgå till startsidan för adminverktyget genom att klicka på *Home* i övre vänstra hörnet.
9. Gå till (eller skapa) tillämpligt föreningskonto (under *Organizations*) och lägg till det användarkonto du skapade i de tidigare stegen som föreningsadministratör.
10. Klicka på *SAVE*.
11. Skicka API-nyckeln till kontaktpersonen och hänvisa samtidigt till https://github.com/karservice/kobra/blob/master/kobra/api/v1/README.md för information om hur API:et används.