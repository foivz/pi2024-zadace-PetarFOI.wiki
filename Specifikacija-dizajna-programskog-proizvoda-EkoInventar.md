<h1 align="centre">Specifikacija dizajna programskog proizvoda EkoInventar</h1>
<h2 align="centre">Softver za upravljanje recikliranjem i kapacitetima u gradu</h2>

## 2.1. Opis slučajeva korištenja
![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/AdminKorisnik%20Cd.jpg)
1. Dijagram slučajeva korištenja

U dijagramu slučaja korištenja nalaze se svi prioritetni zahtjevi. Između "Ručnog unosa podataka o materijalu" i "Izrade izvješća o stanju materijala" imamo vezu <<include>> jer je potrebno imati unesene podatke kako bi ih uopće mogli prikazati u izvješću. Također, između "Prijava u sustav" i "Kreiranja korisničkog računa", te "Modificiranja podataka o materijalima" imamo veze <<include>> jer moramo biti prijavljeni kao administratori ako želimo raditi bilo koju od ovih dvije mogućnosti. Imamo i vezu između "Prikazivanja pretraženih podataka o materijalu" i "Prikazivanja statističkih podataka" koja je označena s <<extend>>, jer nakon prikaza imamo opciju prikazivanja istih podataka na drugačiji način, ali to nije potrebno i korisnik može obaviti obje radnje neovisno jednu o drugoj.

## 2.2 Specifikacija slučaja korištenja - Modificiranje podataka o materijalima
### 2.2.1 Detaljna specifikacija - Modificiranje podataka o materijalima
Naziv|Opis
------|--------- 
Naziv| Modificiranje podataka o materijalima
Kratki opis| Po potrebi, administratori mogu promjeniti određene dijelove podataka o materijalima, njihovu cijenu, maksimalan kapacitet, kritično stanje i mogu dodavati nove materijale u sustav.
Sudionici| Administrator
Okidači| Administrator pristupa sučelju za modificiranje podataka o materijalima
Preduvjet| Administrator je prijavljen u aplikaciju.
Stanje sustava nakon uspješnog izvršenja| Modifikacije su pohranjene i vidljive u aplikaciji.
Iznimke| Unos ne dopuštenih znakova
Stanje sustava nakon pojave iznimke| Sustav šalje poruku o grešci i podaci nisu pohranjeni
Standardni proces| <ol><li>Administrator pristupa sučelju za modificiranje podataka o materijalima</li><li>Sustav prikazuje sve materijale</li><li>Administrator odabire materijal za modifikaciju</li><li>Administrator mijena cijenu materijala</li><li>Sustav provjerava ispravnost unesenih podataka</li><li>Podaci su pohranjeni i vidljivi u sustavu</li><li>Sustav šalje poruku administratoru o uspješnoj izmjeni podataka</li></ol>
Alternativni procesi| <ul><li>(1-2) Isti koa i standardni proces</li><li>(3) stvara stavku novog materijala</li><li>(4)Mijenja kapacitet</li><li>(1-3)isto ko u standardnom, (4) mijenja kritično stanje</li><li>(6) Sustav šalje poruku administratoru o krivo unesenoj vrijednosti</li></ul>

### 2.2.2. Skice ekrana uklju;enih - Modifikacije podataka o materijalima
![Skica ekrana 1](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Skica%20-%20Modifikacija%201.jpg)
![Skica ekrana 2](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Skica%20-%20Modifikacija%202.jpg)


### 2.2.3 Dijagram slijeda - Modifikacija podataka o materijalima
![Dijagram slijeda - Modifikacija](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Dijagram%20slijeda%20-%20Modificiranje.jpg)

U konkretnom slučaju korištenja, SučeljeModificiranja predstavlja sučelje između sustava i administratora, te mu dodjeljujemo stereotip granica.
Modifikator je kontrolni element koji upravlja interakcijom i provjerava točnost našeg unosa, pa mu dodjeljujemo stereotip kontrole (engl. control).
Materijal dobiva stereotip entiteta (engl. entity) jer ćemo u ovom spremištu podataka unositi nove materijale i modificirati postojeće. Interakcija počinje tako da Administrator u SučeljeModificiranja otvara sučelje, odabire koji materijal želi modificirati ili odabire da želi unijeti novi materijal. Modifikator provjerava odgovarajuće podatke ovisno o tome je li modifikacija ili stvaranje. Ako su podaci ispravni, šalju se do Materijala, koji ih potvrđuje i šalje administratoru kao uspješan unos; inače, šalje se obavijest o neuspješnom unosu.

### 2.2.4 Dijagram aktivnosti - Modifikacija podataka o materijalima
![Dijagram aktivnosti - Modifikacija](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Activity%20Diagram.jpg)

U konkretnom slučaju korištenja imamo dva sudionika: Administratora i EkoInventar (sustav). Okidač je Administrator, pa se početni čvor nalazi u njegovoj domeni odgovornosti. Administrator otvara sučelje za modificiranje podataka, odabire novi materijal ili modifikaciju postojećeg, te unosi podatke. EkoInventar preuzima podatke, nakon čega provjerava svaki pojedinačni podatak kako bi utvrdio je li ispravno unesen (npr. ne smije biti negativne vrijednosti za cijenu). Ako je bilo koji podatak krivo unesen, sustav zaključuje aktivnost kao krivo unesenu. Inače, zaključuje aktivnost kao ispravno unesenu. Ako je provjera prošla s rezultatom točnog unosa, sustav vraća poruku Administratoru da je unos točan; u suprotnom, vraća poruku da je unos kriv.

### 2.2.5 Dijagram klasa - Modifikacija podataka o materijalima

![Dijagram klasa - Modifikacija](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Use%20Case%20Diagram2.jpg)


U ovom slučaju imamo pet klasa. Veza između Administratora i Osobe je generalizacija, jer klasa Osoba generalizira ono što se pojavljuje više puta.
Između Administratora i SučeljaModificiranja te Materijala imamo usmjerene asocijacije, jer klasa Administrator ima znanje o tim klasama, dok obrnuto ne vrijedi. Klasa SučeljeModificiranja putem metode getAtribute dohvaća objekt klase Modifikator, što predstavlja osnovnu agregaciju. Instanca Materijala uvijek nastaje unutar već postojeće instance klase Modifikator, pa je prikazana kao kompozicija.

## 2.3 Specifikacija slučaja korištenja - Prikazivanje pretraženih podataka o materijalima
### 2.3.1 Detaljna specifikacija - Prikazivanje pretraženih podataka o materijalima

Naziv|Opis
------|--------- 
Naziv| Prikazivanje pretraženih podataka o materijalima
Kratki opis| Korisnici mogu pretraživati podatke o materijalima koji su u bazi podataka, to im omogućuje lakše pronalaženje, provjeru i planiranje oko svih poslova vezanih sa materijalima. 
Sudionici| Korisnik
Okidači| Korisnikpristupa sučelju za pretraživanje
Preduvjet| Korisnikje prijavljen u aplikaciju.
Stanje sustava nakon uspješnog izvršenja| Pretraženi materijali su vidljivi na ekranu
Iznimke| Korisnikpretražuje materijal koji nisu u sustavu
Stanje sustava nakon pojave iznimke| Sustav prikazuje praznu okolinu u sučelju gdje bi se inače nalazili podaci
Standardni proces| <ol><li>Korisnikpristupa sučelju za pretraživanje</li><li>Sustav prikazuje sve informacije</li><li>Administrator unosi naziv materijala za pretragu</li><li>Sustav vraća informacije o materijalu</li><li>Podaci su vidljivi na ekranu korisnika</li></ol>
Alternativni procesi| <ul><li>(1-3) Isti kao i standardni proces</li><li>(4) sustav ne vraća informacije</li><li>(5)Nema vidljivog sadržaja u pretražitelju</li></ul>

### 2.3.2 Skice ekrana uključenih - Prikazivanje pretraženih podataka o materijalima
![Skica ekrana - Pretraživanje](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Skica%20-%20Pretra%C5%BEivanje.jpg)

### 2.3.3 Dijagram slijeda - Prikazivanje pretraženih podataka o materijalima
![Dijagram slijeda - Pretraživanje](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Dijagram%20slijeda%202.jpg)

Interakciju započinje Korisnik pristupom sučelju za pretraživanje. FormaPretraživanja je sučelje između korisnika i sustava, definirajući granicu. Pretraživač je kontrolni element stereotipan za kontrolu. Materijal je entitet koji sadrži sve podatke, poput baze podataka iz koje se čitaju podaci za pretraživanje. Nakon što korisnik unese naziv za pretraživanje, Pretraživač se spaja s bazom podataka i vraća rezultate pretraživanja korisniku ili, ako nema rezultata, ne prikazuje ništa.

### 2.3.4 Dijagram aktivnosti - Prikazivanje pretraženih podataka o materijalima
![Dijagram aktivnosti - Pretraživanje](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Dijagram%20aktivnosti%202.jpg)

Sudionici su Korisnik i EkoInventar. Interakciju započinje Korisnik upisom određenog naziva. Sustav zatim dohvaća taj string i provjerava ga u bazi podataka, uspoređujući ga s nazivima materijala. Svaki materijal koji ima sličan naziv priprema se za prikaz, dok se ostali zanemaruju. Ako postoji barem jedan materijal pripremljen za prikaz, sustav ih prikaže korisniku; inače, nema prikaza.

### 2.3.5 Dijagram klasa - Prikazivanje pretraženih podataka o materijalima
![Dijagram klasa- Pretraživanje](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Dijagram%20klasa.jpg)

U ovom slučaju imamo pet klase. Osoba generalizira ono što se pojavljuje u više klasa. Korisnik je povezan s FormaPretraživanjem i Materijalom, imajući znanje o tim klasama i može pristupiti njihovim vidljivim atributima, dok obrnuto ne vrijedi. Klasa FormaPretraživanja, metodom DohvatiMaterijale, dohvaća objekt Pretraživača, pa između njih crtamo vezu osnovne agregacije. Isto tako, postoji osnovna agregacija između Materijala i Pretraživača.

## 2.4. Kompletan dijagram klasa
![Kompletan dijagram klasa](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Kompletni%20dijagram.jpg)

U kompletnom dijagramu klasa nalazi se sedam klasa. Postoji generička veza između klase Administrator i klase Korisnik, budući da klasa Korisnik obuhvaća klasu Administrator. Također, postoji veza između klase Korisnik i klase Osoba. Između klase Administrator i klasa SučeljeModificiranja te Materijal postoji usmjerena asocijacija, budući da klasa Administrator posjeduje znanje o tim klasama, dok obrnuto ne vrijedi. Klasa SučeljeModificiranja, putem metode getAtribute, dohvaća objekt klase Modifikator, što predstavlja osnovnu agregaciju. Instanca klase Materijal uvijek nastaje unutar već postojeće instance klase Modifikator, pa je prikazana kao kompozicija. Klasa FormaPretraživanja, metodom DohvatiMaterijale, dohvaća objekt klase Pretraživač, pa se između njih crta veza osnovne agregacije. Isto tako, postoji osnovna agregacija između klase Materijal i klase Pretraživač.

## 2.5. Kompletan model podataka (ERA Dijagram)
![ERA dijagram](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/ERA.jpg)

Na kraju imamo kompletan model podataka s pet jakih i jednim slabim entitetom. Veza između entiteta Admin i FormaModifikacije, te FormaPretraživanja su 1:M jer Administrator može modificirati i pretraživati koliko god želi. Iako nije istaknuto u prethodnim dijagramima, ali je bitno za suštinu ovog sustava, Administrator je zapravo samo Korisnik s više ovlasti, pa mu je isto pretraživanje jednako dostupno kao i korisniku. Entitet Korisnik je 1:M s entitetom FormaPretraživanje jer mu je to osnovna mogućnost. Nadalje, entitet FormaModifikacija je 1:M s entitetom Materijal jer se može modificirati koliko god je potrebno. Entitet Materijal je u odnosu M:N s entitetom FormaPretraživanje putem entiteta Materijal_FormaPretraživanje jer jedan materijal može biti povezan s više različitih formi pretraživanja, a isto tako jedna forma pretraživanja može sadržavati više različitih materijala. Ova veza je M:N jer se događa između više materijala i više formi pretraživanja, stvarajući kompleksan odnos mnogi prema mnogi.