<h1 align="centre">Specifikacija dizajna programskog proizvoda EkoInventar</h1>
<h2 align="centre">Softver za upravljanje recikliranjem i kapacitetima u gradu</h2>

## 2.1. Opis slučajeva korištenja
![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/CD%20-%20EkoInventar.jpg)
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


## 2.2.3 Dijagram slijeda - Modifikacija podataka o materijalima
![Dijagram slijeda - Modifikacija](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Dijagram%20slijeda%20-%20Modificiranje.jpg)

U konkretnom slučaju korištenja, SučeljeModificiranja predstavlja sučelje između sustava i administratora, te mu dodjeljujemo stereotip granica.
Modifikator je kontrolni element koji upravlja interakcijom i provjerava točnost našeg unosa, pa mu dodjeljujemo stereotip kontrole (engl. control).
Materijal dobiva stereotip entiteta (engl. entity) jer ćemo u ovom spremištu podataka unositi nove materijale i modificirati postojeće. Interakcija počinje tako da Administrator u SučeljeModificiranja otvara sučelje, odabire koji materijal želi modificirati ili odabire da želi unijeti novi materijal. Modifikator provjerava odgovarajuće podatke ovisno o tome je li modifikacija ili stvaranje. Ako su podaci ispravni, šalju se do Materijala, koji ih potvrđuje i šalje administratoru kao uspješan unos; inače, šalje se obavijest o neuspješnom unosu.

## 2.2.4 Dijagram aktivnosti - Modifikacija podataka o materijalima
![Dijagram aktivnosti - Modifikacija](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Activity%20Diagram.jpg)

U konkretnom slučaju korištenja imamo dva sudionika: Administratora i EkoInventar (sustav). Okidač je Administrator, pa se početni čvor nalazi u njegovoj domeni odgovornosti. Administrator otvara sučelje za modificiranje podataka, odabire novi materijal ili modifikaciju postojećeg, te unosi podatke. EkoInventar preuzima podatke, nakon čega provjerava svaki pojedinačni podatak kako bi utvrdio je li ispravno unesen (npr. ne smije biti negativne vrijednosti za cijenu). Ako je bilo koji podatak krivo unesen, sustav zaključuje aktivnost kao krivo unesenu. Inače, zaključuje aktivnost kao ispravno unesenu. Ako je provjera prošla s rezultatom točnog unosa, sustav vraća poruku Administratoru da je unos točan; u suprotnom, vraća poruku da je unos kriv.

## 2.2.5 Dijagram klasa - Modifikacija podataka o materijalima

![Dijagram klasa - Modifikacija](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/Use%20Case%20Diagram2.jpg)


U ovom slučaju imamo pet klasa. Veza između Administratora i Osobe je generalizacija, jer klasa Osoba generalizira ono što se pojavljuje više puta.
Između Administratora i SučeljaModificiranja te Materijala imamo usmjerene asocijacije, jer klasa Administrator ima znanje o tim klasama, dok obrnuto ne vrijedi. Klasa SučeljeModificiranja putem metode getAtribute dohvaća objekt klase Modifikator, što predstavlja osnovnu agregaciju. Instanca Materijala uvijek nastaje unutar već postojeće instance klase Modifikator, pa je prikazana kao kompozicija.
