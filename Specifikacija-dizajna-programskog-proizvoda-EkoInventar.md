<h1 align="centre">Specifikacija dizajna programskog proizvoda EkoInventar</h1>
<h2 align="centre">Softver za upravljanje recikliranjem i kapacitetima u gradu</h2>

## 2.1. Opis slučajeva korištenja
![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-PetarFOI/blob/master/Documentation/CD%20-%20EkoInventar.jpg)
1. Dijagram slučajeva korištenja

U dijagramu slučaja korištenja nalaze se svi prioritetni zahtjevi. Između "Ručni unos podataka o materijalu" i "Izrada izvješća o stanju materijala" imamo vezu `<<include>>` jer se potrebno je imati unesene podatke kako bi ih mogli uopće prikazati u izvješću. Također između "Prijava u sustav" i "Kreiranje korisničkog računa", "Modificiranje podataka o materijalima" imamo veze `<<include>>` jer mora se ustanoviti da smo prijavljeni kao administrator ako bi htjeli raditi bilo koju od ove 2 mogućnosti. I imamo izmežu "Prikazivanje pretraženih podataka o materijalu" i "Prikaz statističkih podataka" imamo `<<extend>>` jer nakon prikaza imamo opciju da prikažemo iste podatke na drugačiji način ali to nije potrebno i korisnik može obje radnje samostalno izvršiti od jedna druge.

## 2.2 Specifikacija slučaja korištenja - Modificiranje podataka o materijalima
### 2.2.1 Detaljna specifikacija - Modifiiciranje podataka o materijalima