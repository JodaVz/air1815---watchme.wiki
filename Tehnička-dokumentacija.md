### Tablica sadržaja
[SRS](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#srs-software-requirements-specification)    
[Korištene tehnologije i alati](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#kori%C5%A1tene-tehnologije-i-alati)   
[Arhitektura sustava i aplikacije](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#arhitektura-sustava-i-aplikacije)    
[Opis specifičnosti modula MediaPlayer](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#opis-specifi%C4%8Dnosti-modula-mediaplayer)    
[Opis specifičnosti modula Category](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#opis-specifi%C4%8Dnosti-modula-category)    
[Opis specifičnosti Azure App Service i SQL Server](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#opis-specifi%C4%8Dnosti-azure-app-service-i-sql-server)     
[Web API i baza podataka](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#web-api-i-baza-podataka)    
[Dijagram klasa](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#dijagram-klasa)    
[Implementirane funkcionalnosti i testni podaci](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#implementirane-funkcionalnosti)       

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

<table style="height: 112px; width: 818px;">
<tbody>
<tr>
<td style="width: 123px;">Korisničko sučelje</td>
<td style="width: 685px;">Standardi dizajna za korisničko sučelje aplikacije slijede standarde za izradu Android aplikacija uz &scaron;to je moguće jednostavniji i pregledniji dizajn za lak&scaron;e snalaženje u aplikaciji. Aplikacija će se moći prilagođavati veličini ekrana na mobilnom uređaju.</td>
</tr>
<tr>
<td style="width: 123px;">Hardversko sučelje</td>
<td style="width: 685px;">Aplikacija ne zahtjeva nikakav posebni hardver.</td>
</tr>
<tr>
<td style="width: 123px;">Softversko sučelje</td>
<td style="width: 685px;">Aplikacija će se povezivati na Microsoft Azure na kojem će se nalaziti baza podataka čija je svrha skladi&scaron;tenje podataka potrebnih za rad aplikacije.</td>
</tr>
<tr>
<td style="width: 123px;">Komunikacijsko sučelje</td>
<td style="width: 685px;">Mobilni uređaji u sustavu (s aplikacijom) koriste istu bazu podataka. Na taj način sve promjene koje napravi jedan korisnik su vidljive i drugim korisnicima.</td>
</tr>
</tbody>
</table>

## <a name="__RefHeading___Toc414_463963125"></a>3.2.Obilježja sustava

<span lang="hr-HR">Administrator ima potpunu kontrolu nad svim korisnicima mobilne aplikacije. Može ih dodavati, uređivati i brisati. Također može dodavati, izmjenjivati i brisati uloge korisnika te njihove dozvole unutar aplikacije.</span>

### <a name="__RefHeading___Toc416_463963125"></a>3.2.1.Kataloški pregled sadržaja

<table style="height: 97px; width: 692px;">
<tbody>
<tr style="height: 6px;">
<td style="width: 137px; height: 6px;">Opis i prioritet</td>
<td style="width: 539px; height: 6px;">Omogućuje pregled sadržaja dostupnog u aplikaciji. Visoki prioritet.</td>
</tr>
<tr style="height: 18px;">
<td style="width: 137px; height: 18px;">Sekvence Podražaja/Odgovor</td>
<td style="width: 539px; height: 18px;">Korisnik želi pregledati dostupni sadržaj. / Omogućuje se pregled sadržaja.</td>
</tr>
<tr style="height: 18px;">
<td style="width: 137px; height: 18px;">Funkcijski zahtjevi</td>
<td style="width: 539px; height: 18px;">REQ-1: Pregled dostupnog sadržaja<br /> REQ-2: Odabir sadržaja i omogućavanje odlaska na detalje sadržaja</td>
</tr>
</tbody>
</table>

### <a name="__RefHeading___Toc418_463963125"></a>3.2.2.Detalji odabranog sadržaja

<table style="height: 97px; width: 692px;">
<tbody>
<tr style="height: 6px;">
<td style="width: 137px; height: 6px;">Opis i prioritet</td>
<td style="width: 539px; height: 6px;">Omogućuje prikaz detalja sadržaja kojeg je odabrao korisnik. Srednji prioritet.</td>
</tr>
<tr style="height: 18px;">
<td style="width: 137px; height: 18px;">Sekvence Podražaja/Odgovor</td>
<td style="width: 539px; height: 18px;">Korisnik želi vidjeti detalje o odabranom sadržaju. / Prikazuju se detalji odabranog sadržaja.</td>
</tr>
<tr style="height: 18px;">
<td style="width: 137px; height: 18px;">Funkcijski zahtjevi</td>
<td style="width: 539px; height: 18px;">REQ-1: Prikaz detalja sadržaja</td>
</tr>
</tbody>
</table>

### <a name="__RefHeading___Toc420_463963125"></a>3.2.3.Filtriranje sadržaja

<table style="height: 97px; width: 661px;">
<tbody>
<tr style="height: 6px;">
<td style="width: 137px; height: 6px;">Opis i prioritet</td>
<td style="width: 510px; height: 6px;">Omogućuje filtriranje sadržaja prema ključnim riječima te kategorijama Visoki prioritet.</td>
</tr>
<tr style="height: 18px;">
<td style="width: 137px; height: 18px;">Sekvence Podražaja/Odgovor</td>
<td style="width: 510px; height: 18px;">Korisnik želi filtrirati sadržaj. / Omogućuje se filtriranje sadržaja.</td>
</tr>
<tr style="height: 18px;">
<td style="width: 137px; height: 18px;">Funkcijski zahtjevi</td>
<td style="width: 510px; height: 18px;">REQ-1: Filtriranje sadržaja prema ključnim riječima<br /> REQ-2: Filtriranje sadržaja prema kategorijama</td>
</tr>
</tbody>
</table>

### <a name="__RefHeading___Toc424_463963125"></a>3.2.4.Implementacija video-playera

<table style="height: 97px; width: 692px;">
<tbody>
<tr style="height: 6px;">
<td style="width: 137px; height: 6px;">Opis i prioritet</td>
<td style="width: 539px; height: 6px;">Omogućuje korisniku gledanje video sadržaja dostupnog u aplikaciji. Visoki prioritet.</td>
</tr>
<tr style="height: 18px;">
<td style="width: 137px; height: 18px;">Sekvence Podražaja/Odgovor</td>
<td style="width: 539px; height: 18px;">Zaposlenik želi gledati video sadržaj. / Omogućuje se gledanje video sadržaja.</td>
</tr>
<tr style="height: 18px;">
<td style="width: 137px; height: 18px;">Funkcijski zahtjevi</td>
<td style="width: 539px; height: 18px;">REQ-1: Gledanje video sadržaja</td>
</tr>
</tbody>
</table>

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
Modul Category sadrži CategoryDetailsInterface preko kojeg se modularnost implementira u ostatak programa.
```
public interface CategoryDetailsInterface {
    /*
    This interface helps us with modularity of
    switching between list and grid view for category catalog.
     */
    String getName();
    Fragment getFragment();
    CategoryDetailsInterface newInstance(String categoryName, ArrayList<Movie> movies);
}
```
Metode ovog sučelja implementiraju fragmenti `GridViewFragment` i `ListViewFragment`. Veliku ulogu u modularnosti ima `SettingsFragment` pošto se određeni tip fragmenta otvara ovisno o odabranoj postavki prikaza. Postavke se biraju putem kreiranih _radio buttona_, koji se instanciraju ovisno o količini modula za prikaz - preko liste objekata koji implementiraju sučelje za prikaz tih modularnih fragmenata dostupne u metodi `FragmentManagement`. U metodi `onResume` koristi `radioGroup.setOnCheckedChangeListener `koji u `SharedPreferences ` korištenjem _context_-a sprema informaciju koji fragment je potrebno prikazati. Zatim se u metodi `getDisplayMode` vraća taj fragment, koji se zatim putem sučelja `CategoryDetailsInterface` prikazuje u `MainActivity`.

```
public class SettingsFragment extends Fragment{
(...)
    public void onResume() {
        super.onResume();
        radioGroup = getActivity().findViewById(R.id.radio_gaga);
        CreateRadioButtons();

        radioGroup.setOnCheckedChangeListener(new RadioGroup.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(RadioGroup group, int checkedId) {
                View selectedButton = group.findViewById(checkedId);
                int radioId = radioGroup.indexOfChild(selectedButton);
                RadioButton btn = (RadioButton) group.getChildAt(radioId);
                String selection = (String) btn.getText();
                SharedPreferences.Editor editor = PreferenceManager.getDefaultSharedPreferences(getContext()).edit();
                editor.putString(SP_DISPLAY_MODE, selection);
                editor.apply();
            }
        });
    }
    private void FragmentManagment() {
        fragmentList = new ArrayList<CategoryDetailsInterface>();
        fragmentList.add(new GridViewFragment());
        fragmentList.add(new ListViewFragment());
    }

    private void CreateRadioButtons() {
        for (CategoryDetailsInterface frag : fragmentList) {
            RadioButton rbn = new RadioButton(getContext());
            rbn.setId(View.generateViewId());
            rbn.setText(frag.getName());
            radioGroup.addView(rbn);
        }
    }
    public static CategoryDetailsInterface getDisplayMode(Context context){
        SharedPreferences prefs = PreferenceManager.getDefaultSharedPreferences(context);
        String restoredText = prefs.getString(SP_DISPLAY_MODE, ListViewFragment.FRAG_NAME);
        if (restoredText == null)
            return null;
        if(restoredText.equals(ListViewFragment.FRAG_NAME))
            return new ListViewFragment();
        else if (restoredText.equals(GridViewFragment.FRAG_NAME))
            return new GridViewFragment();
        return null;
    }
}
```
Dio koda iz `MainActivity`-a vezan uz modularnost:
```
public void categoryClicked(String name, ArrayList<Movie> movies) {
CategoryDetailsInterface frag = SettingsFragment.getDisplayMode(this);
        if(frag == null)
            return;
        frag = frag.newInstance(name, movies);
        getSupportFragmentManager().beginTransaction().replace(R.id.fragment_container,
                (Fragment) frag).addToBackStack("gridLayout").commit();
}
```


# <a name="__RefHeading___Toc378_463963125"></a>Opis specifičnosti Azure App Service i SQL Server
Kako bismo uopće mogli koristiti našu  aplikaciju, potrebni su nam podaci. Kako se aplikacija vrti na mobilnom uređaju, potrebno je da isti budu odvojeni od glavne aplikacije kako ju ne bi usporavali. Za takav rad, potrebna nam je odvojena baza podataka te server za dohvaćanje i procesiranje istih. Servis za Cloud Computing firme "Microsoft" pod nazivom Azure nam je omogućio oba dvije funkcionalnosti. Podržana baza MSSQL je izuzetno intuitivna i vrlo laka za rad ukoliko ste upoznati sa vrlo dobro poznatom MySQL bazom. Za dohvaćanje tih podataka korištena je druga funkcionalnost, odnosno RESTful API. Pomoću GET I POST metoda, on služi kao posrednik između baze i same aplikacije. Naše trenutno iskustvo je relativno loše. Servis je vrlo spor i vrlo limitiran, no mi smo uzeli najjeftiniji plan plaćanja te je potrebno i tu činjenicu uzeti u obzir.

# <a name="__RefHeading___Toc432_463963125"></a>Web API i baza podataka

Web API se razvija na C# platformi (Microsoft Visual Studio 2017) koristeći Microsoft Azure App Service. Korištena je MS SQL baza podataka kreirana u Microsoft SQL Server Management Studio 2017, a kao host za bazu korišten je Microsoft Azure SQL Server. Servisi korišteni u dosadašnjoj fazi razvoja su:    

```
[HttpGet]
[Route("users/{id:int}")]    
GetUserById   
```
Metoda koja dohvaća korisnika iz baze prema prosljeđenom IDu, serializira sve njegove vrijednosti u JSON format i vraća ga kao odgovor.    
```
[HttpGet] 
[Route("users")]   
GetAllUsers    
```
Metoda koja dohvaća sve korisnike.    
```
[HttpPost]    
[Route("users/provjeri")]   
SaveName    
```
Metoda kojom se prihvaćaju podaci iz mobilne aplikacije u bazu koji se koriste u sljedećoj metodi.  
```
[HttpGet]    
[Route("users/provjeri")]  
ProvjeriKorisnika  
```
Metoda za provjeru korisnika u bazi. 
```
[HttpGet]   
[Route("sadrzaj/{id:int}")]   
GetMovieById   
```
Dohvaća film prema ID.
```
[HttpGet]   
[Route("sadrzaj")]   
GetAllMovies  
```
Dohvaća sve filmove.
```
[HttpGet]  
[Route("sadrzaj/dohvati_kategorije")]  
GetCategories
```   
Dohvaća kategorije filma.
```
[HttpGet]    
[Route("sadrzaj/dohvati_prema_kategoriji")]    
GetMoviesByCategory
```    
Dohvaća filmove prema kategoriji.
```
[HttpGet]     
[Route("sadrzaj/dohvati_kategorije_filmova")]     
GetCategoryMovies
```
Dohvaća sve filmove svih kategorija i ukupne ocjene svakog filma.
```
[HttpPost]    
[Route("feedback/spremi_ocjenu")]    
SaveMovieFeedback    
```
Metoda za slanje ocjene na server.
```
[HttpPost]    
[Route("feedback/spremi_komentar")]    
SaveMovieComment    
```
Metoda za slanje komentara na server.
```
[HttpGet]    
[Route("feedback/spremi_komentar")]    
DodajKomentar    
```
Metoda za spremanje komentara u bazu.
```
[HttpGet]    
[Route("feedback/spremi_ocjenu")]    
DodajRating   
```
Metoda za spremanje ocjene u bazu.
```
[HttpGet]    
[Route("feedback/provjeri_ocjenu")]    
ProvjeriRating
```    
Metoda za vraćanje status koda ovisno o korisnikovoj ocjeni filma.
```
[HttpGet]   
[Route("feedback/dohvati_komentare")]    
GetMovieComments
```    
Metoda za dohvaćanje komentara filma.
```
[HttpGet]   
[Route("feedback/dohvati_rating")]    
GetMovieRating
```   
Metoda za dohvaćanje ocjene filma.

Izvorni kod dostupan je na [linku](https://github.com/JodaVz/WatchMeServices.git).

# <a name="__RefHeading___Toc432_463963125"></a>Dijagram klasa

U nastavku je prikazan trenutni dijagram klasa, generiran u _Android Studiu_ pomoću SimpleUML _plugin_-a. _MainActivity_ je glavna aktivnost aplikacije - to je aktivnost u kojoj se socijalizira početni kod aplikacije te se iz nje pokreću sve ostale akcije, poput pozivanja sučelja, pokretanja fragmenta i drugih aktivnosti i slično. U ovoj aplikaciji ona implementira dva sučelja, _MoviesInterface_ i _MovieDetailsInterface_, a klasa _Movie_ je dio aktivnosti. Klasa _Movie_ služi za pohranu podataka o filmu, a njen dio je _MovieDetails_, fragment koji služi za prikaz detalja filma. Kao dio _MoviesInterface_ pojavljuje se _MovieViewPager_, fragment koji služi za početni prikaz filmova nakon što se otvori aplikacija. _MovieDetailsInterface_ je sučelje koje služi za prikaz ostalih elemenata aplikacije koji se preko tog sučelja pozivaju iz glavne aktivnosti _MainActivity_ - _MovieCategoryFragment_ koji se puni podacima pomoću _CategoryAdapter-_a te _GridViewFragment_ i _ListViewFragment_ koji se pune podacima pomoću _GridAdapter_-a i _LinearAdapter_-a. Posljednja dva fragmenta, _GridViewFragment_ i _ListViewFragment_ implementiraju modularno sučelje _CategoryDetailsInterface_ koje služi za prikaz tih fragmenata - prikazuje se jedan tip fragmenta, ovisno o korisnikovim preferencijama odabranima u postavkama aplikacije (_drawer menu - settings_).     
![Dijagram klasa](https://i.imgur.com/EhgxRw4.png)    
Slika 3. Dijagram klasa

# <a name="__RefHeading___Toc432_463963125"></a>Implementirane funkcionalnosti i testni podaci
Implementirane funkcionalnosti bit će prikazane uz pomoć ekrana aplikacije te uz opise zahtjeva funkcionalnosti. Testni podaci navedeni su u tablici ispod:

<table style="height: 67px; width: 159px;">
<tbody>
<tr style="height: 20px;">
<td style="width: 120px; height: 20px; text-align: left;">korisničko ime</td>
<td style="width: 39px; height: 20px; text-align: left;">test</td>
</tr>
<tr style="height: 26px;">
<td style="width: 120px; height: 26px; text-align: left;">lozinka</td>
<td style="width: 39px; height: 26px; text-align: left;">1</td>
</tr>
</tbody>
</table>

## Prijava korisnika
Omogućuje korisniku ulazak u aplikaciju putem korisničkog imena i lozinke. Registracija trenutno nije omogućena, stoga se za pristup aplikaciji (za testne svrhe) koriste podaci već upisani u bazu podataka. Ukoliko podaci nisu ispravni, pojavi se pop-up poruka da su upisani krivi login podaci.    
![Login](https://i.imgur.com/P7gkHRZ.png)    
Slika 4. Prijava korisnika    

Prijava korisnika implementirana je na način da je _LoginScreen_ aktivnost koja je postavljena kao početna aktivnost aplikacije. U toj aktivnosti u metodi `onClick` šalju se upisani podaci na bazu.
```
//Sending user input to webservice with POST
webServiceCaller.email = textEmail;
webServiceCaller.password = textPassword;
webServiceCaller.postUserLogin();
```
Zatim se u metodi `userLogin` primi povratna informacija putem web API te se korisniku dozvoli ulaz u aplikaciju ako su podaci ispravni, u suprotnom se ispiše poruka o neispravnosti podataka te je i dalje aktivan `login` zaslon.
```
//Manage webservice response; 200 user can enter, anything else and user cannot enter
        webServiceCaller.getUserLogin(new GetStatusCallback() {
            @Override
            public void onGetCode(int statusCode) {
                if (statusCode == 200) {
                    startActivity(intentLogin);
                } else {
                    Context context = getApplicationContext();
                    CharSequence text = "Krivi login podaci!";
                    int duration = Toast.LENGTH_SHORT;

                    Toast toast = Toast.makeText(context, text, duration);
                    toast.show();
                }
            }
        });
```
## Registracija korisnika
Omogućava korisniku registraciju na način da korisnik unese potrebne podatke te klikne na gumb Register. Nakon što administrator dovrši registraciju korisnika, korisnik se može ulogirati u aplikaciju.    
![registracija](https://i.imgur.com/fx7rezj.png)     
Slika 5. Registracija korisnika

Za registraciju također postoji zasebna aktivnost _RegisterScreen_. Radi na sličan način kao aktivnost za prijavu: korisnik upiše podatke, aktivnost u metodi `onClick` pošalje na server putem webservisa podatke te zaprimi odgovor je li korisnik registriran ili nije.

## Traka za highlight sadržaja i prikaz kataloga sadržaja
Traka za _highlight_ dostupna je na glavnom ekranu, na vrhu ekrana. Sadržaji se mogu mijenjati lijevo-desno (_swipe_), a prikazuje pet najbolje ocijenjenih filmova. Filtriranje najboljih pet implementirano je upitom nad bazom, odnosno, prilikom vraćanja svih filmova, oni su poredani prema ocjeni - oni s najboljim ocjenama su na početku liste te prvih pet čini TOP 5 filmova.     
Prikaz kataloga sadržaja omogućuje prikaz sadržaja na glavnom ekranu. Sadržaji se mogu unutar liste listati lijevo-desno (_swipe_), a liste sadržaja se izlistavaju na ekranu jedna ispod druge.    
![Prikaz kataloga](https://i.imgur.com/a8WRfWR.png)    
Slika 6. Prikaz kataloga sadržaja

Prikaz kataloga otvara se iz _drawer menu_-a u metodi `onNavigationItemSelected`.
```
 NavigationView navigationView = findViewById(R.id.nav_view);
        switch (item.getItemId()) {
            case R.id.nav_movie:
                getSupportFragmentManager().beginTransaction().replace(R.id.fragment_container,
                        new MovieViewPager()).commit();
                navigationView.setCheckedItem(R.id.nav_movie);
                break;
```
Zatim se pokreće `MovieCategoryFragment` koji u metodi `onCreateView` dobije podatke o određenoj kategoriji koju prikazuje.
```
public class MovieCategoryFragment extends Fragment {
//Getting data from selected category by getting arguments from bundle
onCreateView

//Creating bundle on new instance
MovieCategoryFragment

//Setting layoutManager and adapter on vertical recycle view for displaying movies
onActivityCreated

//Setting listener on MovieDetailsInterface
onAttach
}
```
_listener_ u metodi `onAttach` služi za otvaranje kataloškog prikaza filmova kada se klikne na ime kategorije. U metodi `onActivityCreated` postavlja se _layoutManager_ i `CategoryAdapter` koji popunjava vertikalni_ recyclerview_ za prikaz kategorija filmova.
```
public class CategoryAdapter extends RecyclerView.Adapter<CatMovieItemViewHolder> {
//Inflating category_movie_item xml
onCreateViewHolder

//Binding movie to its position in recycler view and setting listener to check if movie is selected
onBindViewHolder

//Returning size of list of movies
getItemCount
}
```
Dijelovi _recyclerview_-a su fragmenti` MovieViewPager`, koji prikazuju ime te listu filmova kategorije.
```
public class MovieViewPager extends Fragment {
//Inflating fragment_movies xml
onCreateView

//Setting adapter on view pager and filling container with categories
onResume

//Filling categoryFragContainer with MovieCategory(String catName, List<Movie> moviesInCategory) list
fillCategories

//Extracting movie image URL's from list of movies
public void FillWithUrls

//setting listener on MoviesInterface
onAttach
}
```
_listener_ u metodi `onAttach` služi za otvaranje prikaza detalja filma kada se klikne na sliku filma. Filmovi se u _recyclerview_-u pune  koji se pune `ViewPageAdapterom` uz pomoć `CatMovieItemViewHoldera`.
```
public class ViewPageAdapter extends PagerAdapter {
//Setting image to item in recycler view
instantiateItem

//Returning length of image URL's
getCount
}

public class CatMovieItemViewHolder extends RecyclerView.ViewHolder {
//Initializing text and image views. Setting toast to display title of selected movie
CatMovieItemViewHolder

//Binding title, id and cover photo of a movie to it's corresponding text and image views
bind
}
```

## Pokretanje sadržaja
Pokretanje sadržaja na ekranu, dostupan izbornik za upravljanje sadržajem. Implementacija ovog _playera_ čini poseban modul programa te je objašnjena u ranijem poglavlju ([link](https://github.com/JodaVz/air1815---watchme/wiki/Tehni%C4%8Dka-dokumentacija#opis-specifi%C4%8Dnosti-modula-mediaplayer)).     
![Pokretanje sadržaja](https://i.imgur.com/WZRyKlO.png)    
Slika 7. Pokretanje sadržaja

## Hamburger meni
Izbornik dostupan na svim ekranima (osim _login_ i _player_ ekrana) u gornjem lijevom kutu ili _swipe-right_ od lijevog ruba ekrana. Služi za pristupanje ekranu s prikazom kataloga sadržaja za filmove i TV serije (TV serije su za kasniju implementaciju) te postavkama aplikacije.    
![Hamburger meni](https://i.imgur.com/UOevhao.png)    
Slika 8. Hamburger meni

Hamburger meni dio je` MainActivity`-ja.
```
 //Setting navigation view
        Toolbar toolbar = findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        drawer = findViewById(R.id.drawer_layout);
        NavigationView navigationView = findViewById(R.id.nav_view);
        navigationView.setNavigationItemSelectedListener(this);

        final ActionBarDrawerToggle toggle = new ActionBarDrawerToggle(this, drawer, toolbar,
                R.string.navigation_drawer_open, R.string.navigation_drawer_close);
        drawer.addDrawerListener(toggle);
        toggle.syncState();
```
Preko hamburger menija može se pristupiti filmovima, TV serijama (u budućnosti) i postavkama.
```
//Opening new fragments on different item selection in navigation view
onNavigationItemSelected()
(...)
case R.id.nav_movie:(...)
case R.id.nav_settings:(...)

//By pressing back button on phone, drawer menu closes(if it's opened)
onBackPressed
```

## Prikaz detalja sadržaja
Prikaz, odnosno ekran koji se otvara kada korisnik u bilo kojem pregledu kataloga klikne na sliku odabranog filma. Prikazuje naslov filma, sliku, godinu izdavanja, ocjenu filma (_rating_), opis filma te komentare korisnika. Također, korisnik može ocijeniti film (samo jednom, ili _like _ili _dislike_) i ostaviti komentar. S ovog ekrana moguće je pokrenuti sadržaj klikom na sliku filma.    
![detaljiFilma](https://i.imgur.com/n5g5kjU.png)    
Slika 9. Prikaz detalja filma

Prikaz detalja filma sastoji se od nekoliko metoda koje su uz komentare navedene u nastavku.
```
public class MovieDetails extends Fragment {
//Inflating activity_movie_details xml
onCreateView

//Initializing text and item views and setting all the listeners
onResume

//Binding title, year, details, cover photo to a movie
bind

//Starting media player on the click of movie image
SetPlayerListener

//Expanding and shrinking details of the movie
SetViewMoreButtonListener

//Disabling user input after like is clicked and sending user input to webservice
SetLikeButtonListener

//Disabling user input after dislike is clicked and sending user input to webservice
SetDislikeButtonListener

//Setting a listener that disables comment button after user sends a comment
setCommentButtonListener

//This method confirms user post and writes data to database; returns code after finishing
getUserRating

//This method confirms user post and writes data to database; returns code after finishing
getUserComment

//Getting all comments from webservice for the chosen movie to display
getAllComments

//Pinging webservice to notify it about the currently selected movie
AzureSender

//Listening for webservice response on whether user liked, disliked or didn't do either on a current movie
AzureListener
}
```

## Postavke aplikacije, _Listview_ i _Gridview_ prikaz kataloga sadržaja prema kategoriji filma
Trenutno je u postavkama aplikacije dostupna samo postavka za odabir željenog prikaza kataloga filmova prema kategoriji. Aplikacija pamti postavljenu postavku prilikom ponovnog pokretanja aplikacije. Spomenuti katalog pokreće se klikom na ime kategorije u početnom prikazu svih kategorija.      
Na slici ispod prikazan je _Listview_ katalog. Prikazuje sliku filma, naziv, ocjenu te godinu izdavanja.    
![listview](https://i.imgur.com/pQIdFPC.png)     
Slika 10. _Listview_ prikaz kataloga    
Gridview je malo drugačiji od Listview-a i prikazuje samo sliku i naziv filma.    
![gridview](https://i.imgur.com/iG65mmR.png)     
Slika 11. _Gridview_ prikaz kataloga

Način prikazivanja filmova je sličan onom koji se koristi za prikaz kategorija i filmova na početnom ekranu. Nakon što sučelje iz modula prikaže odgovarajuć fragment, on se puni podacima iz svog adaptera: _listview_ pomoću `CatMovieItemVH_LV` (_ViewHolder_ za _recyclerview_ kojim se prikazuje lista filmova) i `LinearAdapter`-a i _gridview_ uz pomoć `GridAdapter`-a. Također je u svakom fragmentu omogućeno (postoji _listener_) da se klikom na sliku filma otvori prikaz detalja filma. U nastavku su prikazane metode `GridViewFragment`-a i `GridAdapter`-a (za _listview_ su metode gotovo iste ko i za raniji prikaz).

```
public class GridViewFragment extends Fragment implements CategoryDetailsInterface {
//Creating bundle for new instance
newInstance

//Getting arguments from bundle
onCreate

//Inflating grid_layout xml and setting grid adapter
onCreateView

//Extracting movie image URL's from list of movies
FillWithUrls

//Setting listener on MovieDetailsInterface
onAttach
}
```

```
public class GridAdapter extends BaseAdapter {
//getting number of elements
getCount

//Inflating layout, inflating one item in grid view and binding data to it
getView
}
```