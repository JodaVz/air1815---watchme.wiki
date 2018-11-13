# <a name="__RefHeading___Toc2951_1652726084"></a>1.Uvod

## <a name="__RefHeading___Toc382_463963125"></a>1.1.Svrha dokumenta

Svrha ovog dokumenta je davanje detaljnog opisa zahtjeva WatchMe mobilne aplikacije.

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

## <a name="__RefHeading___Toc390_463963125"></a>1.5.Pregled

Drugo poglavlje daje pregled o sustavskim funkcionalnostima i interakcijom našeg sustava sa drugima. Također daje pregled ERA modela baze podataka te  + + + + + + dijagrama.

# <a name="__RefHeading___Toc392_463963125"></a>2.Cjelokupan opis

## <a name="__RefHeading___Toc394_463963125"></a>2.1.Perspektiva produkta

Baza podataka mobilne aplikacije WatchMe pohranjuje ove informacije
* Korisničke podatke - uključuje osobne podatke korisnika kao i njihovu e-mail adresu te lozinku.
* Podatke o video sadržaju - uključuje podatke o filmu/seriji kao što su žanr, trajanje, godina, direktor, popis glumaca i ocijenu.
* Podatke watch liste -  sadrži filmove/serije koje je korisnik dodao u listu filmova/serija koje bi želio pogledati..

## <a name="__RefHeading___Toc396_463963125"></a>2.2.Funkcije produkta

Pri pokretanju aplikacije svakom je korisniku omogućen kataloški pregled video sadržajima. Odabirom na određeni sadržaj, otvara mu se prikaz sa detaljima na kojem je također moguće i pokrenuti odabrani sadržaj.
+++++++
ERA
+++++++

## <a name="__RefHeading___Toc398_463963125"></a>2.3.Karakteristike korisnika

Dvije su glavne vrste korisnika: administrator i korisnik. Korisnik može pregledavati i pretraživati video sadržaje, dobiti detaljne informacije o njima te gledati iste putem playera. Korisnik također može ocjenjivati i pisati komentare o video sadržajima. Administrator, uz ovlasti korisnika, može i dodavati/uređivati/brisati korisnike i video sadržaje te njihove detalje i komentare. 

## <a name="__RefHeading___Toc400_463963125"></a>2.4.Ograničenja

Mobilna aplikacija treba raditi na Android operacijskom sustavu minimalne verzije 5.1 (Lollipop) i koristiti MySQL bazu podataka. Pošto veličine i rezolucije ekrana nisu jednake na svim mobilnim uređajima, sukladno tome treba napraviti responzivan dizajn mobilne aplikacije. 
Internet veza je također jedno od ograničenja ove mobilne aplikacije.

## <a name="__RefHeading___Toc402_463963125"></a>2.5.Pretpostavke <span lang="hr-HR">i</span> <span lang="hr-HR">za</span><span lang="hr-HR">visnosti</span>

Pretpostavka je da će se aplikacija koristiti na mobilnim uređajima s Android operacijskim sustavom minimalne verzije 5.1 (Lollipop) i pristupom internetu. 

# <a name="__RefHeading___Toc403_1023113001"></a>3.Specifikacija zahtjeva

## <a name="__RefHeading___Toc404_463963125"></a>3.1.Zahtjevi eksternog sučelja

### <a name="__RefHeading___Toc406_463963125"></a>3.1.1.Korisničko sučelje

### <a name="__RefHeading___Toc408_463963125"></a>3.1.2.Sklopovsko sučelje

Aplikacija ne zahtjeva nikakvo dodatno sklopovlje.

### <a name="__RefHeading___Toc410_463963125"></a>3.1.3.Programsko sučelje

Aplikacija ne zahtjeva dodatan softver.

### <a name="__RefHeading___Toc412_463963125"></a>3.1.4.Komunikacijsko sučelje

Mobilni uređaji u sustavu (s aplikacijom) koriste istu bazu podataka. Na taj način sve promjene koje napravi jedan korisnik su vidljive i drugim korisnicima.

## <a name="__RefHeading___Toc414_463963125"></a>3.2.Obilježja sustava

### <a name="__RefHeading___Toc416_463963125"></a>3.2.1.Upravljanje korisnicima

#### <a name="__RefHeading___Toc418_463963125"></a>3.2.1.1.Uvod/svrha obilježja

<span lang="hr-HR">Administrator ima potpunu kontrolu nad svim korisnicima mobilne aplikacije. Može ih dodavati, uređivati i brisati. Također može dodavati, izmjenjivati i brisati uloge korisnika te njihove dozvole unutar aplikacije.</span>

#### <a name="__RefHeading___Toc418_463963125"></a>3.2.1.2.Funkcionalni zahtjevi

##### 3.2.1.2.1.Kataloški pregled sadržaja

##### 3.2.1.2.2.Detalji odabranog sadržaja

##### 3.2.1.2.3. Filtriranje sadržaja

##### 3.2.1.2.4.Watch lista 

##### 3.2.1.2.5.Implementacija video-playera
