LiU-korten är i skrivande stund av typen Mifare. De identifieras i Kobras fall med hjälp av sina respektive UID:n. Kobras webbgränssnitt är utformat för att fungera bra med tangentbordsemulerande kortläsare, dvs. kortläsare som "låtsas" vara tangentbord som helt sonika skriver kortnumret. I detta fall bör kortläsaren mata ut kortnumret i decimal form, MSB först.

# StrongLink SL040A
En kortläsare som fungerar bra är av modellen SL040A från StrongLink. Se http://www.stronglink-rfid.com/en/rfid-readers/sl040a.html. De säljs bland annat på https://www.soselectronic.com/products/stronglink/sl040a-bk-145153. Dessa läsare behöver konfigureras med ett verktyg (som dessvärre bara fungerar i Windows) enligt följande:
* Read Unique Number: Yes
  * MSB First
  * Decimalist
* Read Data: No