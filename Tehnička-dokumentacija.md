# 5. Specifikacija korisničkih zahtjeva

## 5.1. Uvod

[Emanuel Valec]

### 5.1.1. Svrha

Svrha ovog dokumenta je pružiti jasno definiranu specifikaciju zahtjeva za softversko rješenje namijenjeno upravljanju sportskim klubom. Dokument je namijenjen svim sudionicima projekta, uključujući tim za razvoj, naručitelja te korisnike sustava (administratore, trenere i članove kluba). Njegov cilj je osigurati razumijevanje svih funkcionalnosti i ograničenja sustava kako bi se olakšala implementacija, testiranje i korištenje rješenja. Dokument služi kao temelj za dizajn, razvoj i testiranje aplikacije.

### 5.1.2. Opseg

Ova aplikacija pod nazivom "MyClub" (naziv koji će se koristiti u ostatku dokumenta) pokriva domenu upravljanja sportskim klubovima i omogućuje lakšu organizaciju, komunikaciju i praćenje sportskih aktivnosti unutar kluba. Olakšava rad sportskim trenerima, sportašima, kao i upravi kluba kroz digitalizaciju administrativnih zadataka, poput vođenja termina treninga, statistika momčadi, evidencije dolazaka i praćenja članarina.

Sportski klubovi često imaju problema s učinkovitim upravljanjem rasporedima treninga, komunikacijom između trenera i sportaša, vođenjem evidencije dolazaka, članarina i financijskih izvještaja. Ručno vođenje ovih zadataka može biti dugotrajno i sklono greškama, a često nedostaje i centralizirani sustav koji omogućuje svim korisnicima (sportašima, trenerima, upravi) jednostavan pregled i upravljanje ključnim informacijama u realnom vremenu kao MyClub.

### 5.1.3. Definicije, akronimi, skraćenice

* MyCLub - naziv softverskog rješenja
* GDPR - General Data Protection Regulation

### 5.1.4. Reference

Smjernice za izradu dokumentacije na kolegiju Razvoj programskih proizvoda [Online]. Dostupno:
https://elf.foi.hr/pluginfile.php/195419/mod_resource/content/2/Smjernice%20za%20izradu%20dokumentacije.pdf

### 5.1.5. Struktura dokumenta
[Dominik Černjević]
U poglavlju 5.2 je opisan kontekst i perspektiva našeg softverskog rješenja.
U poglavlju 5.3 je naveden popis funkcionalnih zahtjeva.
U poglavlju 5.4 je naveden popis nefunkcionalnih zahtjeva.
U poglavlju 6. se nalazi dizajn softverskog sustava.

## 5.2. Općeniti opis

[Emanuel Valec]

### 5.2.1. Perspektiva proizvoda

Softversko rješenje za upravljanje sportskim klubom je u potpunosti neovisno i samostalno. Implementira se kao novi sustav ili sustav koji zamjenjuje stari sustav koji je klub koristio. Glavna svrha je digitalizacija procesa poput upravljanja članovima, treninzima, događajima i financijama, čime zamjenjuje tradicionalne metode vođenja evidencija.

Osnovna tehnologija uključuje relacijsku bazu podataka za pohranu podataka i web servise za slanje obavijesti (npr. SMTP). Softver će se koristiti na Microsoft Windows operacijskom sustavu.

### 5.2.2. Funkcije proizvoda

Glavne funkcije softverskog rješenja:

* Registracija i prijava korisnika
* Upravljanje korisničkim profilima (prikaz i ažuriranje podataka)
* Upravljanje terminima treninga (pregled, zakazivanje, odgađanje)
* Pregled i potvrda dolazaka na treninge (potvrđivanje ili otkazivanje dolaska)
* Evidencija dolazaka (vođenje evidencije i izrada izvještaja o prisutnosti)
* Evidencija članarina i plaćanja
* Upravljanje službenim utakmicama (pregled, zakazivanje, odgađanje)
* Izrada izvještaja za utakmice (evidencija rezultata, performansa igrača, broj kartona)
* Ocjenjivanje sportaša i praćenje napretka

### 5.2.3. Karakteristike korisnika

Softversko rješenje namijenjeno je različitim grupama korisnika s različitim ulogama unutar sportskog kluba:

* Administratori

  * Glavne odgovornosti: Upravljanje podacima o trenerima, članarinama i financijama kluba.
  * Razina tehničke pismenosti: Srednja do visoka.
  * Učestalost korištenja: Redovito.

* Treneri

  * Glavne odgovornosti: Organizacija i praćenje treninga, evidencija dolazaka, praćenje rezultata i ocjenjivanje sportaša.
  * Razina tehničke pismenosti: Osnovna do srednja.
  * Učestalost korištenja: Redovito tijekom treninga i natjecanja.

* Sportaši

  * Glavne odgovornosti: Pregled osobnih podataka, potvrda dolazaka na treninge, pregled ocjena i rezultata.
  * Razina tehničke pismenosti: Osnovna
  * Učestalost korištenja: Povremeno, ovisno o rasporedu treninga i događanja.

### 5.2.4. Ograničenja

* Zakonske i korporativne regulative: Poštivanje zakonskih zahtjeva za zaštitu osobnih podataka (npr. GDPR), potreba za vođenjem financijske dokumentacije na način propisan zakonom (evidencija članarina, plaćanja i sl.) te eventualne interne politike kluba u pogledu sigurnosti, upravljanja identitetima, prava pristupa i pohrane podataka.

* Hardverska i tehnološka ograničenja: Ograničenja performansi i dostupnosti infrastrukture (npr. serverski kapacitet, brzina internetske veze) i  mogućnost potrebe za podrškom zastarjelih sustava ili ograničenih uređaja (sporiji procesori, manje memorije, ograničena povezivost).

* Integracija s drugim sustavima: Integracija s postojećim internim sustavima kluba, koji mogu biti zastarjeli, slabo dokumentirani ili teško prilagodljivi, te ovisnost o vanjskim servisima (npr. za slanje e-maila ili online plaćanja) čije promjene u API-ju ili dostupnosti mogu utjecati na rad aplikacije.


### 5.2.5. Pretpostavke i ovisnosti

Ne očekujemo značajne zakonske promjene koje bi zahtijevale drukčije vođenje članarina, sportskih rezultata ili osobnih podataka, niti se predviđa da će postojeća e-mail komunikacija i korišteni API-ji (npr. za slanje obavijesti putem e-maila) uskoro prestati funkcionirati ili se bitno mijenjati. Također, pretpostavlja se da će uobičajeni operacijski sustavi, preglednici i uređaji nastaviti raditi bez potrebe za posebnim prilagodbama. Ipak, ako bi došlo do promjena u zakonskoj regulativi (npr. novi GDPR zahtjevi), ako bi klub u budućnosti želio integraciju s dodatnim sustavima (npr. online plaćanja) ili ako bi se ukazala potreba za novim modulima i proširenjima (poput prijenosa utakmica uživo ili napredne analitike treninga), to bi moglo dovesti do potrebe za prilagodbama postojećih zahtjeva i funkcionalnosti aplikacije.

### 5.2.6. Ostalo

Nema potrebe

## 5.3. Funkcionalni zahtjevi

F01| Registracija / Prijava
-|-
Zahtjev | Sustav će omogućiti registraciju i prijavu korisnika uz unos e-mail adrese, lozinke i kratkog opisa korisnika. Klub će odlučiti o primitku ili odbijanju upisa, a primljeni korisnici će se prijavljivati pomoću e-mail adrese i lozinke.
Obrazloženje| Registracija je potrebna kako bi samo ovlašteni korisnici mogli pristupiti sustavu te podacima, a klub može kontrolirati tko je primljen u aplikaciju.
Način provjere| Kod registracije korisnik ispunjava podatke te šalje zahtjev za registraciju. Nakon što je zahtjev odobren, korisnik se prijavljuje pomoću odabrane e-mail adrese i lozinke.
Prioritet [1-5] | 1
Izvor / Porijeklo| Specifikacija projekta, Fran Kundih

F02| Unos i uređivanje profila sportaša i trenera
-|-
Zahtjev | Sustav će omogućiti autoriziranim korisnicima izmjenu svojeg profila, odnosno mijenjanje svoje slike, adrese elektroničke pošte i lozinke s kojom se prijavljuju u sustav. Osim toga biti će im prikazan popis svojih zadnjih 10 prijava u sustav. 
Obrazloženje| Korisnici moraju imati mogućnost ažuriranja navedenih podataka u slučaju da više ne žele koristiti navedenu adresu elektroničke pošte i lozinku kao i profilnu sliku, a popis zadnjih 10 prijava im omogućuje da raspoznaju prijave koje nisu njihove te da onda poduzmu konkretne radnje zaštite korisničkog računa.
Način provjere| Kod izmjene lozinke ukoliko ispunjava tražene uvjete korisnik dobiva potvrdu izmjene lozinke na svoj e-mail, te kod sljedeće prijave se može prijaviti s novom lozinkom, dok ako unese staru sustav obavijesti korisnika da nije valjana lozinka. Isto vrijedi i za izmjenu adrese elektroničke pošte - dobije e-mail i mora potvrditi izmjenu. Popis zadnih 10 prijava se ažurira svakom novom prijavom, ako je nova obavljena nova prijava korisnik ju vidi na popisu.
Prioritet [1-5] | 2
Izvor / Porijeklo| Specifikacija projekta, Dominik Černjević


F03| Upravljanje terminima treninga
-|-
Zahtjev | Sustav će omogućiti autoriziranim korisnicima (trenerima) pregled, dodavanje, brisanje i odgodu postojećih treninga.
Obrazloženje| Treneri moraju imati navedene mogućnosti kako bi korisnici imali ažuran raspored u svakom trenutku. 
Način provjere| Nakon uspješno unesenog treninga u sustav, novi trening se pojavljuje u rasporedu. Svim korisnicima se šalje obavijest o novom treningu na mail. Isti vrijedi i za brisanje, nakon uspješnog brisanja treninga, isti se briše iz rasporeda i svim korisnicima se šalje mail o obrisanom treningu.
Prioritet [1-5] | 2
Izvor / Porijeklo| Specifikacija projekta, Emanuel Valec

F04| Pregled treninga, utakmica i potvrda dolaska
-|-
Zahtjev | Sustav će omogućiti autoriziranim korisnicima pregled svih prošlih i nadolazećih treninga i utakmica. Osim toga, sustav će omogućiti korisnicima da potvrde svoj dolazak ili nedolazak na trening i utakmicu.
Obrazloženje| Korisnici moraju imati uvid u nadolazeće treninge i utakmice kako bi mogli isplanirati vrijeme i doći na trening ili utakmicu. Također, korisnici moraju definirati da li dolaze tako da treneri znaju kojim će brojem igrača raspolagati na treningu te se tako prilagoditi za kreiranje vježbi na treningu i da znaju koje igrače imaju na raspolaganju na utakmici da bi mogli sastaviti kadar.
Način provjere| Pod nadolazećim treninzima trening će biti prikazan ukoliko je isti zakazan, a pod prošlim treninzima biti će prikazani oni koji su bili zakazani za datume u prošlosti. Ukoliko postoji trening koji se tek treba odraditi, korisnik će moći staviti da li dolazi ili ne dolazi na trening. Isto vrijedi i za utakmice.
Prioritet [1-5] | 5
Izvor / Porijeklo| Specifikacija projekta, Dominik Černjević

F05| Evidencija dolazaka
-|-
Zahtjev | Sustav će omogućiti autoriziranim korisnicima (trenerima) da vode evidenciju dolaska te će korisnici moći pregledati svoje dolaske. Osim toga, treneri će moći izraditi izvještaje o redovitosti članova.
Obrazloženje| Kada korisnici dođu na trening moraju evidentirati svoj dolazak. Na svojem profilu, svaki korisnik će moći pregledati svoje evidencije. Trener će moći izraditi izvještaj o redovitosti članova na kojem će biti popis svih članova i zabilježene evidencije.
Način provjere| Nakon uspješne evidencije dolaska, na korisnikovom profilu se pojavljuje nova evidencija s današnjim datumom. Kada trener pritisne na gumb za izradu izvještaja, generira se novi izvještaj.  
Prioritet [1-5] | 3
Izvor / Porijeklo| Specifikacija projekta, Emanuel Valec

F06| Evidencija članarina i plaćanja
-|-
Zahtjev | Sustav će omogućiti klubu vođenje evidencije o plaćenim i neplaćenim članarinama te ostalim troškovima.
Obrazloženje| Klub će imati pristup evidenciji članarina koja je potrebna za učinkovito praćenje i upravljanje financijama kluba
Način provjere| Klub šalje uplatnicu svojim sportašima, te nakon što korisnici naprave uplatu, klub ima evidenciju tko je napravio uplatu za članarinu a tko nije
Prioritet [1-5] | 3
Izvor / Porijeklo| Specifikacija projekta, Fran Kundih

F07| Upravljanje utakmicama
-|-
Zahtjev | Sustav će omogućiti autoriziranim korisnicima (trenerima) pregled, zakazivanje i odgodu utakmica kao i dodavanje događaja na utakmicama.
Obrazloženje| Treneri vode momčad te oni uređuju termine utakmica i trenerova dužnost je unos utakmica u sustav. Moraju imati mogućnost uvida u zakazane utakmice da znaju dalje planirati. Ukoliko je pre malo igrača ili je trener spriječen mora mu biti omogućeno da može odgoditi utakmicu. Sportašima će se automatski slati e-mail ukoliko trener zakaže ili odgodi utakmicu da bi bili pravovremeno informirani. Također, trener će upisivati informacije sa utakmice (broj golova, kartone i napomenu).
Način provjere| Ako trener zakaže ili odgodi utakmicu, promjena će biti zabilježena u sustavu, a korisnici će dobiti obavijest putem e-maila. Nakon odgode, status utakmice će biti vidljiv kao "odgođeno". Sportaši će moći pregledati sve nadolazeće i odgođene utakmice. Nakon što trener doda podatke o događajima, ažurira se pogled detalja sa utakmice svim korisnicima.
Prioritet [1-5] | 5
Izvor / Porijeklo| Specifikacija projekta, Dominik Černjević

F08| Izrada izvještaja utakmice
-|-
Zahtjev | Sustav će omogućiti autoriziranim korisnicima (trenerima) evidenciju svih bitnih informacija sa utakmice koje su potrebne za daljnje odluke i moći će izraditi izvještaj s evidentiranim informacijama. 
Obrazloženje| Trenerima su potrebne informacije sa utakmice (npr. rezultat, performanse igrača. i sl.) za daljnje odluke i analize. Kako bi imali sve na jednom mjestu moći će si po potrebi izraditi izvještaj.  
Način provjere| Na izvještaju su prikazane sve željene informacije i statistika. 
Prioritet [1-5] | 3
Izvor / Porijeklo| Specifikacija projekta, Emanuel Valec

F09| Ocjenjivanje sportaša
-|-
Zahtjev | Sustav će omogućiti trenerima da tjedno ocjenjuju sportaše unosom brojčane ocjene i opcionalnog opisa. Sportaši će moći pregledati svoje dosadašnje ocjene i komentare trenera.
Obrazloženje| Ocjenjivanje sportaša omogućuje trenerima praćenje napretka članova tima te pružanje povratnih informacija koje potiču daljnji razvoj sportaša.
Način provjere| Trener unosi brojčanu vrijednost ocjene i komentar sportašu, zatim sportaš provjerava ukoliko se povratna informacija ispravno prikazala.
Prioritet [1-5] | 3
Izvor / Porijeklo| Specifikacija projekta, Fran Kundih



## 5.4. Nefunkcionalni zahtjevi

[Dominik Černjević]

### 5.4.1. Izgled softvera
****NZ-1**** - Sustav će omogućiti interakciju s korisnikom preko intuitivnog i responzivnog grafičkog sučelja, prilagođenog za različite veličine ekrana i rezolucije.

****NZ-2**** - Sustav će omogućiti izmjenu između svijetlog i tamnog načina rada boja, pri čemu će korisnik moći odabrati željeni način rada kroz postavke aplikacije, a preferencije će se spremiti za buduće korištenje.

****NZ-3**** - Sustav će pratiti korporativan stil sučelja, koristeći definiranu paletu boja, tipografiju i dizajnerske smjernice organizacije kako bi osigurao vizualni identitet usklađen s brendom.

### 5.4.2. Upotrebljivost softvera
****NZ-4**** - Sustav će imati provjere nad korisničkim unosom, uključujući validaciju obaveznih polja, ograničenja znakova, format podataka (npr. e-mail adrese, brojevi telefona) te sprječavanje SQL injekcija i drugih sigurnosnih prijetnji.

### 5.4.3. Performanse softvera
****NZ-5**** - Sustav će biti dostupan 24/7 tijekom cijele godine, uz maksimalno dopušteno vrijeme nedostupnosti od 0,1% godišnje (maksimalno 8,76 sati nedostupnosti godišnje).

****NZ-6**** - Sustav će moći koristiti najmanje 2 korisnika istovremeno bez značajnog pada performansi

### 5.4.4. Izvođenje softvera i okruženje
****NZ-7**** - Sustav će raditi na računalima s instaliranim Windows 10 i Windows 11 operacijskim sustavom, uz minimalne hardverske zahtjeve:

* Procesor: Intel i5 (ili ekvivalentni AMD)
* RAM: 8 GB
* Diskovni prostor: 500 MB slobodnog prostora
* Internetska veza za sinkronizaciju podataka

### 5.4.5. Sigurnost i privatnost
****NZ-8**** - Sustav mora imati integriranu zaštitu od vanjskih napada na podatke, uključujući enkripciju podataka u prijenosu (TLS 1.2 ili noviji), zaštitu od DDoS napada te sigurnosne revizije svakih 6 mjeseci.

****NZ-9**** - Sustav će baratati podatcima korisnika u skladu s odredbama GDPR-a, uključujući enkripciju osjetljivih podataka, pravo korisnika na pristup i brisanje podataka te zapisivanje pristupa osobnim podacima.

****NZ-10**** - Sustav će zabraniti međusobni pregled zahtjeva između korisnika implementacijom role-based access control (RBAC), čime će svaki korisnik moći pristupiti isključivo svojim podacima i zahtjevima.


# 6. Dizajn softverskog sustava

## 6.1. FZ-01 | Prijava i registracija
[Fran Kundih]
### 6.1.1. Detaljna specifikacija dizajna prijave i registracije

| **Naziv**                       | **Opis** |
|----------------------------------|----------|
| **Kratki opis**                 | Korisnici aplikacije moraju se prvo registrirati kako bi stekli pristup aplikaciji. Registracija zahtijeva unos osobnih podataka (ime, prezime, e-mail adresa, lozinka). Klub tada odlučuje hoće li prihvatiti korisnički zahtjev ili ga odbiti. Nakon prihvaćanja, korisnici mogu pristupiti sustavu prijavom putem svojih podataka. |
| **Sudionici**                   | 1. Korisnik - osoba koja se registrira ili koristi registraciju<br>2. Admin - odobrava ili odbija zahtjev za registraciju |
| **Okidač**                      | Okidač za ovaj proces je kada korisnik unese svoje podatke u sustav i pritisne dugme za prijavu ili registraciju, gdje sustav zatim šalje zahtjev za odobrenje klubu. |
| **Preduvjet**                   | * Korisnik mora imati pristup aplikaciji<br>* Korisnik mora unijeti valjane podatke |
| **Stanje nakon uspješnog izvršenja** | 1. Ako je korisnik uspješno registriran i admin odobri njegov zahtjev, korisnik se pohranjuje u bazu podataka.<br>2. Status korisnika postaje "Prihvaćen".<br>3. Korisnik može koristiti e-mail adresu i lozinku za prijavu u sustav.<br>4. Admin ima pristup listi svih prihvaćenih korisnika. |
| **Iznimke**                    | 1. Korisnički podaci su već u bazi<br>2. Nevažeći podaci<br>3. Korisnik je odbijen od strane kluba |
| **Stanje sustava nakon pojave iznimke** | 1. Korisnički podaci su već u bazi - Sustav ne pohranjuje podatke te obavještava korisnika o problemu.<br>2. Nevažeći podaci - Sustav ne pohranjuje podatke te obavještava korisnika o problemu.<br>3. Korisnik je odbijen od strane kluba - Sustav ne pohranjuje podatke te obavještava korisnika kako je njegov zahtjev odbijen. |
| **Standardni proces**           | 1. Korisnik unosi svoje podatke u obrazac za registraciju (ime, prezime, e-mail, lozinka).<br>2. Korisnik šalje zahtjev za registraciju.<br>3. Sustav šalje zahtjev za odobrenje klubu.<br>4. Klub pregleda zahtjev i odobrava ili odbija korisnika.<br>5. Ako je zahtjev odobren, korisnik je pohranjen u bazu podataka i može se prijaviti. |
| **Alternativni proces**         | 5. Ako je zahtjev odbijen, korisniku je poslana obavijest o odbijenoj registraciji. |


### 6.1.2. Dijagram aktivnosti
#### Registracija
![act_registration](https://github.com/user-attachments/assets/7c7ff5db-0812-4587-a645-1d4e76a069b2)
#### Prijava
![act_login](https://github.com/user-attachments/assets/227c60df-f39a-4a63-9b69-c7e5a6602ca1)

### 6.1.3. Dijagram klasa
![Klasa_F01](https://github.com/user-attachments/assets/554243c3-8559-498c-b340-8a6b95e53a64)

### 6.1.4. Dijagram podataka
![Podataka_F01](https://github.com/user-attachments/assets/05003dce-6307-4c00-bc1b-11103def91bd)


## 6.2. FZ-02 | Unos i uređivanje profila sportaša i trenera

### 6.2.1. Detaljna specifikacija unosa i uređivanja profila sportaša i trenera

Naziv | Opis
-|-
Kratki opis | Korisnici mogu izmijeniti svoj profil promjenom profilne slike, izmjenom adrese elektroničke pošte i lozinke.
Sudionici | Korisnik
Okidač | Korisnik traži izmjenu profila
Preduvjet | Korisnik je prijavljen u aplikaciju
Stanje nakon uspješnog izvršenja | Profil je uspješno izmijenjen te se vide promjene na zaslonu
Iznimke | Unesena je nevaljana adresa elektroničke pošte ili lozinke
Stanje sustava nakon pojave iznimke | Aplikacija javi grešku te zahtjeva ispravak krivo unesene adrese ili lozinke
Standardni proces | (1) Korisnik pristupa formi za izmjenu profila <br> (2) Aplikacija prikazuje formu s pripadajućim poljima za upis. <br> (3) Korisnik ubacuje sliku u pripadajuće polje (4) Korisnik traži spremanje promjene <br> (5) Sustav pohranjuje promjene <br> (6) Aplikacija potvrđuje uspješno spremanje
Alternativni proces | A <br> (1-2) Kao i standardni proces <br> (3) Korisnik upisuje novu adresu elektroničke pošte <br> (4) Kao i standardni proces <br> (5) Sustav šalje potvrdni e-mail na novu adresu korisnik <br> (6) Korisnik prihvaća promjenu <br> (7) Sustav pohranjuje promjene <br> (8) Aplikacija potvrđuje uspješno spremanje <br> B <br> (1-2) Kao i standardni proces <br> (3) Korisnik mijenja lozinku <br> (4-6) <br> C <br> (1-2) Kao i standardni proces <br> (3) Korisnik upisuje nevaljanu adresu elektroničke pošte <br> (4) Kao i standardni proces <br> (5) Aplikacija prikazuje poruku greške te zahtjeva ispravak <br> D <br> (1-2) Kao i standardni proces <br> (3) Korisnik upisuje lozinku u nedopuštenom formatu <br> (5) Aplikacija prikazuje poruku greške te zahtjeva ispravak


### 6.2.2. Dijagram slijeda
![f02_slijeda](https://github.com/user-attachments/assets/2b277c76-9672-4ee6-8419-e703ce410e21)


### 6.2.3. Dijagram aktivnosti
![f02_aktivnosti](https://github.com/user-attachments/assets/18259a92-9bb8-4fd6-9553-6e1d87d4459b)

### 6.2.4. Dijagram klasa
![f02_klasa](https://github.com/user-attachments/assets/382773bb-0d13-4eb7-980f-990fe92b20e5)

### 6.2.5. Dijagram podataka
![f02_podataka](https://github.com/user-attachments/assets/fbae8677-3e9a-4971-b58e-14568b9b91c0)


### 6.2.6 Skice zaslona
![f02_profil](https://github.com/user-attachments/assets/87d34d9e-6e3c-4b50-83bf-3f865c50f77e)

![f02_izmjena_profila](https://github.com/user-attachments/assets/7bf356ec-50c7-4ea7-a31d-4ac7ed8a472c)



## 6.3. FZ-03 | Upravljanje terminima treninga
### 6.3.1. Detaljna specifikacija upravljanja terminima treninga

Naziv | Opis
-|-
Kratki opis | Treneri mogu pregledati sve aktivne termine treninga, dodavati, brisati i mijenjati iste.
Sudionici | Autorizirani korisnik (trener)
Okidač | Trener otvara formu rasporeda treninga.
Preduvjet | Trener je prijavljen u aplikaciju.
Stanje nakon uspješnog izvršenja | Otvorena forma s prikazom rasporeda, ukoliko je nakon toga mijenjao raspored, prikazuje mu se ažuriran raspored.
Iznimke | Kod dodavanja ili promjene treninga nisu uneseni svi podaci ili je unesen datum iz prošlosti.
Stanje sustava nakon pojave iznimke | Aplikacija javlja grešku i zahtijeva ispravan unos podataka.
Standardni proces | **Dodavanje:** <br> (1) Trener otvara formu rasporeda treninga. <br> (2) Trener pritišće na gumb "Dodaj". <br> (3) Trener popunjava formu s potrebnim podacima. (4) Trener pritišće gumb za spremanje. <br> (5) Sustav pohranjuje promjene <br> (6) U rasporedu je vidljiv dodani termin treninga. <br> **Mijenjanje:** <br> (1) Trener otvara formu rasporeda treninga. <br> (2) Trener odabire željeni termin u rasporedu. <br> (3) Trener pritišće na gumb "Izmjeni". <br> (4) Trener mijenja željene podatke u formi. <br> (5) Trener pritišće gumb za spremanje. <br> (6) Sustav pohranjuje promjene <br> (7) U rasporedu su vidljive promjene termina. <br> **Brisanje:** <br> (1) Trener otvara formu rasporeda treninga. <br> (3) Trener odabire željeni termin u rasporedu. <br> (3) Trener pritišće na gumb "Dodaj". <br> (4) Otvara se dijaloški okvir: "Jeste li sigurni da želite obrisati?". <br> (5) Trener potvrđuje brisanje. <br> (6) Sustav briše termin iz rasporeda. <br> (7) U rasporedu više nije vidljiv obrisani termin.
Alternativni proces | **Dodavanje:** <br> (1-2) Kao i standardni proces <br> (3) Korisnik ne unosi sve podatke ili unosi datum iz prošlosti. <br> (4) Kao i standardni proces <br> (5) Sustav javlja poruku o grešci. <br> **Mijenjanje:** <br> (1-2) Kao i standardni proces <br> (3) Korisnik briše i ostavlja prazna polja ili mijenja datum u datum iz prošlosti. <br> (4) Kao i standardni proces <br> (5) Sustav javlja poruku o grešci.

### 6.3.2. Dijagram podataka

![DijagramPodatakaF03 drawio](https://github.com/user-attachments/assets/9c7951b1-84f5-4335-bc47-19e8e8d4c84d)

### 6.3.3. Dijagram klasa

![DijagramKlase-FZ3 drawio](https://github.com/user-attachments/assets/7ea04d5c-5fe4-41b0-8d1c-d61d57704890)

### 6.3.4. Dijagram aktivnosti za dodavanje treninga

![FZ3-dodavanje-dij-akt](https://github.com/user-attachments/assets/f838c413-7bcf-466e-abfd-def0326ba955)

### 6.3.5. Dijagram aktivnosti za brisanje treninga

![FZ3-brisanje-aktivnost](https://github.com/user-attachments/assets/c99c0aeb-000c-4b12-b36e-01e50a32cceb)

### 6.3.6. Slika zaslona "Raspored treninga"

![image](https://github.com/user-attachments/assets/3feebcc3-ea77-4b2c-86ef-2c965050cc59)

### 6.3.7. Slika zaslona "Dodavanje treninga"

![image](https://github.com/user-attachments/assets/0b7c2e2d-ede5-46d1-9282-01bfad4b7353)

## 6.4. FZ-04 | Pregled treninga, utakmica i potvrda dolaska

### 6.4.1. Detaljna specifikacija pregleda treninga, utakmica i potvrda dolazaka

Naziv | Opis
-|-
Kratki opis | Sustav omogućuje autoriziranim korisnicima pregled prošlih i nadolazećih treninga i utakmica te potvrdu dolaska ili nedolaska na iste
Sudionici | Korisnik
Okidač | Korisnik pristupi formi za pregled treninga i utakmica ili potvrde dolaska
Iznimke | (1) Nema zakazanih treninga ili utakmica. <br> (2) Korisnik pokuša potvrditi dolazak nakon isteka vremena za prijavu.
Stanje sustava nakon pojave iznimke | (1) Korisnik vidi poruku da nema dostupnih treninga ili utakmica. <br> (2) Sustav prikazuje poruku da je rok za potvrdu dolaska istekao.
Standardni proces | (1) Korisnik pristupa formi za treninge i utakmice. <br> (2) Sustav prikazuje popis prošlih i nadolazećih treninga/utakmica. <br> (3) Korisnik odabire nadolazeći trening ili utakmicu. <br> (4) Sustav omogućuje korisniku da potvrdi dolazak ili nedolazak. <br> (5) Korisnik unosi svoju potvrdu i šalje zahtjev. <br> (6) Sustav sprema potvrdu i prikazuje uspješnu poruku. <br>
Alternativni proces | A <br> (1-3) Kao i standardni proces. <br> (4) Korisnik pokušava potvrditi dolazak nakon isteka vremena za prijavu. <br> (5) Sustav prikazuje poruku o isteku roka za prijavu. <br> B <br> (1-3) Kao i standardni proces. <br> (4) Sustav ne uspijeva pohraniti potvrdu dolaska zbog tehničke greške. <br> (5) Sustav prikazuje poruku greške i omogućava ponovno pokušavanje. <br>

### 6.4.2. Dijagram slijeda
![f04_slijeda](https://github.com/user-attachments/assets/6cf07031-30f6-4e62-b5ef-32f5abdb98b1)

### 6.4.3. Dijagram aktivnosti
![f04_aktivnosti](https://github.com/user-attachments/assets/f950bbee-1748-48b4-b829-7066b92363fb)

### 6.4.4. Dijagram klasa
![f04_klasa](https://github.com/user-attachments/assets/f9ef0fa0-af05-4450-9ed9-4c957e3cbe66)


### 6.4.5. Dijagram podataka
![f04_podataka](https://github.com/user-attachments/assets/b9457dbf-3e1b-4d35-9236-8ef36809bbdc)

### 6.4.6 Skice zaslona
![f04_termini](https://github.com/user-attachments/assets/bfb509c6-699e-40f8-874f-3d9c2584e45e)

![f04_evidentiranje_dolaska](https://github.com/user-attachments/assets/b7feb291-400e-472e-866a-9ecc11a5529d)




## 6.5. FZ-05 | Evidencija dolazaka
### 6.5.1. Detaljna specifikacija evidencije dolazaka

Naziv | Opis
-|-
Kratki opis | Treneri će moći voditi evidenciju dolaska te će korisnici moći pregledati svoje dolaske. Osim toga, treneri će moći izraditi izvještaje o redovitosti članova.
Sudionici | Trener, sportaš
Okidač | Otvorena lista evidencije za sportaše
Preduvjet | Korisnik je prijavljen u aplikaciju.
Stanje nakon uspješnog izvršenja | Sve evidencije su unesene u sustav.
Iznimke | Nije primjenjivo.
Stanje sustava nakon pojave iznimke | Nije primjenjivo.
Standardni proces | **Trener:** <br> (1) Trener otvara listu evidencije sportaša. <br> (2) Trener ispunjava check box s dvije mogućnosti (prisutan, odsutan) za svakog sportaša. <br> (3) Trener pritišće gumb za spremanje. (4) Sustav pohranjuje promjene. <br> (5) Sustav pohranjuje promjene <br> (6) U popisu evidencije je dodana nova evidencija za svakog sportaša. <br> **Sportaš:** <br> (1) Sportaš pritišće na povijest evidencija (2) Sustav otvara povijest evidencija. <br> **Izrada izvještaja:** <br> (1) Trener otvara listu evidencije sportaša. <br> (2) Trener pritišće gumb za izradu izvještaja <br> (3) Sustav generira izvještaj. <br> 
Alternativni proces | Nije primjenjivo.

### 6.5.2. Dijagram podataka

![DijagramPodatakaF05 drawio](https://github.com/user-attachments/assets/72ecca3f-53ad-4ca6-876d-4ee07b91e1b3)

### 6.5.3. Dijagram klasa

![DijagramKlase-F05 drawio](https://github.com/user-attachments/assets/6f97f285-d166-43b5-b7d4-470720153728)

### 6.5.4. Dijagram aktivnosti za bilježenje prisutnosti

![FZ5-dodavanje-dij-akt drawio (2)](https://github.com/user-attachments/assets/77c0e443-cdcb-4c42-a857-481bdf2863fa)

### 6.5.5. Dijagram aktivnosti za pregled prisutnosti

![FZ5-prikaz_prisutnosti drawio](https://github.com/user-attachments/assets/dfa34988-0f9a-4362-9155-28d7e88dfd11)

### 6.5.6. Dijagram aktivnosti za generiranje izvještaja

![FZ5-izvještaj-dij-akt drawio](https://github.com/user-attachments/assets/3983bc76-92e3-4bb6-b314-60a4b52c0ef0)

### 6.5.7. Slika zaslona "Bilježenje prisutnosti"

![image](https://github.com/user-attachments/assets/ea575143-c02a-410b-af2a-732387d43f1f)

### 6.5.8. Slika zaslona "Pregled prisutnosti"

![image](https://github.com/user-attachments/assets/04cb798b-9e55-4eb2-8006-5502465c7352)

### 6.5.9. Slika zaslona "Izrada izvještaja"

![image](https://github.com/user-attachments/assets/5bfaf26e-dad5-4cf7-8536-ed900e997c76)

## 6.6. FZ-06 | Evidencija članarina i plaćanja
[Fran Kundih]
### 6.6.1. Detaljna specifikacija dizajna evidencije članarina i plaćanja

| **Naziv**                       | **Opis** |
|----------------------------------|----------|
| **Kratki opis**                 | Sustav omogućuje klubu vođenje evidencije o plaćenim i neplaćenim članarinama, kao i ostalim financijskim troškovima. Klub može dodavati, ažurirati i pregledavati uplate članarina te pratiti financijsko stanje. |
| **Sudionici**                   | 1. Administrator kluba - upravlja evidencijom članarina<br>2. Članovi kluba - primaju uplatnice i izvršavaju plaćanja |
| **Okidač**                      | Administrator kreira ili ažurira uplatnicu za članove kluba ili korisnik izvrši plaćanje članarine. |
| **Preduvjet**                   | * Administrator mora imati pristup sustavu s odgovarajućim ovlastima.<br>* Članovi kluba moraju biti registrirani u sustavu. |
| **Stanje nakon uspješnog izvršenja** | 1. Uplata članarine je uspješno evidentirana.<br>2. Ažurirano financijsko stanje kluba.<br>3. Članovi kluba imaju ažuriran status uplate članarine. |
| **Iznimke**                    | 1. Pogrešan unos iznosa uplate<br>2. Nevažeći član kluba<br>3. Sustavska pogreška tijekom obrade podataka |
| **Stanje sustava nakon pojave iznimke** | 1. Pogrešan unos iznosa uplate - Sustav odbacuje podatke i obavještava administratora.<br>2. Nevažeći član kluba - Sustav ne prihvaća uplatu i obavještava administratora.<br>3. Sustavska pogreška - Podaci se ne pohranjuju, a administrator prima obavijest o grešci. |
| **Standardni proces**           | 1. Administrator kreira uplatnicu za članove kluba.<br>2. Sustav automatski šalje uplatnicu članovima kluba.<br>3. Članovi kluba izvršavaju uplatu prema specifikacijama.<br>4. Sustav evidentira uplatu i ažurira status korisnika kao "Plaćeno".<br>5. Administrator može pregledati i upravljati evidencijom uplata. |
| **Alternativni proces**         | 5. Ako član ne plati članarinu unutar zadanog roka, sustav automatski šalje obavijest o neplaćenoj članarini. |




### 6.6.2. Dijagram aktivnosti
![act_memberships](https://github.com/user-attachments/assets/61d921ce-f234-4ae9-bcac-6af1fbd82f42)
### 6.6.3. Dijagram klasa
![Klasa_F06](https://github.com/user-attachments/assets/78860262-d03f-480b-8dd1-65da71901a6a)
### 6.6.4. Dijagram podataka
![Podatala_F06](https://github.com/user-attachments/assets/1797cac1-dcb9-4295-9f4f-832b116f4423)



## 6.7. FZ-07 | Upravljanje utakmicama

### 6.7.1. Detaljna specifikacija upravljanjem utakmica

Naziv | Opis
-|-
Kratki opis | Sustav omogućava autoriziranim korisnicima (trenerima) pregled, zakazivanje, odgodu utakmica i dodavanje događaja vezanih uz utakmice.
Sudonici | Treneri, sportaši
Okidač | Trener želi pregledati zakazane utakmice, zakazati novu, odgoditi postojeću utakmicu ili dodati podatke o događajima na utakmici.
Preduvjet | Korisnik je prijavljen u sustav.
Iznimke | (1) Trener unosi termin koji se preklapa s postojećom utakmicom. <br> (2) Trener unosi termin koji se preklapa s postojećim treningom. <br> Stanje sustava nakon pojave iznimke | Sustav prikazuje poruku o konfliktu termina i traži unos novog termina.
Standardni proces | (1) Trener pristupa formi za upravljanje treninzima i utakmicama. <br> (2) Sustav prikazuje popis zakazanih i odgođenih treninga i utakmica. <br> (3) Trener odabire opciju: zakazivanje nove utakmice, odgoda ili unos događaja. <br> (4a) Za zakazivanje: Trener unosi detalje utakmice (datum, vrijeme, protivnik, lokaciju). <br> (4b) Za odgodu: Trener odabire utakmicu i unosi razlog odgode. <br> (4c) Za unos događaja: Trener dodaje podatke o golovima, kartonima i napomene. <br> (5) Sustav spremi promjenu <br> (6) Sustav šalje obavijest sportašima putem e-maila. <br> (7) Sustav ažurira prikaz stanja utakmice za sve korisnike.
Alternativni proces | A <br> (1-3) Kao i standardni proces. <br> (4a) Trener unosi termin koji se preklapa s postojećim. <br> (5) Sustav prikazuje poruku o konfliktu i traži novi unos. <br> (6) Trener unosi ispravan termin. <br> (7) Sustav spremi promjenu <br> (8) Sustav šalje obavijest sportašima putem e-maila. <br> (9) Sustav ažurira prikaz stanja utakmice za sve korisnike.

### 6.7.2. Dijagram slijeda
![f07_slijeda](https://github.com/user-attachments/assets/dce147b8-35cb-4c63-9f1d-7fe067f1ff34)

### 6.7.3. Dijagram aktivnosti
![f07_aktivnosti](https://github.com/user-attachments/assets/ad799588-b5d1-4204-8a84-e80243bd0df1)

### 6.7.4. Dijagram klasa
![image](https://github.com/user-attachments/assets/854a9e95-6c1f-4460-8135-5770c55c95ce)

### 6.7.5. Dijagram podataka
![f07_podataka](https://github.com/user-attachments/assets/ebbebbee-1e20-468d-988d-0d4a373b3831)

### 6.7.6 Skice zaslona
![f07_match_management](https://github.com/user-attachments/assets/0e8a6079-bc31-4116-9fd6-11dc5610108a)

![f07_add_match](https://github.com/user-attachments/assets/92cacbeb-eafe-4904-82dc-12eb25f848ec)

![f07_update_match](https://github.com/user-attachments/assets/8c86d203-034d-4292-8c58-46903864cbdf)

![f07_postpone_match](https://github.com/user-attachments/assets/ee2c19b0-3349-4e67-871a-805a5f599fe9)



## 6.8. FZ-08 | Izrada izvještaja utakmice

### 6.8.1. Detaljna specifikacija izrade izvještaja utakmice

Naziv | Opis
-|-
Kratki opis | Treneri će moći evidentirati sve bitne informacije sa utakmice koje su potrebne za daljnje odluke i moći će izraditi izvještaj utakmice.
Sudionici | Trener
Okidač | Otvorena forma za evidenciju informacija.
Preduvjet | Korisnik je prijavljen u aplikaciju.
Stanje nakon uspješnog izvršenja | Generiran je novi izvještaj.
Iznimke | Trener ne unosi sve potrebne podatke.
Stanje sustava nakon pojave iznimke | Sustav javlja poruku greške.
Standardni proces |(1) Trener otvara listu utakmica. <br> (2) Trener odabire utakmicu koju želi. <br> (3) Trener klikće na gumb za uređivanje utakmice. (4) Sustav otvara formu za uređivanje utakmice. <br> (5) Trener unosi podatke. <br> (6) Trener klikće na gumb za generiranje izvještaja. <br> (7) Sustav sprema promjene podataka o utakmici. <br> (8) Sustav generira izvještaj. <br> (9) Sustav prikazuje izvještaj. 
Alternativni proces | (1-6) Kao i standardni proces. (7) Sustav prepoznaje da nisu svi podaci uneseni i javlja poruku greške o unosu potrebnih podataka.

### 6.8.2. Dijagram podataka

![FZ8-dij_pod drawio](https://github.com/user-attachments/assets/006e25e8-c66b-4c98-8e63-51a18a30c517)

### 6.8.3. Dijagram

![DijagramKlasa-F08 drawio](https://github.com/user-attachments/assets/fd5f764f-a5df-4be1-af67-06d8b9f43929)
 klasa

### 6.8.4. Dijagram aktivnosti

![FZ8-izvjestaj drawio](https://github.com/user-attachments/assets/87a78ba6-7cc8-45db-bbe3-361320b968c6)

### 6.8.5. Slika zaslona "Odabir utakmice za izvještaj"

![image](https://github.com/user-attachments/assets/f39ac18c-41f3-4615-80b3-c3b957060888)

### 6.8.5. Slika zaslona "Izrada izvještaja"

![image](https://github.com/user-attachments/assets/492a5109-d56f-4501-86af-fc37b54082e9)

## 6.9. FZ-09 | POcjenivanje sportaša
[Fran Kundih]
### 6.9.1. Detaljna specifikacija ocjenivanja sportaša

| **Naziv** | **Opis** |
|----------------------------------|----------|
| **Kratki opis** | Sustav omogućuje trenerima ocjenjivanje sportaša unošenjem brojčane ocjene (1-10) uz opcionalni opis komentara. Sportaši mogu pregledavati vlastite ocjene i komentare kako bi pratili svoj napredak. |
| **Sudionici** | 1. Trener - unosi ocjene i komentare<br> 2. Sportaši - pregledavaju svoje ocjene i povratne informacije |
| **Okidač**| Trener odlučuje ocijeniti sportaša nakon treninga ili natjecanja te pristupa funkcionalnosti ocjenjivanja. |
| **Preduvjet** | * Trener mora biti prijavljen u sustav s odgovarajućim ovlastima.<br> * Sportaši moraju biti registrirani i dodijeljeni timu koji vodi određeni trener. |
| **Stanje nakon uspješnog izvršenja** | 1. Ocjena i komentar su uspješno pohranjeni u sustavu.<br> 2. Sportaši mogu pregledati svoje ocjene i komentare.<br> 3. Administrator može generirati izvješća o napretku sportaša. |
| **Iznimke** | 1. Nevažeći podaci pri unosu ocjene<br> 2. Sportaš nije dodijeljen timu trenera<br> 3. Sustavska pogreška pri spremanju podataka |
| **Stanje sustava nakon pojave iznimke** | 1. Nevažeći podaci - Sustav ne prihvaća podatke i prikazuje poruku o pogrešci.<br> 2. Sportaš nije dodijeljen timu - Sustav onemogućuje unos i obavještava trenera.<br> 3. Sustavska pogreška - Sustav ne sprema podatke te prikazuje obavijest o tehničkoj pogrešci. |
| **Standardni proces** | 1. Trener pristupa funkcionalnosti ocjenjivanja sportaša.<br> 2. Trener odabire sportaša iz popisa članova.<br> 3. Trener unosi brojčanu ocjenu i, po želji, komentar.<br> 4. Trener potvrđuje unos ocjene.<br> 5. Sustav pohranjuje podatke i omogućuje pregled ocjena sportašu. |
| **Alternativni proces** | 5. Ako trener unese nepotpune ili nevažeće podatke, sustav traži ispravke prije spremanja ocjene. |



### 6.9.2. Dijagram aktivnosti
![act_rating](https://github.com/user-attachments/assets/1afb11fb-dbe6-47ba-bbdf-9d6ca1612975)

### 6.9.3. Dijagram klasa
![Klasa_F09](https://github.com/user-attachments/assets/3e841225-8552-432f-b529-3d9b67b798c0)

### 6.9.4. Dijagram podataka
![Podataka_F09](https://github.com/user-attachments/assets/63160d93-9e26-49d1-ade6-09e0f6f27625)


## Arhitektura sustava

[Dominik Černjević]

![arhitektura](https://github.com/user-attachments/assets/ee5c1f9c-7ed3-4241-ade9-4dd58b849951)

## Kompletan model podataka (ERA model)

[svi članovi]

!![kompletan_era](https://github.com/user-attachments/assets/f472ef23-e94f-43cb-93ab-40920f2e6c9e)

## Kompletan dijagram slučaja

[Dominik Černjević]

![kompletan_use_case](https://github.com/user-attachments/assets/b08916ea-7b91-4ce1-ad03-2be647502da7)


# 7. Podaci o testiranju

Login podaci za testiranje:<br>
Uloga | E-mail | Lozinka
-- | -- | --
Administrator | a | a
Trener | c | c
Korisnik | u | u

Metode testiranja<br>
Testiranje aplikacije provedeno je korištenjem unit testova u okviru MSTest okruženja (Microsoft.VisualStudio.TestTools.UnitTesting). Testovi su fokusirani na validaciju korisničkih podataka u procesu uređivanja profila.

Sve ostale radnje koje iziskuju spajanje na bazu su testirane ručno.

Korištene metode testiranja<br>
Testiranje je provedeno korištenjem jediničnih testova (Unit Testing) koji ispituju metode klase UserProfileServices.

Testovi slijede AAA (Arrange, Act, Assert) model:

Arrange (Priprema) <br>
Act (Izvršenje)<br>
Assert (Provjera)<br>

Test | Ulazni podaci | Očekivani rezultat
-- | -- | --
Validacija ispravne e-mail adrese | test@gmail.com | true
Validacija neispravne e-mail adrese | testgmail.com | false
Validacija ispravne lozinke | TestPass123 | true
Validacija neispravne lozinke | testpass | false


# 8. Podešavanje razvojne okoline
Nije potrebno podesiti razvojnu okolinu.

# 9. Uvođenje programa u rad
Program se instalira priloženom instalacijskom datotekom. Nije potrebno nikakvo dodatno podešavanje.

##9.1. Deinstalacija programa
Program se deinstalira otvaranjem postavka "Dodavanje ili uklanjanje programa" od Windowsa te tamo pronađemo aplikacija naziva "MyClub" i kliknemo na "Deinstaliraj".

# 10. Korisnička dokumentacija
Korisničkoj dokumentaciji se pristupa unutar aplikacija pritiskom gumba F1.