# O projektu

## 1. Uvod
### 1.1 Svrha
Dokument je namijenjen Softverskom arhitektu kao uputa modeliranja aplikacije, programeru kao pomoćnu smjernicu za izradu aplikacije te testeru za provjeru je li softversko rješenje pokriva sve zahtjeve uzet je u obzir IEEE 830-1998 preporuka kao smjernica u pisanju nekih dijelova SRS-a.

### 1.2 Opseg 
U domeni javnog sektora, softversko rješenje se koristi kao sistem za evidentiranje, praćenje evidencije i općeniti pregled rada centra za recikliranje. Naziv softvera je "EkoInventar". Ovo je potpuno novo rješenje budući da do sada ne postoji centraliziran sustav za evidentiranje. Softver će omogućiti jednostavan pristup informacijama o reciklirajućim materijalima, rezervacijama te statističkim podacima o kupljenim materijalima i stanju skladišta. Unos i izmjenu stanja materijala, autonomni ispis postotka kapaciteta skladišta te obavještavanje ako dostigne kritično stanje su moguće funkcionalnosti. Softver neće samostalno mijenjati i predviđati stanje skladišta. Materijali koji će se pratiti na softveru su: papir, plastika, staklo i metal. Od toga treba pisati cijena po kilogramu u eurima zasebno u jednoj tablici. Kapacitet skladišta za svaki materijal i kritično stanje na skladištu u drugoj tablici.

### 1.3 Definicije, akronimi i skraćenice 
**OS (Operacijski sustav)** - Temeljni program koji upravlja računalom i omogućava interakciju korisnika i računala.

**IPP (Internet Printing Protocol)** - Set pravila koji uređaji koriste za međusobno osposobljavanje printanja dokumenata.

**API (Programsko sučelje aplikacije)** - Programsko sučelje za pristpus funkcionalnosti i podatcima softvera ili servisa. 

**Centra za recikliranje** - objekt ili lokacija namijenjena primanju, sortiranju i obradi reciklabilnog otpada radi ponovne uporabe ili prerade u nove proizvode.

**Komunalni sistem** - obuhvaća infrastrukturu, usluge i procese koji se koriste za upravljanje otpadom, vodom, energijom i drugim javnim resursima u urbanim područjima. Ovo uključuje prikupljanje i obradu otpada, pročišćavanje vode, upravljanje energijom i održavanje javnih površina.

**Zaposlenik** - radnik u centru za recikliranje

**Kritično stanje na skladištu** - postotak kapaciteta po materijalu koji se smatra kritičnim stanjem zalihe ako količina toga materijala se spusti ispod navedenog postotka.

**Administrator** - Ovlaštena pozicija zaposlenika koji su odgovorni za sve administrative poslove organizacije. U kontekstu aplikacije ovlast administratora može imati više pozicija, primjerice voditelj, direktor i sl. oviseći o strukturi zaposlenih.
### 1.4 Reference 
[IEEE 830-1998](https://standards.ieee.org/ieee/830/1222/)

[Reciklarno dvorište Varaždin](https://www.cistoca-vz.hr/RD_Varazdin.html)

[Dokument opisa problemske domene](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Korisni%C4%8Dki%20zahtjevi%20-%20Softver%20za%20upravljanje%20recikliranjem%20i%20kapacitetima%20u%20gradu.pdf)


### 1.5 Struktura dokumenta 
Ostatak dokumenta opisuje tko, kako, na koji način se koristi aplikacija, njezina ograničenja i sve ostalo.

## 2. Općeniti opis

### 2.1 Perspektiva proizvoda

Softversko rješenje u kontekstu sustava komunalnog sistema grada Varaždina ovisi o podacima koje unose radnici koji održavaju i bilježe stanje. Jednako tako, sustav bi sam po sebi trebao biti primjenjiv za bilo koji drugi grad unutar komunalnog sustava Hrvatske te bi trebao biti općenit. Namijenjen je za Windows operativni sustav na stolnim računalima s obzirom da su oni daleko najkorišteniji u Hrvatskim državnim ustanovama, te bi trebao funkcionirati na računalima niskih specifikacija. Mora imati mogućnost priključka na internet radi ažuriranja baze podataka svih računala koja ga koriste, kao i podršku za IPP protokol za ispisivanje informacija.

### 2.2 Funkcije proizvoda 
Softver bi trebao sadržavati prvo stranicu za prijavu, kako bi svaki zaposlenik mogao bilježiti vrijeme kada je pokrenuo i zatvorio softver. Nakon toga, trebao bi pružiti pregled najvažnijih informacija, kao što su:
* Stanje papira, plastike, stakla i metala
* Opcije dostupne korisniku trebale bi uključivati ažuriranje stanja
* Printanje stanja
* Generiranje izvještaja po vrsti reciklabilnih materijala
* Sortiranje po svim potrebnim informacijama (cijena, količina, stanje i sl), ažuriranje tj. evidentiranje bi trebalo se pohranjivati kako bi korisnik aplikacije imao uvid kad sve je stanje mijenjano
* Uvid na stanje skladišta tadašnje evidencije.


### 2.3 Karakteristike korisnika 
Tip korisnika koji će koristiti ovaj softver su zaposlenici i administratori. Zaposleni će imati pristup funkcijama koje su već navedene, kao što su ispisivanje naloga, filtriranje, pregledavanje i ažuriranje. Administratori će imati dodatne privilegije, kao što su dodavanje, uklanjanje i mijenjanje praćenih materijala, kao i postavljanje postotka kritičnog stanja. Također će imati pristup funkcijama kao što su upravljanje korisničkim računima, uvid u korištenje aplikacije od strane zaposlenika te dodavanje, uklanjanje i ažuriranje korisničkih računa.

### 2.4 Ograničenja 
Aplikacija nije namijenjena podršci za druge operacijske sustave osim Windows OS-a jer se rijetko koriste u državnom sektoru, posebno na radnim računalima. Izrada podrške za te operativne sustave bi bila prevelik utrošak vremena i resursa. Isti slučaj vrijedi i za mobilne aplikacije, pa stoga mobiteli i tableti nisu uzeti u obzir. Administratori bi trebali biti jedini koji imaju mogućnost izrade i modifikacije korisničkih računa da se spriječi korištenje aplikacije od strane ljudi van komunalnog sistema, međutim, mora se naglasiti da naručitelj nije specificirao ovakve zahtjeve ali bez njih aplikacija bi bila ugrožena.

### 2.5 Pretpostavke i ovisnost 
Predviđa se da će ovo rješenje imati dugoročnu upotrebu i bit će prošireno izvan Varaždina, stoga će biti potrebno ugraditi neku vrstu povezanosti s zajedničkom bazom podataka putem interneta. Budući da će aplikacija ostati jednostavna i rijetko će se ažurirati, te neće zahtijevati prilagodbu novim API-ima i slično, ističe se da je napisana na jednostavnom i poznatom jeziku. To će olakšati razumijevanje svim inženjerima koji je budu ažurirali tijekom dugog vremenskog razdoblja, čime se štedi vrijeme koje bi inače bilo potrošeno na učenje novih tehnologija.

### 2.6 Ostalo 
Elaboracija ostalis aspekata aplikacije nije potrebna.

## 3. Specifični funkcionalni zahtjevi

