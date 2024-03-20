# O projektu

## 1. Uvod
### 1.1 Svrha
Dokument je namijenjen Softverskom arhitektu kao uputa modeliranja aplikacije, programeru kao pomoćnu smjernicu za izradu aplikacije te testeru za provjeru je li softversko rješenje pokriva sve zahtjeve.

### 1.2 Opseg 
U domeni javnog sektora, softversko rješenje se uporabljuje kao sistem evidentiranja, praćenje evidencije i općeg pregleda rada centra za recikliranje. Naziv softvera je "EkoInventar". Ovo je potpuno novo rješenje kako do sad ne postoji centraliziran sustav za evidentiranje. Softver će omogućiti jednostavan pristup informacijama  o reciklabilnim materijalima, rezervacijama te statističkim podacima o kupljenim materijalima i stanju skladišta. Unos/izmjenu stanja materijala, autonomni ispis postotka kapaciteta skladišta te notificiranje ako prisegne kritično stanje. Softver neće samostalno izmjenjivati i predviđati stanje skladišta.

### 1.3 Definicije, akronimi i skraćenice 
OS (Operacijski sustav) - Temeljni program koji upravlja računalom i omogućava interakciju korisnika i računala. IPP (Internet Printing Protocol) - Set pravila koji uređaji koriste za međusobno osposobljavanje printanja dokumenata API (Application Programming Interface) - Programsko sučelje za pristpus funkcionalnosti i podatcima softvera ili servisa.

### 1.4 Reference 
Budem dodao sve kroz ostatak dokumenta

### 1.5 Struktura dokumenta 
Ostatak dokumenta opisuje tko, kako, na koji način se koristi aplikacija, njezina ograničenja i sve ostalo.

## 2. Općeniti opis

### 2.1 Perspektiva proizvoda
Softversko rješenje je u kontekstu sustava komunalnog sistema grada Varaždina, pa ovisi o inputima radnika koji održavaju i knjiže stanje. Jednako tako sustav bi sam po sebi bi trebao biti moguće rješenje za bilo koji drugi grad komunalnog sistema Hrvatske, te bi trebao biti generalan. Namijenjen je za Windows OS desktop uređaje kako su oni daleko najkorišteniji u Hrvatskim državnim ustanovama i trebao bi se pokrenuti na računalima niskih specifikacija. Mora imati sposobnom priključka na internet za ažuriranje baze svih računala koji ih koriste i IPP protokol za printerski ispis informacija.

### 2.2 Funkcije proizvoda 
Softver bi trebao prvo imati login stranicu, kako bi se svaki zaposlenik mogao bilježiti vremenski, kad je upalio softver pa kad ga je ugasio. nakon toga treba imati pregled najbitnijih informacija to bi bilo stanje papira, plastike, stakla i metala. Opcije dostupne korisniku bu trebali biti ažuriranje stanja, ispis stanja, printanje stanja i sl.

### 2.3 Karakteristike korisnika 
Tip korisnika koji će koristiti ovaj softver su zaposlenici i administratori. Zaposleni će moći kao do sad navedeno, ispisati naloge, filtrirati, pregledavati, ažurirati i sl. dok će administrator imati dodatnu privilegiju dodavanja, izbacivanja i mijenjanja onoga što pratimo, tipa dodati novi materijali ili maknuti ga, mijenjati postotak kritičnog stanja i ostale manje značajne stvari (uvid u korištenje aplikacije od strane zaposlenika, maknuti račune, dodati ih, ažurirati itd.)
### 2.4 Ograničenja 
Aplikacija nije namijenjena za linux/macOS potporu, jer kako skoro pa nitko u državnom sektoru, pogotovo ne radna računala nemaju te operacijske sustave, bila bi prevelika potrošnja vremena i resursa za izgradnju istog. To onda isto uključuje mobilne aplikacije pa mobiteli i tableti isto nisu uzeti u obzir.

### 2.5 Pretpostavke i ovisnost 
Pretpostavka je da će ovakvo rješenje biti dugoročno korišteno i proširit će se dalje od Varaždina, pa trebat će ugraditi neku vrstu ovisnosti o zajedničkoj bazi podataka preko interneta. Sama jednostavnost aplikacije govori da se neće često ažurirati i neće biti potreba za adaptacijom novih API-a i sl. Pa bi se trebalo naglasiti da je napisano u dosta jednostavnom i poznatom jeziku kako bi kroz dugi niz godina svim inženjerima koji ažuriraju aplikaciju zbog kojekakvog razloga, lako razumiju te ne troši se vrijeme na učenju.
### 2.6 Ostalo 
Softver bi trebao naglasiti sigurnost, možda nije očekivanje da bi itko htio provaliti u EkoInventar ali taj događaj, koliko god malo vjerojatan, može upropastiti reciklažu u području Varaždina i šire.