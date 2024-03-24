<h1 align="center">Specifikacija softverskih zahtjeva za EkoInventar </h1>
<h2 align="center"> Softver za upravljanje recikliranjem i kapacitetima u gradu <h2>

## 1. Uvod
### 1.1. Svrha
Dokument je namijenjen Softverskom arhitektu kao uputa modeliranja aplikacije, programeru kao pomoćnu smjernicu za izradu aplikacije i testeru za provjeru je li softversko rješenje pokriva sve zahtjeve uzet je u obzir IEEE 830-1998 preporuka kao smjernica u pisanju nekih dijelova SRS-a.

### 1.2. Opseg 
U domeni javnog sektora, softversko rješenje se koristi kao sistem za evidentiranje, praćenje evidencije i općeniti pregled rada centra za recikliranje. Naziv softvera je "EkoInventar". Ovo je potpuno novo rješenje budući da do sada ne postoji centraliziran sustav za evidentiranje. Softver će omogućiti jednostavan pristup informacijama o reciklirajućim materijalima, rezervacijama i statističkim podacima o kupljenim materijalima i stanju skladišta. Unos i izmjenu stanja materijala, autonomni ispis postotka kapaciteta skladišta i obavještavanje ako dostigne kritično stanje su moguće funkcionalnosti. Softver neće samostalno mijenjati i predviđati stanje skladišta. Materijali koji će se pratiti na softveru su: papir, plastika, staklo i metal. Od toga treba pisati cijena po kilogramu u eurima zasebno u jednoj tablici. Kapacitet skladišta za svaki materijal i kritično stanje na skladištu u drugoj tablici.

### 1.3. Definicije, akronimi i skraćenice 
**OS (Operacijski sustav)** - Temeljni program koji upravlja računalom i omogućava interakciju korisnika i računala.

**IPP (Internet Printing Protocol)** - Set pravila koji uređaji koriste za međusobno osposobljavanje printanja dokumenata.

**API (Programsko sučelje aplikacije)** - Programsko sučelje za pristpus funkcionalnosti i podatcima softvera ili servisa. 

**Centra za recikliranje** - objekt ili lokacija namijenjena primanju, sortiranju i obradi reciklabilnog otpada radi ponovne uporabe ili prerade u nove proizvode.

**Komunalni sistem** - obuhvaća infrastrukturu, usluge i procese koji se koriste za upravljanje otpadom, vodom, energijom i drugim javnim resursima u urbanim područjima. Ovo uključuje prikupljanje i obradu otpada, pročišćavanje vode, upravljanje energijom i održavanje javnih površina.

**Zaposlenik** - radnik u centru za recikliranje

**Kritično stanje na skladištu** - postotak kapaciteta po materijalu koji se smatra kritičnim stanjem zalihe ako količina toga materijala se spusti ispod navedenog postotka.

**Administrator** - Ovlaštena pozicija zaposlenika koji su odgovorni za sve administrative poslove organizacije. U kontekstu aplikacije ovlast administratora može imati više pozicija, primjerice voditelj, direktor i sl. oviseći o strukturi zaposlenih.


### 1.4. Reference 
[IEEE 830-1998](https://standards.ieee.org/ieee/830/1222/)

[Reciklarno dvorište Varaždin](https://www.cistoca-vz.hr/RD_Varazdin.html)

[Dokument opisa problemske domene](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Korisni%C4%8Dki%20zahtjevi%20-%20Softver%20za%20upravljanje%20recikliranjem%20i%20kapacitetima%20u%20gradu.pdf)


### 1.5. Struktura dokumenta 
Ostatak dokumenta opisuje tko, kako, na koji način se koristi aplikacija, njezina ograničenja i sve ostalo.

## 2. Općeniti opis

### 2.1. Perspektiva proizvoda

Softversko rješenje u kontekstu sustava komunalnog sistema grada Varaždina ovisi o podacima koje unose radnici koji održavaju i bilježe stanje. Jednako tako, sustav bi sam po sebi trebao biti primjenjiv za drugi grad unutar komunalnog sustava Hrvatske te bi trebao biti općenit. Namijenjen je za Windows operativni sustav na stolnim računalima s obzirom da su oni daleko najkorišteniji u Hrvatskim državnim ustanovama, te bi trebao funkcionirati na računalima niskih specifikacija. Mora imati mogućnost priključka na internet radi ažuriranja baze podataka svih računala koja ga koriste, kao i podršku za IPP protokol za ispisivanje informacija.

### 2.2. Funkcije proizvoda 
Softver bi trebao sadržavati prvo stranicu za prijavu, da svaki zaposlenik može bilježiti vrijeme kada je pokrenuo i zatvorio softver. Nakon toga, trebao bi pružiti pregled najvažnijih informacija, kao što su:
* Stanje papira, plastike, stakla i metala
* Opcije dostupne korisniku trebale bi uključivati ažuriranje stanja
* Printanje stanja
* Generiranje izvještaja po vrsti reciklabilnih materijala
* Sortiranje po svim potrebnim informacijama (cijena, količina, stanje i sl), ažuriranje tj. evidentiranje bi trebalo se pohranjivati da korisnik aplikacije imao uvid kad sve je stanje mijenjano
* Uvid na stanje skladišta tadašnje evidencije.


### 2.3. Karakteristike korisnika 
Tip korisnika koji će koristiti ovaj softver su zaposlenici i administratori. Zaposleni će imati pristup funkcijama koje su već navedene, kao što su ispisivanje naloga, filtriranje, pregledavanje i ažuriranje. Administratori će imati dodatne privilegije, kao što su dodavanje, uklanjanje i mijenjanje praćenih materijala, kao i postavljanje postotka kritičnog stanja. Također će imati pristup funkcijama kao što su upravljanje korisničkim računima, uvid u korištenje aplikacije od strane zaposlenika te dodavanje, uklanjanje i ažuriranje korisničkih računa.

### 2.4. Ograničenja 
Aplikacija nije namijenjena podršci za druge operacijske sustave osim Windows OS-a jer se rijetko koriste u državnom sektoru, posebno na radnim računalima. Izrada podrške za takve operativne sustave bi bila prevelik utrošak vremena i resursa. Isti slučaj vrijedi i za mobilne aplikacije, pa stoga mobiteli i tableti nisu uzeti u obzir. Administratori bi trebali biti jedini koji imaju mogućnost izrade i modifikacije korisničkih računa da se spriječi korištenje aplikacije od strane ljudi van komunalnog sistema, međutim, mora se naglasiti da naručitelj nije specificirao ovakve zahtjeve ali bez njih aplikacija bi bila ugrožena.

### 2.5. Pretpostavke i ovisnost 
Predviđa se da će ovo rješenje imati dugoročnu upotrebu i bit će prošireno izvan Varaždina, stoga će biti potrebno ugraditi neku vrstu povezanosti s zajedničkom bazom podataka putem interneta. Budući da će aplikacija ostati jednostavna i rijetko će se ažurirati, neće zahtijevati prilagodbu novim API-ima i slično, ističe se da je napisana na jednostavnom i poznatom jeziku. To će olakšati razumijevanje svim inženjerima koji je budu ažurirali tijekom dugog vremenskog razdoblja, čime se štedi vrijeme koje bi inače bilo potrošeno na učenje novih tehnologija.

### 2.6. Ostalo 
Elaboracija ostalis aspekata aplikacije nije potrebna.

## 3. Specifični funkcionalni zahtjevi

Naziv|Opis
-|-
Identifikator|FZ-1
Zahtjev|Sustav će omogućiti ručni unos podataka o materijalu (samo brojčane vrijednosti).
Obrazloženje | Korisnici softvera trebaju imati metodu unosa podataka da bi uopće bilo moguće njihovo praćenje. Ograničenja ovog zahtjeva su da unos može biti samo ne negativna brojčana vrijednost. Podatci koji se unose su : metal, plastika, staklo i papir.
Način provjere | Uneseni podaci moraju biti vidljivi odmah nakon unosa i dostupni u svakom trenutku kad korisnih se nalazi na stranici programa gdje bi isti trebali pisati.
Prioritet[1-5] | 1
Izvor/Porijeklo | Korisnički zahtjev.

Naziv|Opis
-|-
Identifikator|FZ-2
Zahtjev|Sustav će omogućiti prikaz dohvaćenih podataka.
Obrazloženje | Korisnik mora imati način za pregled podataka koji su pretraženi, uz dodatne mogućnosti sortiranja podataka prema različitim parametrima. To uključuje sortiranje po postotku, kako od najvećeg prema najmanjem, tako i obrnuto i sortiranje po datumu zadnje izmjene, kako od najkasnijeg prema najranijem, tako i obrnuto. Također, treba omogućiti sortiranje po količini, kako od najveće prema najmanjoj, tako i obrnuto, uzimajući u obzir jediničnu cijenu prikazanu u eur/kg, i to od najskuplje do najjeftinije i obrnuto. Ograničenje je da zahtjev ne može filtrirati po prilagođenim filterima, tj. filterima koji nisu navedeni u obrazloženju.
Način provjere | Nakon dohvata podataka, korisniku trebaju isti biti prikazani na stranici aplikacije, sa svim potrebnim informacijama, nadalje nakon svakog klika mišem na određeni parametar, korisniku bi se pregled trebao primijeniti po tome kako ih je on odabrao.
Prioritet[1-5] | 2
Izvor/Porijeklo | Korisnički zahtjev.

Naziv|Opis
-|-
Identifikator|FZ-3
Zahtjev|Sustav će omogućiti korisniku izradu izvješća o stanju materijala.
Obrazloženje | Korisnik treba imati mogućnost da izradi izvještaj pojedinih materijala sa tim da ima opciju koje materijale želi u izvješću, bilo to samo jedan materijal ili više. Također u izvješću treba biti sadržano trenutačni količinski iznos svih materijala, ukupan iznos, postotak popunjenog kapaciteta, postotak kritičnog stanja, cijena materijala po kilogramima i trenutna ukupna cijena proizvoda (trenutačni kapacitet * cijena po kilogramu). Korisnik bi trebao imati opciju ispisa izvješća unutar same aplikacije, PDFa, word docx ili printanja Ograničenje zahtjeva je da nema mogućnost ispisa tko je zahtijevao izvješće. Ne može više metoda ispisa izvješća primijeniti na isto izvješće, već mora birati u kojem formatu će ispisati.
Način provjere | Pregled samog izvješća nakon podnesenog zahtjeva uz sve informacije koje trebaju biti prikazane u istom.
Prioritet[1-5] | 2
Izvor/Porijeklo | Korisnički zahtjev.

Naziv|Opis
-|-
Identifikator|FZ-4
Zahtjev|Sustav će omogućiti korisniku prikaz statistički podataka
Obrazloženje |Softver bi trebao omogućiti korisniku da dohvati statističke podatke o materijalima tako da su prikazani u prikladnom sučelju. Ovi statistički podaci mogu prikazati: ukupnu količinu svakog materijala dostupnog u sustavu, prosječnu cijenu materijala, najčešće korištene materijale te trendove potrošnje materijala kroz vremensko razdoblje. Sučelje bi trebalo omogućiti korisnicima da pregledavaju ove statističke podatke na intuitivan način, koristeći filtre i opcije sortiranja prema njihovim potrebama, također trebaju biti prikazani brojčano i/ili grafički oviseći je li ima smisla to prikazati. Ograničenja pri prikazu statističkih podataka mogu biti: nasumična promjena podataka i u sučelju da se vide simulirane promjene, korisnik bi trebao ručno izmijeniti podatke u odgovarajućem sučelju da bi se primijenile promjene.
Način provjere | Nasumičan prikaz statističkih podatka korisniku, sa odgovarajućim podatcima, svaki filter koji je omogućen korisniku bi trebao pravilno raditi.
Prioritet[1-5] | 2
Izvor/Porijeklo | Korisnički zahtjev.

Naziv|Opis
-|-
Identifikator|FZ-5
Zahtjev|Sustav će omogućiti administratoru kreiranje korisničkog računa
Obrazloženje | Administrator mora imati način da stvori račun za postojeće i buduće zaposlenike. Za to se zahtjeva funkcionalnost aplikacije gdje se može staviti svi potrebni osobni podaci korisnika za kojeg se stvara račun, korisničko ime i zaporku.  
Način provjere | Nakon unosa svih potrebnih informacija o novom računu, provjerit će se uspješnost stvaranja računa. Trebao bi biti vidljiv u bazi podataka o računima i trebao bi se moći prijaviti u sustav s tim podacima.
Prioritet[1-5] | 1
Izvor/Porijeklo | Korisnički zahtjev, administracija.

Naziv|Opis
-|-
Identifikator|FZ-6
Zahtjev|Sustav će omogućiti administratoru modificiranje podataka o materijalima.
Obrazloženje | Ovo uključuje koje sve materijale imaju na skladištu, mijenjanje vrijednosti kapaciteta, postotak kritičnog postotka i cijene po kilogramu za svaki proizvod. Svrha ovoga je dugoročna i kratkotrajna fleksibilnost softverskog rješenja jer nije realno očekivati fiksnu cijenu po kilogramu, niti kapaciteta skladišta.  
Način provjere | Trebao bi administrator kroz njegovo sučelje moći mijenjati sve potrebne vrijednosti i iste bi trebale biti vidljive na svim aplikacijama drugih korisnika.
Prioritet[1-5] | 3
Izvor/Porijeklo | Korisnički zahtjev, administracija.

Naziv|Opis
-|-
Identifikator|FZ-7
Zahtjev|Sustav će omogućiti korisniku mogućnost printanja preko aplikacije
Obrazloženje | Mogućnost printanja preko aplikacije pruža praktičan način za korisnike da dobiju fizičke kopije podataka ili izvješća koje su generirali u sustavu. Ovo olakšava dijeljenje informacija s drugima ili arhiviranje važnih dokumenata. Integracija funkcionalnosti printanja u aplikaciju eliminira potrebu za korištenjem vanjskih programa ili dodatnih koraka da bi se dokumenti ispisali, čime se poboljšava korisničko iskustvo i povećava učinkovitost korištenja sustava.
Način provjere | Korisnik će odabrati opciju za printanje, potom će iskočiti sučelje sa sukladnim mogućnostima o količini i formatu printanja. Na kraju bi trebao iz printera dobiti papirnu kopiju dokumenta.
Prioritet[1-5] | 2
Izvor/Porijeklo | Korisnički zahtjev, uprava.

Naziv|Opis
-|-
Identifikator|FZ-8
Zahtjev|Sustav će omogućiti prikaz obavijesti korisnicima putem korisničkog sučelja ili e-pošte. Samo sama aplikacija i administratori će imati mogućnost slanja ovih obavijesti.
Obrazloženje | Aplikacija bi trebala obavještavati korisnike o određenim stvarima na primjer: <ul><li>Postotak stanja nekog materijala prilazi kritičnom stanju (predlažemo do 5%)</li><li>Postotak stanja nekog materijala prilazi 100% (predlažemo obavijest nakon prelaska 90% kapaciteta)</li><li>Obavijesti administratora, direktora ili drugih voditelja centra za recikliranje</li></ul>Trebao bi administrator imati mogućnost slanja obavijesti ručno ili automatski zadati sistemu slanje, oviseći koja je vrsta obavijesti. 
Način provjere | Nakon automatskog odabira slanja ili ručnog, obavijest bi trebala stići svim korisnicima kojima je namijenjena
Prioritet[1-5] | 5
Izvor/Porijeklo | Administracija.

Naziv|Opis
-|-
Identifikator|FZ-9
Zahtjev|Sustav će omogućiti praćenje povijesti promjena za svaki materijal uz dokumentiranje svake akcije kao što su dodavanje, modifikacija ili brisanje uz pohranu uz pohranu relativnih metapodataka.
Obrazloženje | Praćenje povijesti promjena za svaki materijal je bitno radi osiguranja transparentnosti i pouzdanosti podataka. Dokumentiranje svake akcije omogućuje korisnicima da vide kako se materijali mijenjaju tijekom vremena, što je ključno za donošenje informiranih odluka. Pohrana relativnih metapodataka omogućuje detaljan uvid u svaku promjenu, uključujući tko je izvršio promjenu, kada je izvršena i koje su specifične informacije bile promijenjene. Ovo poboljšava transparentnost, olakšava praćenje odgovornosti i pomaže u rješavanju eventualnih problema s podacima.
Način provjere | Nakon bilo kakve promjene nekog materijala. Trebao bi isti korak biti spremljen u povijesti promjena, sa svim podatcima o modifikaciji.
Prioritet[1-5] | 3
Izvor/Porijeklo | Uprava centra za recikliranje.

Naziv|Opis
-|-
Identifikator|FZ-10
Zahtjev|Sustav će omogućiti administratoru upravljanje korisničkim dozvolama i pristupom podacima putem administratorskog sučelja.
Obrazloženje | Upravljanje korisničkim dozvolama i pristupom podacima je ključno za osiguranje sigurnosti i zaštite podataka. Administratorsko sučelje omogućuje administratorima da definiraju različite razine pristupa za korisničke račune, osiguravajući da svaki korisnik ima samo pristup podacima koji su im potrebni za obavljanje svojih zadataka. Ovo sprječava neovlašteni pristup osjetljivim podacima i minimizira rizik od zloupotrebe ili curenja podataka.
Način provjere | Nakon određene modifikacija, primjerice brisanje računa. Više se ne bi moglo pristupiti aplikaciji putem podataka toga računa.
Prioritet[1-5] | 3
Izvor/Porijeklo | Administracija.

## 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera, biti će realizirani samo zahtjevi sa prioritetima 1 i 2
to su:

* **FZ-1** - Sustav će omogućiti ručni unos podataka o materijalu (samo brojčane vrijednosti).
* **FZ-2** - Sustav će omogućiti prikaz dohvaćenih podataka.
* **FZ-3** - Sustav će omogućiti korisniku izradu izvješća o stanju materijala.
* **FZ-4** - Sustav će omogućiti korisniku prikaz statistički podataka.
* **FZ-5** - Sustav će omogućiti administratoru kreiranje korisničkog računa.
* **FZ-7** - Sustav će omogućiti korisniku mogućnost printanja preko aplikacije.

Tek u budućim iteracijama će ostali Funkcijski zahtjevi biti dodani, i naravno ima prostor za potencijalno još zahtjeva u još daljnim iteracijama, kojima se ovaj dokument ne bavi, zahtjevim u budućim iteracijama su:
* **FZ-6** - Sustav će omogućiti administratoru modificiranje podataka o materijalima.
* **FZ-8** - Sustav će omogućiti prikaz obavijesti korisnicima putem korisničkog sučelja ili e-pošte. Samo sama aplikacija i administratori će imati mogućnost slanja ovih obavijesti.
* **FZ-9** - Sustav će omogućiti praćenje povijesti promjena za svaki materijal uz dokumentiranje svake akcije kao što su dodavanje, modifikacija ili brisanje uz pohranu uz pohranu relativnih metapodataka.
* **FZ-10** - Sustav će omogućiti administratoru upravljanje korisničkim dozvolama i pristupom podacima putem administratorskog sučelja.

## 4. NEFUNKCIONALNI ZAHTJEVI

  ### 4.1. Izgled softvera
   NFZ-1 - Sustav će interakciju s korisnikom i administratorom omogućiti preko grafičkog sučelja.
   NFZ-2 - Sustav će imati kelly-green - bijelu paletu boja

 ### 4.2. Performanse softvera
  NFZ-3 - Lokalne (ne ovisne o internetu) funkcionalnosti će biti dostupne 24 sata u danu 365 dana u godini.

  ### 4.3. Izvođenje softvera i okruženja
  NFZ-4 - Sustav treba raditi na računalima s Windows 11 operacijskim sustavom. 

## 5. SKICE ZASLONA
  ### 5.1. Stranica za prijavu
  ![Stranica za prijavu](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Prijavna%20stranica.jpg)

  ### 5.2. Početna stranica
  ![Početna stranica](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Pocetna%20stranica.jpg)

  ### 5.3. Stranica pregleda
  ![Pregledna stranica](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Stranica%20pregleda.jpg)

  ### 5.4. Stranica unosa
  ![Pregled unosa](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Stranica%20unosa.jpg)

  ### 5.5. Stranica ispisa
  ![Pregled ispisa](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Stranica%20ispisa.jpg)

  ### 5.6. Stranica statistike
  ![Pregled statistike](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Stranica%20statistike.jpg)