### Tablica sadržaja
[SRS](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#srs-software-requirements-specification)    
[Korištene tehnologije i alati](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#kori%C5%A1tene-tehnologije-i-alati)   
[Arhitektura sustava i aplikacije](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#arhitektura-sustava-i-aplikacije)    
[Opis specifičnosti modula MediaPlayer](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#opis-specifi%C4%8Dnosti-modula-mediaplayer)    
[Opis specifičnosti modula Category](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#opis-specifi%C4%8Dnosti-modula-category)    
[Opis specifičnosti Azure App Service i SQL Server]()     
[Web API i baza podataka](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#web-api-i-baza-podataka)    
[Dijagram klasa](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#dijagram-klasa)    
[Implementirane funkcionalnosti](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#implementirane-funkcionalnosti)       
[Opis specifičnosti modula MediaPlayer](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#opis-specifi%C4%8Dnosti-modula-mediaplayer)

# <a name="__RefHeading___Toc378_463963125"></a>SRS (Software Requirements Specification)

# <a name="__RefHeading___Toc380_463963125"></a>1.Uvod

## <a name="__RefHeading___Toc382_463963125"></a>1.1.Svrha dokumenta

U ovom dokumentu su specificirani zahtjevi za proizvod WatchMe, u daljnjem tekstu aplikacija, koji je mobilna aplikacija za gledanje online video sadržaja (filmovi/serije).

## <a name="__RefHeading___Toc384_463963125"></a>1.2.Opseg projekta

WatchMe je android mobilna aplikacija namijenjena za gledanje video sadržaja bilo kada i bilo gdje. Aplikacija je besplatna za preuzimanje sa Google Store ili sličnih servisa.
Aplikaciji je potrebna stabilna internetska konekcija kako bi neometano radila. Svi sistemski podaci su spremljeni u bazi podataka koja se nalazi na serveru.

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

<font face="Liberation Serif, serif">Administrator</font>

</td>

<td style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in" width="508">

<font face="Liberation Serif, serif">Korisnik koji ima ovlasti nad svim dijelovima aplikacije</font>

</td>
</tr>
</tbody>
</table>

## <a name="__RefHeading___Toc388_463963125"></a>1.4.Reference

<font face="Liberation Serif, serif">IEEE Recommended Practice for Software Requirements Specifications, IEEE Std 830-1998.</font>

Dodatni elementi koji mogu pomoću shvaćanju aplikacije mogu se pronaći na Wiki sustavu GitHub projekta aplikacije:
           <br><br>WatchMe Wiki: https://github.com/JodaVz/air1815---watchme/wiki, dostupno 13.11.2018.

## <a name="__RefHeading___Toc390_463963125"></a>1.5.Pregled

Dokument je namijenjen informiranju korisnika aplikacije o definiranim zahtjevima i ciljevima aplikacije. Sadrži opći prikaz zahtjeva definiranih za aplikaciju te prikaz zamišljenih funkcionalnosti. Drugo poglavlje daje pregled o sustavskim funkcionalnostima i interakcijom našeg sustava sa drugima. Također daje pregled ERA modela baze podataka te + + + + + + dijagrama. Također je namijenjen programerima koji će raditi na realizaciji aplikacije, njima je važno poglavlje 3. koje definira zahtjeve za izradu aplikacije.

# <a name="__RefHeading___Toc392_463963125"></a>2.Cjelokupan opis

## <a name="__RefHeading___Toc394_463963125"></a>2.1.Perspektiva produkta

Aplikacija se razvija kao mobilno rješenje. Aplikacija će biti potpuno novi proizvod.

Baza podataka mobilne aplikacije WatchMe pohranjuje ove informacije
* Korisničke podatke - uključuje osobne podatke korisnika kao i njihovu e-mail adresu te lozinku.
* Podatke o video sadržaju - uključuje podatke o filmu/seriji kao što su žanr, trajanje, godina, direktor, popis glumaca i ocijenu.
* Podatke watch liste -  sadrži filmove/serije koje je korisnik dodao u listu filmova/serija koje bi želio pogledati..

Od hardverskog sučelja na mobilnom uređaju koje će pokretati aplikaciju bitno nam je jedino mrežno sučelje za povezivanje na bazu podataka, a što se tiče softverskog sučelja potrebno nam je okruženje koje je više od verzije Androida 4.1.2 kako bi ispravno radio pokretač videa (odabrana verzija 5.1). Nema posebnih zahtjeva za memorijom. Zbog tehnologije na kojoj je izgrađena aplikacija, hardverski zahtjevi za mobilni uređaj na kojem se pokreče aplikacija će morati omogućiti normalan rad na cjenovno pristupačnim mobilnim uređajima.
## <a name="__RefHeading___Toc396_463963125"></a>2.2.Funkcije produkta

Pri pokretanju aplikacije svakom je korisniku omogućen kataloški pregled video sadržajima. Odabirom na određeni sadržaj, otvara mu se prikaz sa detaljima na kojem je također moguće i pokrenuti odabrani sadržaj. Za bolje razumijevanje u nastavku je dan navigacijski dijagram početnih funkcionalnosti.    

![Navigacijski dijagram](https://i.imgur.com/XQI1brA.png)    
Slika 1. Navigacijski dijagram početnih funkcionalnosti    
Glavne funkcionalnosti    
* Prikaz kataloga sadržaja - na glavnom ekranu potrebno je prikazati katalog sadržaja koji se sastoji od lista sadržaja - liste se definiraju prema nekom obilježju, npr. popularno, preporuka, prema žanrovima, filmovi, serije, itd. Liste se prikazuju jedna ispod druge, a sadržaj liste lista se lijevo-desno. Odabirom sadržaja otvara se ekran prikaza detalja sadržaja.
* Prikaz detalja sadržaja - ekran za prikaz detalja o sadržaju, poput opisa filma/serije, žanra, ocjene, komentara korisnika, pregled sličnih sadržaja. Služi za pristup ekranu za pokretanje sadržaja.
* Pokretanje sadržaja na ekranu detalja - s ekrana detalja otvara se novi ekran na kojem se reproducira odabrani sadržaj.
_______________
Dodatne funkcionalnosti    
* Registracija i prijava korisnika - služi za registriranje i prijavu korisnika u aplikaciju. Ukoliko podaci za prijavu nisu točni, ispisuje se određena poruka.
* Highlight sadržaji - sadržaji koji se prikazuju na vrhu glavnog ekrana, isti za sve korisnike, odabir administratora (najpopularniji, novi, najbolje ocijenjeni sadržaji)
* Personalizirani prikaz sadržaja - mogućnost aplikacije da na glavnom zaslonu prikazuje sadržaje slične onima koje je korisnik prethodno gledao/pretraživao
* Watchlista korisnika - lista u koju korisnik sam dodaje željene sadržaje
* Filtriranje sadržaja (tražilica) - mogućnost pretraživanja baze podataka
* Ocjenjivanje sadržaja - mogućnost ocjenjivanja pogledanog sadržaja
* Dvojezičnost aplikacije - aplikacija na engleskom i hrvatskom jeziku

Edit: Zbog problema s glavnim funkcionalnostima, neće biti implementirane sve dodatne funkcionalnosti. 
   

### <a name="__RefHeading___Toc432_463963125"></a> 2.2.1. Skice ekrana aplikacije
Na slici 4 prikazane su digitalizirane skice ekrana aplikacije (početne skice dostupne na [Trello ploči](https://trello.com/c/nYOV9qik/1-mockup)). Skice su povezane prema navigacijskom dijagramu te su izrađene skice koje sadrže obvezne funkcionalnosti aplikacije. Ostale skice bit će izrađene nakon odabira dodatnih funkcionalnosti koje će se implementirati.    
![Skice ekrana](https://i.imgur.com/mli0PK7.png)    
Slika 2. _Wireframeovi_ aplikacije WatchMe    
Tokom izrade aplikacije kao funkcionalnost dodana je prijava korisnika koja nije prikazana u ovom dijagramu, a dolazi prije otvaranja glavnog zaslona aplikacije - nakon što se korisnik prijavi, otvara se ekran s prikazom kataloga. Na prikazu kataloga se na vrhu prikazuju izdvojeni sadržaji, a ispod toga se prikazuju sadržaji grupirani prema nekoj osobini - popularno, preporučeno, prema žanru. Klikom na određeni sadržaj otvara se ekran za pregled detalja sadržaja, bilo film ili serija. Kod filmova  su dostupni i komentari i popis sličnih filmova. Klikom na sadržaj otvara se ekran za prikaz sadržaja koji ovdje nije prikazan jer sadrži samo video player, odnosno prikaz sadržaja. Također, sa svih ekrana moguće je otvoriti hamburger meni koji omogućuje navigaciju kroz aplikaciju te je moguće otići na ekran s filmovima, serijama, Watch listu, postavke i odjavu.

Podaci s kojima aplikacija radi spremaju se u MS SQL bazu na Azure _host_-u prema sljedećem ERA modelu.    
![ERA model](https://i.imgur.com/6LeDpwY.png)    
Slika 3. ERA model

## <a name="__RefHeading___Toc398_463963125"></a>2.3.Karakteristike korisnika

Dvije su glavne vrste korisnika: administrator i korisnik. Korisnik može pregledavati i pretraživati video sadržaje, dobiti detaljne informacije o njima te gledati iste putem playera. Korisnik također može ocjenjivati i pisati komentare o video sadržajima. Administrator, uz ovlasti korisnika, može i dodavati/uređivati/brisati korisnike i video sadržaje te njihove detalje i komentare. 

## <a name="__RefHeading___Toc400_463963125"></a>2.4.Operativno okružje

Aplikacija se bazira na radu sa Android operacijskim sustavom. Minimalna potrebna verzija Androida na mobilnom uređaju za naše zahtjeve je Android 5.1 (Lollipop). Potrebno je imati neko računalo ili unajmljeni prostor na nekom web servisu koji će sadržavati bazu podataka.

## <a name="__RefHeading___Toc402_463963125"></a>2.5.Ograničenja dizajna i implementacije

Mobilna aplikacija treba raditi na Android operacijskom sustavu minimalne verzije 5.1 (Lollipop) i koristiti MS SQL bazu podataka. Pošto veličine i rezolucije ekrana nisu jednake na svim mobilnim uređajima, sukladno tome treba napraviti responzivan dizajn mobilne aplikacije. Internet veza je također jedno od ograničenja ove mobilne aplikacije.

## <a name="__RefHeading___Toc404_463963125"></a>2.6.Pretpostavke <span lang="hr-HR">i</span> <span lang="hr-HR">za</span><span lang="hr-HR">visnosti</span>

Pretpostavka je da će se aplikacija koristiti na mobilnim uređajima s Android operacijskim sustavom minimalne verzije 5.1 (Lollipop) i pristupom internetu.

# <a name="__RefHeading___Toc403_1023113001"></a>3.Specifikacija zahtjeva

## <a name="__RefHeading___Toc404_463963125"></a>3.1.Zahtjevi eksternog sučelja

### <a name="__RefHeading___Toc406_463963125"></a>3.1.1.Korisničko sučelje

Standardi dizajna za korisničko sučelje aplikacije slijede standarde za izradu Android aplikacija uz što je moguće jednostavniji i pregledniji dizajn za lakše snalaženje u aplikaciji. Aplikacija će se moći prilagođavati veličini ekrana na mobilnom uređaju. 

### <a name="__RefHeading___Toc408_463963125"></a>3.1.2.Hardversko sučelje

Aplikacija ne zahtjeva nikakav posebni hardver.

### <a name="__RefHeading___Toc410_463963125"></a>3.1.3.Softversko sučelje

Aplikacija će se povezivati na Microsoft Azure  na kojem će se nalaziti baza podataka čija je svrha skladištenje podataka potrebnih za rad aplikacije.

### <a name="__RefHeading___Toc412_463963125"></a>3.1.4.Komunikacijsko sučelje

Mobilni uređaji u sustavu (s aplikacijom) koriste istu bazu podataka. Na taj način sve promjene koje napravi jedan korisnik su vidljive i drugim korisnicima.

## <a name="__RefHeading___Toc414_463963125"></a>3.2.Obilježja sustava

<span lang="hr-HR">Administrator ima potpunu kontrolu nad svim korisnicima mobilne aplikacije. Može ih dodavati, uređivati i brisati. Također može dodavati, izmjenjivati i brisati uloge korisnika te njihove dozvole unutar aplikacije.</span>

### <a name="__RefHeading___Toc416_463963125"></a>3.2.1.Kataloški pregled sadržaja

#### 3.2.1.1. Opis i prioritet
              Omogućuje pregled sadržaja dostupnog u aplikaciji. Visoki prioritet.
#### 3.2.1.2. Sekvence Podražaja/Odgovor 
              Korisnik želi pregledati dostupni sadržaj.  / Omogućuje  se pregled sadržaja.
#### 3.2.1.3. Funkcijski zahtjevi
              REQ-1: Pregled dostupnog sadržaja
              REQ-2: Odabir sadržaja i omogućavanje odlaska na detalje sadržaja

### <a name="__RefHeading___Toc418_463963125"></a>3.2.2.Detalji odabranog sadržaja

#### 3.2.2.1. Opis i prioritet
              Omogućuje prikaz detalja sadržaja kojeg je odabrao korisnik. Srednji prioritet.
#### 3.2.2.2. Sekvence Podražaja/Odgovor 
              Korisnik želi vidjeti detalje o odabranom sadržaju. / Prikazuju se detalji odabranog sadržaja.
#### 3.2.2.3. Funkcijski zahtjevi
              REQ-1: Prikaz detalja sadržaja

### <a name="__RefHeading___Toc420_463963125"></a>3.2.3.Filtriranje sadržaja

#### 3.2.3.1. Opis i prioritet
              Omogućuje filtriranje sadržaja prema ključnim riječima te kategorijama Visoki prioritet.
#### 3.2.3.2. Sekvence Podražaja/Odgovor 
    	      Korisnik želi filtrirati sadržaj. / Omogućuje se filtriranje sadržaja.          
#### 3.2.3.3. Funkcijski zahtjevi
              REQ-1: Filtriranje sadržaja prema ključnim riječima
              REQ-2: Filtriranje sadržaja prema kategorijama

### <a name="__RefHeading___Toc422_463963125"></a>3.2.4.Watch lista

#### 3.2.4.1. Opis i prioritet
              Omogućuje korisniku da spremi popis filmova/serija koje želi gledati. Srednji prioritet.
#### 3.2.4.2. Sekvence Podražaja/Odgovor 
	      Korisnik želi spremiti film/seriju za gledanje. / Omogućuje spremanje wacth liste.
#### 3.2.4.3. Funkcijski zahtjevi
              REQ-1: Spremanje watch liste

### <a name="__RefHeading___Toc424_463963125"></a>3.2.5.Implementacija video-playera

#### 3.2.5.1. Opis i prioritet
              Omogućuje korisniku gledanje video sadržaja dostupnog u aplikaciji. Visoki prioritet.
#### 3.2.5.2. Sekvence Podražaja/Odgovor 
              Zaposlenik želi gledati video sadržaj. / Omogućuje se gledanje video sadržaja.
#### 3.2.5.3. Funkcijski zahtjevi
              REQ-1: Gledanje video sadržaja

## <a name="__RefHeading___Toc426_463963125"></a>3.3.Zahtjevi performansa

Očekuje se da aplikacija bude spremna za rad u kratkom vremenu nakon pokretanja na podržanom mobilnom uređaju. Ovisno o brzini internetske veze i lokaciji poslužitelja na kojem će se nalaziti baza podataka aplikacija će varirati u brzini pristupa podacima iz baze. 

## <a name="__RefHeading___Toc428_463963125"></a>3.3.Zahtjevi sigurnosti

Microsoft Azure server će voditi brigu o nekim pogreškama koje bi se mogle dogoditi te spriječiti funkcioniranje baze.

## <a name="__RefHeading___Toc430_463963125"></a>3.3.Atributi softverske kvalitete

Bitno je da se aplikacija može instalirati na podržane mobilne uređaje i da na svima ima pristup svim potrebnim podacima za rad.

# <a name="__RefHeading___Toc432_463963125"></a>Korištene tehnologije i alati

U sklopu ovog projekta korištene su sljedeće tehnologije i alati:
* Android Studio
* Microsoft Visual Studio 2017
* Microsoft SQL Server Management Studio 2017
* Microsoft Azure App Service
* Microsoft Azure SQL Server
* SourceTree
* GitHub Desktop
* VisualParadigm
* Trello   

Većina alata koji su korišteni su besplatni za preuzimanje i korištenje - Microsoft Azure račun je besplatan na određeno vrijeme, kasnije zahtijeva _Pay-as-you-go_ aktivaciju računa.

# <a name="__RefHeading___Toc432_463963125"></a>Arhitektura sustava i aplikacije
Na slici u nastavku prikazana je arhitektura sustava:
![Arhitektura sustava](https://i.imgur.com/TjIjEZT.png)
Slika 1. Arhitektura sustava

Aplikacija WatchMe instalira se na Android pametni telefon svakog korisnika. Aplikacija zahtijeva korištenje tehnologije za pristup internetu (Wi-Fi, 2G/3G/4G\LTE). Nakon pokretanja aplikacije ona putem interneta, na zahtjev korisnika, učitava podatke iz baze podataka. To radi preko Web API sučelja na način da šalje zahtjev sustavu za upravljanje bazom podataka (MS SQL Server). Sustav preko istog API-ja vraća odgovor aplikaciji, odnosno podatke koje je klijent zatražio putem aplikacije te ih mobilni uređaj prikazuje.

Aplikaciju čine 3 modula: app modul, category modul i player modul (prikazano na slici 2).     
![Arhitektura aplikacije](https://i.imgur.com/RN9yLUt.png)   
Slika 2. Arhitektura aplikacije

App modul implementira korisničko sučelje i služi za prikaz podataka koje dobiva korištenjem web API servisa te prikaz samog video sadržaja korištenjem player modula. Također postoji category modul koji služi za prikaz kataloga prema kategoriji (žanr) u _Listview_-u ili _Gridview_-u, ovisno o korisnikovim željama (dostupno u postavkama aplikacije). Navedeni opis odnosi se na aplikaciju koja se instalira na svaki Android pametni telefon, pojedinačno za svakog korisnika.

# <a name="__RefHeading___Toc378_463963125"></a>Opis specifičnosti modula MediaPlayer
Za potrebe naše aplikacije koristili smo ExoPlayer biblioteku koja omogućava izradu i modificiranje naprednije verzije MediaPlayera u odnosu na implementaciju u samom Androidu. Biblioteka je ostvarena kao dodatni modul player, koji sadrži PlayerActivity aktivnost koja upravlja pokretanjem sadržaja dostupnog putem URL poveznice. Kako bi se omogućilo dohvaćanje medijskog sadržaja potrebno je omogućiti ClearType tekst u modulu aplikacije kako bi se ispravno izvršio parse poveznice. Najbitnija metoda aktivnosti je initializePlayer() koja putem ExoPlayerFactory buildera instancira novi player i dodjeljuje mu sadržaj koji će emitirati (mogu biti razne vrste audio i video tipova datoteka). Kako bi MediaPlayer bio kompatibilan sa starijim verzijama androida za pokretanje i zaustavljanje se koriste metode onResume() i onPause(), dok to kod novijih verzija Androida obavljaju metode onStart() i onStop(). Dodatno prilagođavanje izgleda MediaPlayera moguće je putem activity_player.xml layout datoteke. U našoj aplikaciji player se pokreće putem novog intenta u app modulu, a poveznicu na sadržaj je moguće dodatno proslijediti putem bundle-a u intentu (za demonstraciju se koristi hard coded video url zbog nemogućnosti lakog pronalaska velikog broja dostupnih video datoteka).

# <a name="__RefHeading___Toc378_463963125"></a>Opis specifičnosti modula Category
Modul _Category_ služi za modularno prikazivanje kataloga prema kategoriji filma (prema trenutnoj bazi žanr filma čini kategoriju). Implementiran je putem praznog sučelja koje služi za pokretanje jednog od dvaju fragmenata - modularnost je zamišljena kao polimorfizam. Kod implementacije iz _MainActivity_-ja prikazan je u nastavku.     
![modularnost](https://i.imgur.com/M369xxS.png)         
_switchPref_ čita informaciju je li korisnik odabrao _Gridview(true)_ ili _Listview(false)_. Zatim deklarira novo sučelje tipa CategoryDetailsInterface i ovisno o postavkama instancira pomoću sučelja odgovarajući fragment, koji se zatim pokreće. 
Modul čini samo navedeno sučelje jer se pokretanjem određenih fragmenata podaci u njima prikazuju na isti način kao i u ostatku aplikacije te se pruža mogućnost klika na film koji otvara prikaz detalja filma (gdje se film može pokrenuti), što čini dio same aplikacije te samim time svi dijelovi osim sučelja nisu neovisni od ostatka aplikacije.

# <a name="__RefHeading___Toc378_463963125"></a>Opis specifičnosti Azure App Service i SQL Server

# <a name="__RefHeading___Toc432_463963125"></a>Web API i baza podataka

Web API se razvija na C# platformi (Microsoft Visual Studio 2017) koristeći Microsoft Azure App Service. Korištena je MS SQL baza podataka kreirana u Microsoft SQL Server Management Studio 2017, a kao host za bazu korišten je Microsoft Azure SQL Server. Servisi korišteni u dosadašnjoj fazi razvoja su:    

`[HttpGet]`    
`[Route("users/{id:int}")]`    
`GetUserById`    
Metoda koja dohvaća korisnika iz baze prema prosljeđenom IDu, serializira sve njegove vrijednosti u JSON format i vraća ga kao odgovor.    

`[HttpGet]`    
`[Route("users")]`   
`GetAllUsers`    
Metoda koja dohvaća sve korisnike.    

`[HttpPost]`    
`[Route("users/provjeri")]`   
`SaveName`    
Metoda kojom se prihvaćaju podaci iz mobilne aplikacije koji se koriste u sljedećoj metodi.  

`[HttpGet]`    
`[Route("users/provjeri")]`   
`ProvjeriKorisnika`   
Metoda za provjeru korisnika u bazi. 

`[HttpGet]`   
`[Route("sadrzaj/{id:int}")]`   
`GetMovieById`   
Dohvaća film prema ID.

`[HttpGet]`   
`[Route("sadrzaj")]`   
`GetAllMovies`   
Dohvaća sve filmove.

`[HttpGet]`   
`[Route("sadrzaj/dohvati_kategorije")]`   
`GetCategories`   
Dohvaća kategorije filma.

Izvorni kod dostupan je na [linku](https://github.com/JodaVz/WatchMeServices.git).

# <a name="__RefHeading___Toc432_463963125"></a>Dijagram klasa

U nastavku je prikazan trenutni dijagram klasa, generiran u Android Studiu pomoću SimpleUML _plugin_-a. MainActivity je glavna aktivnost aplikacije - to je aktivnost u kojoj se inicira početni kod aplikacije te se iz nje pokreću sve ostale akcije, poput pozivanja sučelja, pokretanja fragmenta i drugih aktivnosti i slično. U ovoj aplikaciji ona implementira dva sučelja, MoviesInterface i MovieDetailsInterface, a klasa Movie je dio aktivnosti. Klasa Movie služi za pohranu podataka o filmu, a njen dio je MovieDetails, fragment koji služi za prikaz detalja filma. Kao dio MoviesInterface pojavljuje se MovieViewPager, fragment koji služi za početni prikaz filmova nakon što se otvori aplikacija. MovieDetailsInterface je sučelje koje služi za prikaz ostalih elemenata aplikacije koji se preko tog sučelja pozivaju iz glavne aktivnosti MainActivity - MovieCategoryFragment koji se puni podacima pomoću CategoryAdapter-a te GridViewFragment i ListViewFragment koji se pune podacima pomoću GridAdapter-a i LinearAdapter-a. Posljednja dva fragmenta, GridViewFragment i ListViewFragment implementiraju modularno sučelje CategoryDetailsInterface koje služi za prikaz tih fragmenata - prikazuje se jedan tip fragmenta, ovisno o korisnikovim preferencijama odabranima u postavkama aplikacije (drawer menu - settings).     
![Dijagram klasa](https://i.imgur.com/EhgxRw4.png)    
Slika 3. Dijagram klasa

# <a name="__RefHeading___Toc432_463963125"></a>Implementirane funkcionalnosti
Implementirane funkcionalnosti bit će prikazane uz pomoć ekrana aplikacije te uz opise zahtjeva funkcionalnosti.

## Prijava korisnika
Omogućuje korisniku ulazak u aplikaciju putem korisničkog imena i lozinke. Registracija trenutno nije omogućena, stoga se za pristup aplikaciji (za testne svrhe) koriste podaci već upisani u bazu podataka. Ukoliko podaci nisu ispravni, pojavi se pop-up poruka da su upisani krivi login podaci.    
![Login](https://i.imgur.com/P7gkHRZ.png)    
Slika 5. Prijava korisnika

## Prikaz kataloga sadržaja
Omogućuje prikaz sadržaja na glavnom ekranu. Sadržaji se mogu unutar liste listati lijevo-desno (_swipe_), a liste sadržaja se izlistavaju na ekranu jedna ispod druge.    
![Prikaz kataloga](https://i.imgur.com/1o2iBX4.png)    
Slika 6. Prikaz kataloga sadržaja

## Traka za highlight sadržaja
Traka dostupna na glavnom ekranu, na vrhu ekrana. Sadržaji se mogu mijenjati lijevo-desno (_swipe_), a promjena je prikazana na slikama ispod.    
![Highlights](https://i.imgur.com/1o2iBX4.png)
![Highlights](https://i.imgur.com/UrM55Wp.png)
![Highlights](https://i.imgur.com/eABbQab.png)    
Slika 7-9. Prikaz izmjene _Highlights_ sadržaja

## Pokretanje sadržaja
Pokretanje sadržaja na ekranu, dostupan izbornik za upravljanje sadržajem.    
![Pokretanje sadržaja](https://i.imgur.com/WZRyKlO.png)    
Slika 10. Pokretanje sadržaja

## Hamburger meni
Izbornik dostupan na svim ekranima (osim _login_ i _player_ ekrana) u gornjem lijevom kutu ili _swipe-right_ od lijevog ruba ekrana.    
![Hamburger meni](https://i.imgur.com/YzgmBdC.png)    
Slika 11. Hamburger meni

