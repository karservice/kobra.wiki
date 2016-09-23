
# Möte STURE/KOBRA

## Deltagare:

* Erik Eklöv (IT Kårservice)
* Marcus Ericsson (LinTek SA)
* Jakob Pogulis (LinTek UA)
* Johan Eckerström (KING KOBRA)

# Anledning till mötet

Det finns mycket information i svarta IT-lådor, många vill använda det men få vet hur man gör. 
Vi vill utveckla STURE och KOBRA så det drivs på ett bättre sätt och är mer tillgängligt.

# STURE

## Vad är STURE?

Ett gäng tabeller, förpopuleras med information från LADOK. Inbetalningar för medlemskap registreras här. Ett antal vyer finns för att avläsa information om studenter; kårmedlemskap, adresser osv.

Ett webbgränssnitt mot dessa vyer, gör att man kan få ekonomisk summering, adressregister och låter administratörer lägga in medlemmar manuellt.
STURE sköter även påminnelsemail när medlemskap går ut.

När medlemskapsinbetalningar inkommer, läggs det in först klockan 03 dagen efter den inkommit.

## Drift av STURE?

STURE drivs av LiU-IT. Kårerna betalar pengar för drift och utveckling. Kårservice ideela förening får bidrag från LiU för att kunna betala detta.
Att driften ligger hos LIU-IT är bra då LADOK information inte "kan" skickas till extern part.

## Vad vill vi att STURE ska göra?

* STURE ska bara hålla data, ha kopplingar mot LADOK och LiU-kortsdatabasen. Driftas av LiU-IT.
* STURE ska registrera medlemskap så fort en betalning inkommit till systemet.
* STURE-API ska exponera ett API där datan som ligger i STURE kan hanteras. Driftas av KS.

Mot STURE-API är det sedan fritt fram att bygga olika tillämpningar, t.ex statistiktjänst, medlemsadministration etc.

## Hur drar vi igång det?

Vi måste ta fram underlag hur detta API ska användas, exempel på tjänster och användare.

# KOBRA

## Vad är KOBRA?

KOBRA har kopplingar till STURE och LiU-kortsdatabasen, KOBRA-klienter är bärbara datorer med mifare-läsare för att jobba mot KOBRA-systemet.

# Exempel

Hur ska STURE/KOBRA användas för att lösa följande situationer?

* Ta emot kontant betalning för kårmedlemskap
* Festeri som säljer kårrabatt (koordinerar försäljning)
* HG/BokAB som kontrollerar kårrabatt
* Hemsida som kontrollerar kår
* Hemsida som slår upp RFID-nummer
* Spara statistik vid insläpp
* Kontrollera biljett vid insläpp
