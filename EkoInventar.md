<h1 align="center">Specifikacija softverskih zahtjeva za EkoInventar </h1>
<h2 align="center"> Softver za upravljanje recikliranjem i kapacitetima u gradu <h2>

## 1. Uvod
### 1.1. Svrha
Dokument je namijenjen softverskom arhitektu kao uputa za modeliranje aplikacije, programeru kao smjernica za izradu aplikacije te testeru za provjeru pokrivanja svih zahtjeva. Pri pisanju određenih dijelova SRS-a uzeta je u obzir preporuka IEEE 830-1998 kao smjernica.

### 1.2. Opseg 
U javnom sektoru, softversko rješenje "EkoInventar" koristi se kao sustav za evidentiranje, praćenje evidencije i općeniti pregled rada centra za recikliranje. Ovo je potpuno novo rješenje, s obzirom na nedostatak centraliziranog sustava za evidentiranje do sada. Softver omogućuje jednostavan pristup informacijama o reciklirajućim materijalima, rezervacijama te statističkim podacima o kupljenim materijalima i stanju skladišta. Funkcionalnosti uključuju unos i izmjenu stanja materijala, autonomni ispis postotka kapaciteta skladišta te obavještavanje ako dostigne kritično stanje. Važno je napomenuti da softver neće samostalno mijenjati ili predviđati stanje skladišta. Materijali koji će se pratiti u softveru su: papir, plastika, staklo i metal. Za svaki od njih bit će navedena cijena po kilogramu u eurima, odvojeno u jednoj tablici. Kapacitet skladišta i kritično stanje za svaki materijal bit će prikazani u drugoj tablici.

U aplikaciji "EkoInventar" detaljno se prate cijene materijala kako bi korisnici imali jasnu sliku o financijskim aspektima recikliranja. Na primjer, cijena papira iznosi 0.03 eura po kilogramu, plastike 0.04 eura po kilogramu, stakla 0.02 eura po kilogramu i metala 0.06 eura po kilogramu. Također, evidentirani su i trenutni kapaciteti skladišta za svaki od materijala: papir (2000 kg), plastika (3000 kg), staklo (2500 kg) i metal (1500 kg). Ovim se osigurava efikasno upravljanje zaliham i praćenje financijskih aspekata recikliranja.
Zadano kritično stanje je: 20% za Papir, 15% za Plastiku, 10% za Staklo i 5% za Metal.

Aplikacija će biti prikazana kroz persektivu Administratora kao korisničke ovlasti, koja je objasnjena u donjem dijelu dokumenta. 

EkoInventar omogućuje centralizirano praćenje svih informacija o reciklirajućim materijalima na jednom mjestu, što olakšava pristup relevantnim podacima i smanjuje potrebu za ručnim evidencijama.Aplikacija pruža realno vrijeme informacije o trenutnom stanju zaliha za svaki od materijala, omogućavajući administratorima da brzo identificiraju potrebu za dopunom zaliha ili preraspodjelom materijala.Praćenje cijena materijala i financijskih aspekata recikliranja pomaže u stvaranju jasne slike o troškovima i prihodima povezanim s recikliranjem. To omogućuje bolje donošenje odluka i optimizaciju financijskih resursa.Sustav automatski generira obavijesti kada se dosegnu kritične razine zaliha, što pomaže u sprječavanju nedostatka materijala i osigurava kontinuiranu operativnost centra za recikliranje.
EkoInventar pruža detaljne statističke podatke o kupljenim materijalima i njihovoj upotrebi, što omogućuje bolje razumijevanje trendova i identifikaciju područja za poboljšanje u procesu recikliranja.Eliminiranje potrebe za ručnim vođenjem evidencije i generiranje izvještaja smanjuje administrativno opterećenje i oslobađa vrijeme za druge važne zadatke.Korisnici sustava imaju pristup transparentnim informacijama o stanju zaliha i financijskim aspektima recikliranja, što povećava povjerenje dionika u procesu recikliranja.Praćenje i dokumentiranje svih operacija vezanih uz recikliranje pomaže organizacijama da se pridržavaju propisa i standarda u području zaštite okoliša i recikliranja.Automatizirane funkcionalnosti, poput obavještavanja o kritičnim razinama zaliha, smanjuju vrijeme potrebno za reaktivno upravljanje i omogućuju brže donošenje odluka.EkoInventar pridonosi održivom upravljanju resursima kroz efikasno praćenje, upravljanje i optimizaciju procesa recikliranja, što doprinosi zaštiti okoliša i smanjenju negativnog utjecaja na prirodu.

### 1.3. Definicije, akronimi i skraćenice 
**OS (Operacijski sustav)** - Temeljni program koji upravlja računalom i omogućava interakciju korisnika i računala.

**IPP (Internet Printing Protocol)** - Set pravila koji uređaji koriste za međusobno osposobljavanje printanja dokumenata.

**API (Programsko sučelje aplikacije)** - Programsko sučelje za pristpus funkcionalnosti i podatcima softvera ili servisa. 

**Centra za recikliranje** - objekt ili lokacija namijenjena primanju, sortiranju i obradi reciklabilnog otpada radi ponovne uporabe ili prerade u nove proizvode.

**Komunalni sistem** - obuhvaća infrastrukturu, usluge i procese koji se koriste za upravljanje otpadom, vodom, energijom i drugim javnim resursima u urbanim područjima. Ovo uključuje prikupljanje i obradu otpada, pročišćavanje vode, upravljanje energijom i održavanje javnih površina.

**Zaposlenik** - radnik u centru za recikliranje

**Kritično stanje na skladištu** - Kritično stanje zalihe postiže se kada količina određenog materijala padne ispod određenog postotka kapaciteta skladišta. Na primjer, ako se za papir odredi da je kritično stanje kada količina padne ispod 20% kapaciteta skladišta, tada će softver generirati obavijest kada količina papira u skladištu padne ispod te razine.

**Korisnik** - Tip korisničkog računa dan novim zaposlenicima koji imaju jako ograničene ovlasti, u ovom slučaju su to unos, ispis, statistički prikaz i printanje podataka o materijalima.

**Administrator** - ili superkorisnik, je tip korisničkog računa koji je ovlašten u svim dijelovima aplikacije. Kako ova aplikacija je namjenjena za vođenje stanja skladišta komunalnog spremišta, većina zaposlenika uglavnom ima ovu ovlast, omogućuje modificiranje podataka, kreiranje i brisanje računa (osim računa iste razine tj. drugih administatora, to mogu samo programeri), i sve ovlasti koje korisnik ima.


### 1.4. Reference 
[IEEE 830-1998](https://standards.ieee.org/ieee/830/1222/)

[Reciklarno dvorište Varaždin](https://www.cistoca-vz.hr/RD_Varazdin.html)

[Dokument opisa problemske domene](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Korisni%C4%8Dki%20zahtjevi%20-%20Softver%20za%20upravljanje%20recikliranjem%20i%20kapacitetima%20u%20gradu.pdf)


### 1.5. Struktura dokumenta 
Ostatak dokumenta opisuje tko, kako, na koji način se koristi aplikacija, njezina ograničenja i sve ostalo.

## 2. Općeniti opis

### 2.1. Perspektiva proizvoda
Softversko rješenje u kontekstu sustava komunalnog sistema grada Varaždina oslanja se na podatke koje unose radnici koji održavaju i bilježe stanje. Sustav treba biti prilagodljiv i primjenjiv za druge gradove unutar komunalnog sustava Hrvatske te bi trebao biti općenit. Posebno je namijenjen za Windows operativni sustav, s obzirom da su računala s tim operativnim sustavom najčešće korištena u hrvatskim državnim ustanovama, te treba funkcionirati na računalima s niskim specifikacijama. Bitna je mogućnost povezivanja na internet radi ažuriranja baze podataka svih računala koja koriste softver, kao i podrška za IPP protokol za ispisivanje informacija.

### 2.2. Funkcije proizvoda 
Softver bi trebao sadržavati prvo stranicu za prijavu, da svaki zaposlenik može bilježiti vrijeme kada je pokrenuo i zatvorio softver. Nakon toga, trebao bi pružiti pregled najvažnijih informacija, kao što su:
* Stanje papira, plastike, stakla i metala
* Opcije dostupne korisniku trebale bi uključivati ažuriranje stanja
* Printanje stanja
* Generiranje izvještaja po vrsti reciklabilnih materijala
* Sortiranje po svim potrebnim informacijama (cijena, količina, stanje i sl), ažuriranje tj. evidentiranje bi trebalo se pohranjivati da korisnik aplikacije imao uvid kad sve je stanje mijenjano
* Uvid na stanje skladišta tadašnje evidencije.


### 2.3. Karakteristike korisnika 
Korisnici ovog softvera podijeljeni su u dvije glavne kategorije: zaposlenici i administratori. Zaposlenici će imati pristup osnovnim funkcijama, uključujući ispisivanje naloga, filtriranje, pregledavanje i ažuriranje podataka. S druge strane, administratori će imati dodatne privilegije koje uključuju dodavanje, uklanjanje i mijenjanje praćenih materijala, kao i postavljanje postotka kritičnog stanja. Također će imati pristup funkcijama za upravljanje korisničkim računima, praćenje korištenja aplikacije od strane zaposlenika te dodavanje, uklanjanje i ažuriranje korisničkih računa.

### 2.4. Ograničenja 
Aplikacija nije namijenjena podršci za druge operativne sustave osim Windows OS-a, budući da se rijetko koriste u ovakvim poduzećima, posebno na radnim računalima. Izrada podrške za takve operativne sustave bi bila prevelik utrošak vremena i resursa. Isti je slučaj i za mobilne aplikacije, pa stoga mobiteli i tableti nisu uzeti u obzir. Administratori bi trebali imati jedini pristup izradi i modifikaciji korisničkih računa kako bi se spriječilo korištenje aplikacije od strane osoba izvan komunalnog sustava. Važno je napomenuti da naručitelj nije specificirao ove zahtjeve, ali njihovo uvođenje ključno je za sigurnost i integritet aplikacije.

### 2.5. Pretpostavke i ovisnost 
Predviđa se da će ovo rješenje imati dugoročnu upotrebu i bit će prošireno izvan Varaždina, stoga će biti potrebno ugraditi neku vrstu povezanosti s zajedničkom bazom podataka putem interneta. Budući da će aplikacija ostati jednostavna i rijetko će se ažurirati, neće zahtijevati prilagodbu novim API-ima i slično. Ističe se da je napisana na jednostavnom i poznatom jeziku. To će olakšati razumijevanje svim inženjerima koji je budu ažurirali tijekom dugog vremenskog razdoblja, čime se štedi vrijeme koje bi inače bilo potrošeno na učenje novih tehnologija.

### 2.6. Ostalo 
Elaboracija ostalis aspekata aplikacije nije potrebna.

## 3. Specifični funkcionalni zahtjevi

Naziv|Opis
-|-
Identifikator|FZ-1
Zahtjev|Sustav će omogućiti ručni unos podataka o materijalu.
Obrazloženje | Korisnici softvera trebaju imati metodu unosa podataka da bi uopće bilo moguće njihovo praćenje. Ograničenja ovog zahtjeva su da unos može biti samo ne negativna brojčana vrijednost. Podatci koji se unose su : metal, plastika, staklo i papir.
Način provjere | Uneseni podaci će biti vidljivi odmah nakon unosa i dostupni u svakom trenutku.
Prioritet[1-5] | 1
Izvor/Porijeklo | Korisnički zahtjev.

Naziv|Opis
-|-
Identifikator|FZ-2
Zahtjev|Sustav će omogućiti prikazivanje pretraženih podataka o materijalima.
Obrazloženje | Korisnik treba imati način za pregled podataka koji su pretraženi, uz dodatne mogućnosti sortiranja podataka prema različitim parametrima. To uključuje sortiranje po postotku, kako od najvećeg prema najmanjem, tako i obrnuto, te sortiranje po datumu zadnje izmjene, kako od najkasnijeg prema najranijem, tako i obrnuto. Također, treba omogućiti sortiranje po količini, kako od najveće prema najmanjoj, tako i obrnuto, uzimajući u obzir jediničnu cijenu prikazanu u eur/kg, i to od najskuplje do najjeftinije i obrnuto. Ograničenje je da zahtjev ne može filtrirati po prilagođenim filterima, tj. filterima koji nisu navedeni u obrazloženju.
Način provjere | Nakon dohvata podataka, korisniku su prikazani na stranici aplikacije, sa svim potrebnim informacijama, nadalje nakon svakog klik mišem na određeni parametar, korisniku se pregled promijen po tome kako ih je on odabrao.
Prioritet[1-5] | 2
Izvor/Porijeklo | Korisnički zahtjev.

Naziv|Opis
-|-
Identifikator|FZ-3
Zahtjev|Sustav će omogućiti korisniku izradu izvješća o stanju materijala.
Obrazloženje | Korisnik treba imati mogućnost izrade izvješća o pojedinim materijalima, s opcijom odabira materijala koji će biti uključeni u izvješće, bilo da se radi o jednom materijalu ili više njih. Izvješće treba sadržavati sljedeće informacije: trenutačni količinski iznos svakog materijala, ukupan iznos, postotak popunjenog kapaciteta, postotak kritičnog stanja, cijenu materijala po kilogramu te trenutnu ukupnu cijenu proizvoda (trenutačni kapacitet * cijena po kilogramu). Korisnik bi trebao imati opciju ispisa izvješća unutar same aplikacije, u PDF-u, Word dokumentu ili putem printanja. Ograničenje je da nema mogućnost ispisa informacija o tome tko je zahtijevao izvješće. Također, korisnik ne može primijeniti više metoda ispisa na isto izvješće, već mora odabrati jedan format za ispis.
Način provjere | Pregled samog izvješća nakon podnesenog zahtjeva uz sve informacije koje su prikazane u istom.
Prioritet[1-5] | 2
Izvor/Porijeklo | Korisnički zahtjev.

Naziv|Opis
-|-
Identifikator|FZ-4
Zahtjev|Sustav će omogućiti korisniku prikaz statistički podataka
Obrazloženje |Softver bi trebao omogućiti korisnicima dohvat statističkih podataka o materijalima putem prikladnog sučelja. Ovi statistički podaci mogu obuhvaćati: Ukupnu količinu svakog materijala dostupnog u sustavu.Prosječnu cijenu materijala.Najčešće korištene materijale.Trendove potrošnje materijala kroz vremensko razdoblje.Sučelje bi trebalo omogućiti korisnicima intuitivan pregled ovih statističkih podataka kroz filtre i opcije sortiranja, te bi trebali biti prikazani i numerički i/ili grafički, ovisno o njihovoj prirodi. Ograničenja pri prikazu statističkih podataka mogu uključivati nasumične promjene podataka u sučelju radi simuliranja promjena.U tom slučaju, korisnik bi trebao ručno izmijeniti podatke u odgovarajućem sučelju da bi se primijenile promjene.
Način provjere | Nasumičan prikaz statističkih podatka korisniku, sa odgovarajućim podatcima, svaki filter koji je omogućen korisniku pravilno radit.
Prioritet[1-5] | 2
Izvor/Porijeklo | Korisnički zahtjev.

Naziv|Opis
-|-
Identifikator|FZ-5
Zahtjev|Sustav će omogućiti administratoru kreiranje korisničkog računa
Obrazloženje | Administrator mora imati način da stvori račun za postojeće i buduće zaposlenike. Za to se zahtjeva funkcionalnost aplikacije gdje se može staviti svi potrebni osobni podaci korisnika za kojeg se stvara račun, korisničko ime i zaporku.  
Način provjere | Nakon unosa svih potrebnih informacija o novom računu, provjerit će se uspješnost stvaranja računa. Vidljiv je u bazi podataka o računima i može se prijaviti u sustav s tim podacima.
Prioritet[1-5] | 1
Izvor/Porijeklo | Korisnički zahtjev, administracija.

Naziv|Opis
-|-
Identifikator|FZ-6
Zahtjev|Sustav će omogućiti administratoru modificiranje podataka o materijalima.
Obrazloženje | Ovo uključuje koje sve materijale imaju na skladištu, mijenjanje vrijednosti kapaciteta, postotak kritičnog postotka i cijene po kilogramu za svaki proizvod. Svrha ovoga je dugoročna i kratkotrajna fleksibilnost softverskog rješenja jer nije realno očekivati fiksnu cijenu po kilogramu, niti kapaciteta skladišta, i omogućuje korisniku dodavanje novih materijala.  
Način provjere | Administrator kroz njegovo sučelje može mijenjati sve potrebne vrijednosti i biti će vidljive na svim aplikacijama drugih korisnika.
Prioritet[1-5] | 2
Izvor/Porijeklo | Korisnički zahtjev, administracija.

Naziv|Opis
-|-
Identifikator|FZ-7
Zahtjev|Sustav će omogućiti korisniku mogućnost printanja preko aplikacije
Obrazloženje | Mogućnost printanja preko aplikacije pruža praktičan način za korisnike da dobiju fizičke kopije podataka ili izvješća koje su generirali u sustavu. Ovo olakšava dijeljenje informacija s drugima ili arhiviranje važnih dokumenata. Integracija funkcionalnosti printanja u aplikaciju eliminira potrebu za korištenjem vanjskih programa ili dodatnih koraka da bi se dokumenti ispisali, čime se poboljšava korisničko iskustvo i povećava učinkovitost korištenja sustava.
Način provjere | Korisnik će odabrati opciju za printanje, potom će iskočiti sučelje sa sukladnim mogućnostima o količini i formatu printanja. Na kraju bi će printera dobiti papirnu kopiju dokumenta.
Prioritet[1-5] | 2
Izvor/Porijeklo | Korisnički zahtjev, uprava.

Naziv|Opis
-|-
Identifikator|FZ-8
Zahtjev|Sustav će omogućiti prikaz obavijesti korisnicima putem korisničkog sučelja ili e-pošte.
Obrazloženje | Samo sama aplikacija i administratori će imati mogućnost slanja ovih obavijesti. Aplikacija bi trebala obavještavati korisnike o određenim stvarima na primjer: <ul><li>Postotak stanja nekog materijala prilazi kritičnom stanju (predlažemo do 5%)</li><li>Postotak stanja nekog materijala prilazi 100% (predlažemo obavijest nakon prelaska 90% kapaciteta)</li><li>Obavijesti administratora, direktora ili drugih voditelja centra za recikliranje</li></ul>Trebao bi administrator imati mogućnost slanja obavijesti ručno ili automatski zadati sistemu slanje, oviseći koja je vrsta obavijesti. 
Način provjere | Nakon automatskog odabira slanja ili ručnog, obavijest će stići svim korisnicima kojima je namijenjena
Prioritet[1-5] | 5
Izvor/Porijeklo | Administracija.

Naziv|Opis
-|-
Identifikator|FZ-9
Zahtjev|Sustav će omogućiti praćenje povijesti ažuriranja za svaki materijal uz dokumentiranje svakih metapodataka.
Obrazloženje | Praćenje povijesti promjena za svaki materijal je bitno radi osiguranja transparentnosti i pouzdanosti podataka. Dokumentiranje svake akcije omogućuje korisnicima da vide kako se materijali mijenjaju tijekom vremena, što je ključno za donošenje informiranih odluka. Pohrana relativnih metapodataka omogućuje detaljan uvid u svaku promjenu, uključujući tko je izvršio promjenu, kada je izvršena i koje su specifične informacije bile promijenjene. Ovo poboljšava transparentnost, olakšava praćenje odgovornosti i pomaže u rješavanju eventualnih problema s podacima.
Način provjere | Nakon bilo kakve promjene nekog materijala. Spremanjem tog koraka, ažuriraju se povijesti promjena, sa svim podatcima o modifikaciji.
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

Naziv|Opis
-|-
Identifikator|FZ-11
Zahtjev| Sustav će omogućiti korisniku prijavu na sustav.
Obrazloženje | Kako bi korisnik mogao se prijaviti na aplikaciju u bilo kojem trenutku, da imaju pristup aplikaciji od bilo kojeg računala sa preuzetom aplikacijom na radnom mjestu.
Način provjere | Nakon upisa podataka u potrebna polja, korisnik dolazi na početnu stranicu, i u gornjem desnom kutu može viditi podatke svoga računa.
Prioritet[1-5] | 2
Izvor/Porijeklo | Administracija.

## 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera, biti će realizirani samo zahtjevi sa prioritetima 1 i 2
to su:

* **FZ-1** - Sustav će omogućiti ručni unos podataka o materijalu.
* **FZ-2** - Sustav će omogućiti prikazivanje pretraženih podataka o materijalima.
* **FZ-3** - Sustav će omogućiti korisniku izradu izvješća o stanju materijala.
* **FZ-4** - Sustav će omogućiti korisniku prikaz statistički podataka.
* **FZ-5** - Sustav će omogućiti administratoru kreiranje korisničkog računa.
* **FZ-6** - Sustav će omogućiti administratoru modificiranje podataka o materijalima.
* **FZ-7** - Sustav će omogućiti korisniku mogućnost printanja preko aplikacije.
* **FZ-11** - Sustav će omogućiti korisniku prijavu na sustav.

Tek u budućim iteracijama će ostali Funkcijski zahtjevi biti dodani, i naravno ima prostor za potencijalno još zahtjeva u još daljnim iteracijama, kojima se ovaj dokument ne bavi, zahtjevim u budućim iteracijama su:
* **FZ-8** - Sustav će omogućiti prikaz obavijesti korisnicima putem korisničkog sučelja ili e-pošte.
* **FZ-9** - Sustav će omogućiti praćenje povijesti ažuriranja za svaki materijal uz dokumentiranje svakih metapodataka.
* **FZ-10** - Sustav će omogućiti administratoru upravljanje korisničkim dozvolama i pristupom podacima putem administratorskog sučelja.
## 4. NEFUNKCIONALNI ZAHTJEVI

  ### 4.1. Izgled softvera
   NFZ-1 - Sustav će interakciju s korisnikom i administratorom omogućiti preko grafičkog sučelja.

   NFZ-2 - Sustav će imati kelly-green - bijelu paletu boja.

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