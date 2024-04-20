<h1 align="centre">Specifikacija dizajna programskog proizvoda EkoInventar</h1>
<h2 align="centre">Softver za upravljanje recikliranjem i kapacitetima u gradu</h2>

## 2.1. Opis slučajeva korištenja
![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/CD%20-%20EkoInventar.jpg)
1. Dijagram slučajeva korištenja

U dijagramu slučaja korištenja nalaze se svi prioritetni zahtjevi. Između "Ručni unos podataka o materijalu" i "Izrada izvješća o stanju materijala" imamo vezu `<<include>>` jer se potrebno je imati unesene podatke kako bi ih mogli uopće prikazati u izvješću. Također između "Prijava u sustav" i "Kreiranje korisničkog računa", "Modificiranje podataka o materijalima" imamo veze `<<include>>` jer mora se ustanoviti da smo prijavljeni kao administrator ako bi htjeli raditi bilo koju od ove 2 mogućnosti. I imamo izmežu "Prikazivanje pretraženih podataka o materijalu" i "Prikaz statističkih podataka" imamo `<<extend>>` jer nakon prikaza imamo opciju da prikažemo iste podatke na drugačiji način ali to nije potrebno i korisnik može obje radnje samostalno izvršiti od jedna druge.

## 2.2 Specifikacija slučaja korištenja - Modificiranje podataka o materijalima
### 2.2.1 Detaljna specifikacija - Modifiiciranje podataka o materijalima
Naziv|Opis
------|--------- 
Naziv| Modifiiciranje podataka o materijalima
Kratki opis| Po potrebi, administratori mogu promjeniti određene dijelove podataka o materijalima, njihovu cijenu, maksimalan kapacitet, kritično stanje i mogu brisati/dodavati nove materijale u sustav.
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

U konkretan slučaj korištenja SučeljeModificiranja predstavlja sučelje između sustava i nastavnika, te joj dodjeljujemo stereotip granice. Unositelj možemo promatrati kao kontrolni element koji upravlja tijekom interakcije i koordinacijom drugih objekata uključenih u slučaj korištenja, pa mu dodjeljujemo stereotip kontrole (engl. control). SmještajnaJedinica dobiva stereotip entiteta (engl. entity) jer ćemo u ovom spremištu podataka unositi nove smještajne jedinice. Interakcija započinje tako što Vlasnik u FormaUnosa unosi nove podatke o smještajnoj jedinici, Unositelj preuzimati unesene podatke i provjerava njihovu ispravnost. Ako je unos neispravan, FormaUnosa će prikazati poruku o neispravnosti podataka inače će unositelj stvoriti nove smještajne jedinice na osnovu preuzetih podataka i pohraniti u spremište podataka SmještajnaJedinica