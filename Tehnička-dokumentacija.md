# <a name="__RefHeading___Toc2951_1652726084"></a>1.Uvod

## <a name="__RefHeading___Toc382_463963125"></a>1.1.Svrha dokumenta

Svrha ovog dokumenta je davanje detaljnog opisa zahtjeva za Rasho aplikaciju.

## <a name="__RefHeading___Toc384_463963125"></a>1.2.Opseg projekta

Rasho je aplikacija namjenjena za stolarsku tvrtku. Pomoću aplikacije stolari lagano mogu kreirati i poslati narudžbe dobavljačima, voditi evidencije, dodavati proizvode u bazu, dodavati nove korisnike u bazu, njihove uloge te uređivati i brisati iste.

## <a name="__RefHeading___Toc386_463963125"></a>1.3.Definicije <span lang="hr-HR">i skraćenice</span>

<table width="642" cellspacing="0" cellpadding="4"><colgroup><col width="117"> <col width="508"></colgroup>

<tbody>

<tr valign="top">

<td style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in" width="117">

<font face="Liberation Serif, serif">**Pojam**</font>

</td>

<td style="border: 1px solid #000000; padding: 0.04in" width="508">

<font face="Liberation Serif, serif">**Definicija**</font>

</td>

</tr>

<tr valign="top">

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in" width="117">

<font face="Liberation Serif, serif">Korisnik</font>

</td>

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in" width="508">

<font face="Liberation Serif, serif">Netko tko koristi aplikaciju</font>

</td>

</tr>

<tr valign="top">

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in" width="117">

<font face="Liberation Serif, serif">Stolar</font>

</td>

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in" width="508">

<font face="Liberation Serif, serif">Korisnik koji je ograničen na osnovne dijelove aplikacije</font>

</td>

</tr>

<tr valign="top">

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in" width="117">

<font face="Liberation Serif, serif">Administrator</font>

</td>

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in" width="508">

<font face="Liberation Serif, serif">Korisnik koji ima ovlasti nad svim dijelovima aplikacije</font>

</td>

</tr>

<tr valign="top">

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in" width="117">

<font face="Liberation Serif, serif">Element</font>

</td>

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in" width="508">

<font face="Liberation Serif, serif">Proizvod koji je dio složenijeg proizvoda</font>

</td>

</tr>

<tr valign="top">

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in" width="117">

<font face="Liberation Serif, serif">UI Element</font>

</td>

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in" width="508">

<font face="Liberation Serif, serif">Kontrola na formi</font>

</td>

</tr>

<tr valign="top">

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in" width="117">

<font face="Liberation Serif, serif">Komponenta</font>

</td>

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in" width="508">

<font face="Liberation Serif, serif">Dio koji u proizvodu ima svoju ulogu</font>

</td>

</tr>

</tbody>

</table>

## <a name="__RefHeading___Toc388_463963125"></a>1.4.Reference

<font face="Liberation Serif, serif">IEEE Recommended Practice for Software Requirements Specifications, IEEE Std 830-1998.</font>

## <a name="__RefHeading___Toc390_463963125"></a>1.5.Pregled

Drugo poglavlje daje pregled o sustavskim funkcionalnostima i interakcijom našeg sustava sa drugima. Također daje pregled slučaja korištenja, ERA modela baze podataka te prikaz korištenih klasa.

U trećem poglavlju mogu se pronaći informacije o korisničkom sučelju, sklopovskom sučelju, programskom sučelju i komunikacijskom sučelju. U obilježjima sustava su detaljno opisane funkcionalnosti upravljanja korisnicima i upravljanja proizvodima.

# <a name="__RefHeading___Toc392_463963125"></a>2.Cjelokupan opis

## <a name="__RefHeading___Toc394_463963125"></a>2.1.Perspektiva produkta

Baza podataka aplikacije RashoApp pohranjuje ove informacije
* Korisničke podatke - uključuje osobne podatke korisnika kao i njihova korisnička imena, lozinke te njegovu ulogu.
* Podatke o djelovima - uključuje podatke o dimenzijama djela i materijala od kojeg je dio napravljen.
* Podatke o proizvodima - uključuje podatke o nazivu, dimenzijama i slici proizvoda, djelova koji sačinjavaju proizvod te elemenata koji su uključeni u proizvod
* Podatke o narudžbama -  sadrži podatke o dobavljaču, datumu i stavkama narudžbe.

## <a name="__RefHeading___Toc396_463963125"></a>2.2.Funkcije produkta

Svaki se korisnik može prijaviti u aplikaciju te nakon prijave ima mogućnosti pregleda proizvoda, dijelova, narudžbi, itd. te mogućnosti dodavanja, brisanja i uređivanja istih. Administrator može još pregledavati korisnike i uloge korisnika te dodavati, brisati i uređivati iste.

![Dijagram slučajeva korištenja](https://github.com/foivz/r18043/blob/master/Dijagrami/UseCase.png)

Proizvod ima svoje dimenzije, naziv i sliku. Svaki proizvod može biti element nekog drugog proizvoda (ili više njih) i može sadržavati, uz elementarne dijelove, druge proizvode kao elemente. Elementarni dijelovi u proizvodu imaju svoju ulogu. Na primjer, daska može imati ulogu bočnog dijela ormara. Narudžba se sastoji od stavki, tj. dijela i količine. Na njoj se nalazi i korisnik koji je kreirao narudžbu i dobavljač od kojega se naručuje. Korisnik aplikacije ima svoje korisničko ime, lozinku i ulogu (admin/stolar). 

![ERA](https://github.com/foivz/r18043/blob/master/Dijagrami/era.png)

Klase su prikazane na sljedećem dijagramu.

![Dijagram klasa](https://github.com/foivz/r18043/blob/master/Dijagrami/Dijagram%20klasa/DK.png)

## <a name="__RefHeading___Toc398_463963125"></a>2.3.Karakteristike korisnika

Dvije su glavne vrste korisnika: administrator sustava i stolar. Stolar može dodavati/uređivati/brisati proizvode, kreirati narudžbe i imati uvid u povijest narudžbi. Administrator, uz ovlasti stolara, može i dodavati/uređivati/brisati korisnike aplikacije. Administrator također može dodavati i nove vrste korisnika i pri tom im dati dozvole.

## <a name="__RefHeading___Toc400_463963125"></a>2.4.Ograničenja

Aplikacija treba raditi na Windows operiacijskom sustavu i koristiti MS SQL bazu podataka. Pošto veličine monitora nisu jednake na svim računalima, sukladno tome treba napraviti responzivan dizajn aplikacije. 
Internet veza je također jedno od ograničenja ove aplikacije.

## <a name="__RefHeading___Toc402_463963125"></a>2.5.Pretpostavke <span lang="hr-HR">i</span> <span lang="hr-HR">za</span><span lang="hr-HR">visnosti</span>

Pretpostavka je da će se aplikacija korisniti na računalima s Windows operacijskim sustavom i pristupom internetu. Na računalu treba biti instaliran .NET Framework 4.5.2 ili novija verzija.

# <a name="__RefHeading___Toc403_1023113001"></a>3.Specifikacija zahtjeva

## <a name="__RefHeading___Toc404_463963125"></a>3.1.Zahtjevi eksternog sučelja

### <a name="__RefHeading___Toc406_463963125"></a>3.1.1.Korisničko sučelje

Prilikom pokretanja aplikacije otvara se forma prijave. Sadrži dva tekstualna polja u koja korisnik redom unosi svoje korisničko ime i lozinku.

![Forma za prijavu](https://github.com/foivz/r18043/blob/master/Slike/Prijava.PNG)

Nakon uspješne prijave otvara se glavna forma. Na njoj se nalaze četiri kartice: Proizvodi, Narudžbe, Dnevnik i Korisnici.

![Glavni izbornik](https://github.com/foivz/r18043/blob/master/Slike/GlavniIzbornik.PNG)

Na kartici Proizvodi, nalaze se podkartice Dio, Element, Komponenta, Proizvod i Uloga dijela. Na podkarticama se mogu dodavati, uređivati i brisati djelovi, elementi, komponente, proizvodi i uloge dijela.

Na slici je prikazana forma za dodavanje djelova u proizvod.

![uiDodajUrediDio(Uredi)](https://github.com/foivz/r18043/blob/master/Slike/Dio.png)

Na slici je prikazana forma za dodavanje djelova u proizvod.

![uiDodajDioUProizvod](https://github.com/foivz/r18043/blob/master/Slike/DodajDioUProizvod.png)

Kartica Korisnici sadrži podkartice Korisnici i Uloge korisnika. Na podkartici Korisnici možemo dodavati, uređivati i brisati korisnike, a na podkartici Uloge korisnika možemo dodavati, uređivati i brisati uloge korisnika.

Na slici je prikazana forma kod izmjene postojećeg korisnika.

![UIKorisnik](https://github.com/foivz/r18043/blob/master/Slike/Korisnik.PNG)

Na slici je prikazana forma izmjene postojeće uloge.

![UIUlogaKorisnika](https://github.com/foivz/r18043/blob/master/Slike/UlogaKorisnika.PNG)


### <a name="__RefHeading___Toc408_463963125"></a>3.1.2.Sklopovsko sučelje

Aplikacija ne zahtjeva nikakvo dodatno sklopovlje.

### <a name="__RefHeading___Toc410_463963125"></a>3.1.3.Programsko sučelje

Aplikacija ne zahtjeva dodatan softver.

### <a name="__RefHeading___Toc412_463963125"></a>3.1.4.Komunikacijsko sučelje

Računala u sustavu (s aplikacijom) koriste istu bazu podataka. Na taj način sve promjene koje napravi jedan korisnik su vidljive i drugim korisnicima

## <a name="__RefHeading___Toc414_463963125"></a>3.2.Obilježja sustava

### <a name="__RefHeading___Toc416_463963125"></a>3.2.1.Upravljanje korisnicima

#### <a name="__RefHeading___Toc418_463963125"></a>3.2.1.1.Uvod/svrha obilježja

<span lang="hr-HR">Administrator ima potpunu kontrolu nad svim korisnicima aplilacije. Može ih dodavati, uređivati i brisati. Također može stvarati, izmjenjivati i brisati uloge korisnika te njihove dozvole unutar aplikacije.</span>

#### <a name="__RefHeading___Toc418_463963125"></a>3.2.1.2.Funkcionalni zahtjevi

##### 3.2.1.2.1.Prijava u sustav

Korisnik pokreće aplikaciju. Otvara mu se forma za prijavu u aplikaciju gdje unosi svoje korisničko ime i lozinku. Uneseno korisničko ime i lozinka se provjeravaju. Ako su korisničko ime i lozinka u našoj bazi podataka, korisnik se uspješno prijavio i šalje se na početni izbornik. Ako se korisničko ime i/ili lozinka ne nalaze u našoj bazi podataka korisniku se ispisuje poruka o neuspješnoj prijavi i vraća ga se na formu za prijavu.

![Dijagram slijeda za prijavu](https://github.com/foivz/r18043/blob/master/Dijagrami/Dijagram%20slijeda/DS_Prijava.png)

Klasa UIPrijava otvara se pri pokretanju aplikacije. Sadrži dva tekstualna polja u koja se redom unose korisničko ime i lozinka. Nakon što korisnik klikne na gumb uiAkcijaPrijaviSe, kreira se objekt klase PasswordHash preko kojega se provjeravaju podaci o korisniku te ako su ispravni, korisnički podaci se spremaju i korisniku se otvara glavni izbornik s UI elementima koji su zapisani u bazi za prijavljenu ulogu, a u suprotnom se ispisuje poruka greške. Nakon što korisnik završi s radom u aplikaciji, ponovno se otvara ova forma da bi se mogao prijaviti drugi korisnik.

![Dijagram aktivnosti za prijavu](https://github.com/foivz/r18043/blob/master/Dijagrami/Dijagram%20aktivnosti/DA_Prijava.png)

##### <a name="__RefHeading___Toc424_463963125"></a>3.2.1.2.2.Dodavanje, uređivanje i brisanje korisnika

Na formi UIKorisnici vidimo popis svih korisnika u bazi i njihove podatke. Odabirom na korisnika i pritiskom na jedan od gumbova (uiActionDodaj, uiActionUredi, uiActionObriši) možemo upravljati odabranim korisnikom. Klikom na gumb Dodaj, otvara se forma UIKorisnik u kojoj upisujemo podatke. Klikom na gumb Uredi, otvara se ista forma sa već popunitim podacima iz baze. Klikom na gumb Obriši, briše se korisnik iz baze. Nakon svake od navedenih akcija, tablica se ažurira. Korisnik ne može obrisati sam sebe iz baze.

U formi UIKorisnik moguća je izmjena postojećih korisnika (prosljeđen ID korisnika) i kreiranje novih (nije prosljeđen ID korisnika). Konstruktor prima jedan parametar, ID korisnika. Korisnik se dohvati iz baze i podaci se automatski popune za njega. Nakon promjene podataka klikom na gumb uiActionPrihvati, promjene se spremaju u bazu i forma se zatvara. U slučaju da parametar nije prosljeđen, aplikacija prepoznaje da je riječ o kreiranju novog korisnika te klikom na gumb uiActionPrihvati, novi korisnik se unosi u bazu.

![Dijagram aktivnosti za dodavanje korisnika](https://github.com/foivz/r18043/blob/master/Dijagrami/Dijagram%20aktivnosti/DA_Korisnik.png)

##### <a name="__RefHeading___Toc426_463963125"></a>3.2.1.2.3.Dodavanje, uređivanje i brisanje uloge korisnika

<span lang="hr-HR">U formi UIUlogeKorisnika korisnik ima pregled svih korisnika u bazi te mogućnost dodavanja, brisanja i ažuriranja istih. Prilikom klika na gumb uiActionDodaj ili uiActionUredi, otvara se forma UIUlogaKorisnika gdje korisnik napravi promjene. Klikom na gumb uiActionObriši,</span> <span lang="hr-HR">uloga</span> <span lang="hr-HR">se briše iz baze. Pregled</span> <span lang="hr-HR">uloga</span> <span lang="hr-HR">korisnika se ažurira nakon bilo koje promjene.</span> <span lang="hr-HR">Ne može se obrisati uloga za koju postoji korisnik u bazi.</span>

UIUlogaKorisnika služi za dodavanje ili izmjenu već postojećih uloga korisnika. Konstruktor prima jedan parametar koji označava ID uloge (default je -1; označava da korisnik nije odabrao već postojeću ulogu nego se kreira nova). U slučaju da je prenesen ID konstruktoru, automatski će se popuniti polja podacima iz baze te nakon klika na gumb uiActionPrihvati, ažurirat će se uloga u bazi. U slučaju da nije prenesen ID uloge, tada program prepoznaje da korisnik unosi novu ulogu i nakon prihvaćanja, dodaje se nova uloga u bazu.

![Dijagram aktivnosti za dodavanje uloge korisnika](https://github.com/foivz/r18043/blob/master/Dijagrami/Dijagram%20aktivnosti/DA_UlogaKorisnika.png)

### <a name="__RefHeading___Toc426_463963125"></a>3.2.2. Upravljanje proizvodima

#### <a name="__RefHeading___Toc418_463963125"></a>3.2.2.1.Uvod/svrha obilježja

Administrator ima kontrolu nad svim proizvodima, djelovima proizvoda, elementima, komponentama i ulogama djelova u proizvodu. Može ih kreirati, uređivati i brisati. Stolar ima samo mogućnost dodavanja novog proizvoda te uređivanja i brisanja postojećeg proizvoda. Stolar također može dodavati nove dijelove, te uređivati i brisati postojeće dijelove. 

#### <a name="__RefHeading___Toc418_463963125"></a>3.2.2.2.Funkcionalni zahtjevi

##### <a name="__RefHeading___Toc426_463963125"></a>3.2.2.2.1 Dodavanje proizvoda

Nakon uspješne prijave u aplikaciju korisniku se prikazuje glavni izbornik u kojem korisnik odabire karticu Proizvodi. Nakon odabira kartice Proizvodi korisniku se prikazuju podkartice kartice Proizvodi iz kojih korisnik odabire podkarticu Proizvod. Korisniku se prikazuju svi proizvodi na formi za prikaz proizvoda u tabličnom obliku koji se dohvaćaju iz baze podataka. Odabirom opcije dodavanja novog proizvoda korisniku se otvara forma za dodavanje novog proizvoda u kojoj unosi dimenzije i dodaje sliku. Slika se dodaje preko dijaloškog okvira. Ukoliko korisnik želi dodati sliku, odabire slike, a aplikacija dohvaća i sprema destinaciju čitanja slike te kreira destinaciju spremanja slike. Ako korisnik ne želi dodati sliku, dijaloški se okvir zatvara i korisnika šalje da unese naziv i dimenzije proizvoda. Aplikacija provjerava korisnički unos te ukoliko je kriv, obavještava korisnika o greškama unosa. Ako je unos točan korisniku se otvara froma u kojoj dodaje djelove u novo kreirani proizvod. 
Prvo se odabire uloga koju će taj dio imati u proizvodu. Uloga se odabire preko forme za odabir uloge iz koje korisnik odabire željenu ulogu. Nakon odabira uloge korisnik odabire da li želi kreirati novi dio ili želi koristiti već postojeći. Ukoliko odabere da želi kreirati novi dio, otključava se dio forme na kojem se nalaze polja sa atributima djela. Polja se popunjuju prijedlozima dimenzija djela izračunate prema ulozi koji taj dio ima u proizvodu. Ako korisnik pak želi odabrati već postojeći dio, otključava mu se dio forme u kojem može odabrati postojeći dio preko forme za odabir djelova. Kada se unesu sve vrijednosti, dio se dodaje u proizvod pritiskom tipke Dodaj. Kada korisnik doda sve djelove, pritiskom na tipku Dalje, može dodati elemente u proizvod.
 Element se dodaje odabirom elementa iz forme za odabir elemenata. Unosi se količina vrijednosti tog elementa u proizvodu i pritiskom na tipku Dodaj, element se dodaje u proizvod. Pritiskom tipke spremi, sprema se unos a korisnika se vraća na podkarticu Proizvod za ažuriranim pregledom proizvoda.

![Dijagram aktivnosti - Dodaj proizvod](https://github.com/foivz/r18043/blob/master/Dijagrami/Dijagram%20aktivnosti/Dodaj%20proizvod%20novo.jpg)

![Dijagram slijeda - Dodavanje proizvoda](https://github.com/foivz/r18043/blob/master/Dijagrami/Dijagram%20slijeda/Dodavanje%20novog%20proizvoda_novi.jpg)

##### <a name="__RefHeading___Toc426_463963125"></a>3.2.2.2.2 Uređivanje proizvoda

Nakon uspješne prijave u aplikaciju korisniku se prikazuje glavni izbornik u kojem korisnik odabire karticu Proizvodi. Nakon odabira kartice Proizvodi korisniku se prikazuju podkartice kartice Proizvodi iz kojih korisnik odabire podkarticu Proizvod. Korisniku se prikazuju svi proizvodi na formi za prikaz proizvoda u tabličnom obliku koji se dohvaćaju iz baze podataka. Ukoliko korisnik želi obrisati neki proizvod, najprije mora označiti proizvod koji želi obrisati i zatim kliknuti na gumb Obriši. Prikazat će mu se poruka koja ga pita da li zaista želi obrisati označeni proizvod i ukoliko je odgovor da, proizvod se briše, a ako je odgovor ne, korisnika se vraća na podkarticu Proizvod. 
Ukoliko korisnik želi urediti proizvod, najprije taj proizvod treba označiti i zatim kliknuti na gumb Uredi. Otvara mu se forma na kojoj može vidjeti sve djelove koje proizvod sadrži. Za brisanje djela iz proizvoda taj je dio potrebno označiti i britisnuti na gumb briši. Korisniku se ispisuje poruka da li je siguran da želi obrisati taj dio iz proizvoda. Ako je odgovor da, dio se briše iz proizvoda, a ako je odgovor ne korisnika se vraća na formu za uređivanje proizvoda. 
Ukoliko korisnik želi dodati dio u proizvod prvo mora odabrati ulogu koju će taj dio imati u proizvodu. Uloga se odabire preko forme za odabir uloge iz koje korisnik odabire željenu ulogu. Nakon odabira uloge korisnik odabire da li želi kreirati novi dio ili želi koristiti već postojeći. Ukoliko odabere da želi kreirati novi dio, otključava se dio forme na kojem se nalaze polja sa atributima djela. Polja se popunjuju prijedlozima dimenzija djela izračunate prema ulozi koji taj dio ima u proizvodu. Ako korisnik pak želi odabrati već postojeći dio, otključava mu se dio forme u kojem može odabrati postojeći dio preko forme za odabir djelova. Kada se unesu sve vrijednosti, dio se dodaje u proizvod pritiskom tipke Dodaj. Kada korisnik doda sve djelove, pritiskom na tipku Dalje, može dodati i brisati elemente u/iz proizvod/a.
Element se dodaje odabirom elementa iz forme za odabir elemenata. Unosi se količina vrijednosti tog elementa u proizvodu i pritiskom na tipku Dodaj, element se dodaje u proizvod. Element se biše odabirom elementa koji se želi obrisati i pritiskom na gubm Obriši. Korisniku se ispisuje poruka koja ga pita da li stvarno želi izbrisati element iz proizvoda. Ako je odgovor da element se briše, a ako je odgovor ne, element ostaje u proizvodu. Pritiskom tipke spremi, sprema se unos a korisnika se vraća na podkarticu Proizvod za ažuriranim pregledom proizvoda.

![Dijagram aktivnosti - Uredi proizvod](https://github.com/foivz/r18043/blob/master/Dijagrami/Dijagram%20aktivnosti/Uredi%20proizvod.jpg)
