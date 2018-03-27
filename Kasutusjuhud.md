[see on dokument, mida täiendame jooksvalt tekkinud muudatustega - näiteks kui võtame midagi järgmistest iteratsioonidest ette või lisame uusi kasutusjuhte või leiame kohti, mis vajaksid tegelemist/parandamist]
                                                       
                                          1 päev = ~10h

# I iteratsioon
### Aine lisamine:
Õppejõud soovib süsteemi lisada ainet, et tudengid saaksid ennast ainele registreerida ning õppejõud saaks panna neile tähtaegu/koduseid ülesandeid ning hindeid/punkte.

Taskid:
- frontend(aine lisamise vormi loomine) - Kristin 0,3p Tähtaeg: 20.02
- andmebaasi loomine - Andra 0,5p Tähtaeg: 28.02
- klass User, mis sisaldab @Entity annotatsiooni ja sisestada testkasutajad sinna - Andra 0,2p Tähtaeg: 07.03
- aine lisamine andmebaasi ja sidumine õppejõuga - Andra 0,4p Tähtaeg: 07.03
- aine kuvamine kasutaja(õppejõu) ainete nimekirjas - Andra 0,3p Tähtaeg: 07.03
- lisatud aine kuvamine tudengi ainetele registreerimise nimekirjas - Andra 0,3p Tähtaeg: 07.03

### Ainele registreerimine:
Tudeng soovib registreerida ennast ainele, et näha õppejõu poolt temale lisatud tähtaegu/koduseid ülesandeid ning hindeid/punkte.

Taskid:
- frontend(ainele registreerimise vormi loomine) - Kristin - 0,3p Tähtaeg: 20.02
- andmebaasis aine sidumine tudengiga - Kristin 0,4p Tähtaeg: 07.03
- aine kuvamine kasutaja(tudengi) ainete nimekirjas - Kristin 0,3p Tähtaeg: 07.03
- registreerunud tudengi kuvamine selle aine nimekirjas  - Kristin 0,3p Tähtaeg: 07.03

### Tähtaegade/koduste ülesannete lisamine:
Õppejõud soovib süsteemi lisada tähtaegu/koduseid ülesandeid, et tudengid saaksid näha õppejõu poolt lisatud tähtaegu/koduseid ülesandeid.

Taskid:
- frontend(tähtaegade/koduste ülesannete lisamise vormi loomine) - Andra - 0,5p Tähtaeg: 20.02
- tähtaegade/koduste ülesannete lisamine andmebaasi - Andra 0,4p Tähtaeg: 07.03
- tähtaegade/koduste ülesannete kuvamine konkreetse aine tähtaegade/koduste ülesannete nimekirjas - Andra 0,3p Tähtaeg: 7.03
- tähtaegade/koduste ülesannete kuvamine tudengile aine tähtaegade/koduste ülesannete nimekirjas - Andra 0,3p Tähtaeg: 7.03

### Tähtaegade/koduste ülesannete vaatamine:
Tudeng soovib süsteemist vaadata õppejõudude poolt sisestatud tähtaegu/koduseid ülesanded, et saada ülevaade enda kohustustest õppetöös.

Taskid:
- frontend - Elina 0,5p Tähtaeg: 20.02
- Koduste ülesannete/tähtaegade kuvamine andmebaasist - Kristin 0,5p Tähtaeg: 7.03

### Tähtaegade/koduste ülesannete lisamine (tudengil iseendale)
Tudeng soovib lisada iseendale tähtaegu/koduseid ülesandeid, et kõik ülesanded oleksid ühest kohast kättesaadavad ja ei peaks mitmes kohas järge pidama.

Taskid:
- frontend - Elina 0,5p Tähtaeg: 20.02
- Koduste ülesannete/tähtaegade kuvamine andmebaasist - Kristin 0,5p Tähtaeg: 7.03

# II iteratsioon
### Registreerimise kasutusjuhud:
Õppejõud soovib identifitseerida ennast veebilehe kasutajaks, et lisada/muuta tudengitele tähtaegu/koduseid ülesandeid ning hindeid/punkte.
Tudeng soovib identifitseerida ennast veebilehe kasutajaks, et näha õppejõudude poolt lisatud tähtaegu/koduseid ülesandeid ning hindeid/punkte.

Taskid (kes ja kui kaua): 
- frontendi tegemine(registreerimise vormi loomine) - Kristin 0,5p Tähtaeg: 20.02
- backend(kasutaja salvestamine andmebaasi) - Kristin 1p Tähtaeg: 21.03
- kontrollid väljadele - Kristin 0,2p Tähtaeg: 21.03

### Sisselogimise kasutusjuhud:
Kasutajana soovib õppejõud identifitseerida ennast veebilehele, et lisada/muuta tähtaegu/koduseid ülesandeid ning hindeid/punkte.
Kasutajana soovib tudeng identifitseerida ennast veebilehele, et näha õppejõudude poolt lisatud tähtaegu/koduseid ülesandeid ning hindeid/punkte.

Taskid:
- frontend(sisselogimise vormi loomine) - Kristin 0,5p Tähtaeg: 20.02
- backend(kasutaja tuvastamine andmebaasist) - Elina 1p Tähtaeg: 21.03

### Hinnete/punktide lisamine:
Õppejõud soovib süsteemi lisada hindeid/punkte, et tudengid saaksid näha õppejõu poolt lisatud hindeid/punkte oma ainetes.

Taskid:
- frontend(tabeli loomine tudengite nimekirja ja kuupäevadega, hinde/punktide lisamise võimaluse loomine) - Andra 0,5p Tähtaeg: 20.02
- hinde/punkti lisamine andmebaasi - Andra 0.5p Tähtaeg: 28.03
- hinnete/punktide kuvamine konkreetse aine hinnete/punktide tabelis - Andra 0,5p Tähtaeg: 28.03
- kontrollid väljadele - Andra 0,2p Tähtaeg: 28.03

### Hinnete/punktide vaatamine:
Tudeng soovib süsteemist vaadata õppejõudude poolt sisestatud hindeid/punkte, et saada ülevaadet enda õppetöö seisust ning selle tulemustest.

Taskid:
- frontend - Elina 0,5p Tähtaeg: 20.02
- hinnete kuvamine andmebaasist - Andra 0,2p Tähtaeg: 28.03

### Tähtaegade/koduste ülesannete muutmine/kustutamine:
Õppejõud soovib süsteemi lisatud tähtaegu/koduseid ülesandeid muuta/kustutada, et tudengid saaksid näha õppejõu poolt lisatud õigeid(muutunud) tähtaegu/koduseid ülesandeid või kustutamise korral mitte näha kustutatud tähtaegu/koduseid ülesandeid.

Taskid:
- frontend(tähtaegade/koduste ülesannete listile teha muuda ja kustuta nupud) - Andra 0,2p Tähtaeg: 20.02
- tähtaegade/koduste ülesannete muutmine/kustutamine andmebaasist- Elina 0,4p Tähtaeg: 4.04

### Tähtaegade/koduste ülesannete muutmine/kustutamine (tudeng enda omasid):
Tudeng soovib enda poolt lisatud tähtaegu/koduseid ülesandeid muuta/kustutada, et oleks võimalik uuendada ja parandada infot tähtaegade/kodusete ülesannete kohta.

Taskid:
- frontend(tähtaegade/koduste ülesannete listile teha muuda ja kustuta nupud) - Andra 0,2p Tähtaeg: 20.02
- tähtaegade/koduste ülesannete muutmine/kustutamine andmebaasist- Kristin 0,4p Tähtaeg: 4.04

### Hinnete/punktide muutmine/kustutamine:
Õppejõud soovib süsteemi lisatud hindeid/punkte muuta/kustutada, et tudengid saaksid näha õppejõu poolt lisatud õigeid(muutunud) hindeid/punkte või kustutamise korral mitte näha kustutatud hindeid/punkte.

Taskid:
- frontend(hinde/punktide lisamise juurde kustuta nupu lisamine) - Andra 0.2p Tähtaeg: 20.02
- hinnete/punktide muutmine/kustutamine andmebaasist - Andra 0,4p Tähtaeg: 04.04


# III iteratsioon
### Vead + tähelepanekud: 
- DISAIN!!! 
-- vormid-väljad VALGED, nupud HALLID, footer ja navbar võiks olla ka helehall või valge :)
-- footeri ja scrollimise värk.. -> styles.css all kirjeldatud probleem seoses positionitega jne
-- kui leht on suurem kui meie backgroundi pilt, siis on see valge, seega peaks repeati ikka külge panema..
- popup vaated ei kao ära (nt tähtaegade lisamisega ja navbaril aine lisamisega)
- leht ei refreshi automaatselt (nt kui midagi lisatakse)
- index.html ei toimi nii nagu peab? telefoni vaade puudub ju
- pealehe vormil 'jäta mind meelde' ja 'unustasid parooli?' - neil pole reaalselt funktsionaalsust (nice to have värk)

- TEGEMATA: ainele registreerimine tudengile... 

### Aja järgi sorteerimised (tähtaegadele, hinnetele?):
…

Taskid:
- frontend - ... 0,2p Tähtaeg: ...
- backend - ... 0,2p Tähtaeg: ...

### Kalender tähtaegade lisamisele:
…

Taskid:
- frontend - ... 0,2p Tähtaeg: ...
- backend - ... 0,2p Tähtaeg: ...

### Kodutöö vaatamise vaade (popup):
…

Taskid:
- frontend (teha vaade) - ... 0,3p Tähtaeg: ...
- kontrollid kodutöö ja aine väljadele - ... 0,2p Tähtaeg: ...

### Kontrollid tähtaja ja aine lisamistele (et ei saaks tühjade väljadega teha):
…

Taskid:
- kontrollid tähtaja ja aine lisamisvormi väljadele - ... 0,2p Tähtaeg: ...

### Aine muutmine/kustutamine (õppejõud):
…

Taskid:
- frontend - … 0,3p Tähtaeg: ...
- backend - … 0,4p Tähtaeg: ...

### Isikuandmete nägemise/muutmise kasutusjuhud (tudengile ja õppejõule):
…
...

Taskid:
- frontend - ... 0,5p Tähtaeg: ...
- backend - ... 1p Tähtaeg: ...

Vigade parandus ja lõplik testimine
