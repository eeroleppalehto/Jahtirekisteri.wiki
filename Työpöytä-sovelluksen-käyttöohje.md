## Asennus

Ennen sovelluksen asennusta ja käyttöä tulee postgresql tietokanta olla asennettuna ja käynnissä.

### PosgreSQL-palvelimen asennus

Alla olevassa linkistä löydät asetukset joilla asentaa PostgreSQL-palvelimen:

[Asennus asetukset](https://github.com/TiViOpetus/hirviporukka/wiki/PostgreSQL:n-asentaminen)

#### Tietokannan luonti

(Alla olevat ohjeet olettavat, että pgAdmin 4 on käytössä)

Saat PostgreSQL-tietokannan sovelluksen käyttöön seuraavasti.

1. Luo PostgreSQL-tietokantaan uusi tietokanta. Uuden tietokannan luonti pgAdmin 4 toimii oikea klikkaamalla kohdasta Databases ja valitsemalla **Create -> Database...**
2. Definitions-välilehdellä valitse Encoding valikosta UTF8 ja Collation ja Character type valikoista Finnish_Finland.1252
3. SQL välilehden koodin tulisi muistuttaa seuraavaa:

```sql
CREATE DATABASE tietokannan_nimi
    WITH
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
```

4. Tämän jälkeen oikea klikkaa tietokannasta ja valitse **Query Tool**. Hae Jahtirekisteri-sovelluksen GitHub sivuilta viimeisin tietokannan luonti skripti **Releases** osiosta ja kopio sen teksti sisältö **Query Tool** koodieditoriin ja suorita se luodaksesi tietokannallesi skeema.
5. Seuraavaksi luo sovelluksen käyttämä käyttäjätunnus.
6. Käyttäjän luominen löytyy kohdasta **Login/Group Roles** klikkaamalla oikealla hiiren napilla ja valitsemalla **Create -> Login/Group Role...**
7. Lisää käyttäjälle salasana **Definitions**-välilehdeltä sekä **Privileges**- välilehdeltä salli sisäänkirjaantuminen lisäämällä **Can login?**-ominaisuus
8. SQL välilehden koodin tulisi muistuttaa seuraavaa:

```sql
CREATE ROLE "käyttäjänimi" WITH
	LOGIN
	NOSUPERUSER
	NOCREATEDB
	NOCREATEROLE
	INHERIT
	NOREPLICATION
	CONNECTION LIMIT -1;
```

9. Viimeiseksi anna luomallesi käyttäjätunnuksellesi oikeus luotuun tietokantaan oikea klikkaamalla tietokannan päältä ja valitsemalla **Grant Wizard...**-vaihtoehto.
10. **Object Selection**-välilehdellä valitse kaikki objektit vasemmasta yläkulmasta ja paina **Next**-painiketta
11. Seuraavaksi lisää käyttöoikeus ensiksi lisäämällä rivi oikeasta yläkulmasta (**+**-merkki). Tämän jälkeen valitse **Grantee** sarakkeesta luomasi käyttäjätunnus sekä **Privileges** sarakkeesta **All**-ruutu.
12. Paina **Next**-painiketta ja lopuksi vahvista käyttöoikeuden anto **Finish**-painikkeella

Käynnistäessäsi Jahtirekisteri-sovellusta ensimmäistä kertaa, sovellus kysyy palvelin asetuksia. Lisää **Tietokanta**-kenttään luomasi tietokannan nimi sekä **Käyttäjä** ja **Salasana** kenttiin lisää luomasi käyttäjätiedot.

### Sovelluksen asennus

Sovelluksen asennus onnistuu lataamalla sovelluksen uusin versio [Releases](https://github.com/eeroleppalehto/Jahtirekisteri/releases) osiosta. Lataa sovelluksen exe-tiedosto ja suorita se. Sovellus asentuu tietokoneellesi ja luo **Käynnistysvalikkoon** pikakuvakkeen sovellukselle.

## Alkutoimet

Kun avaat sovelluksen ensimmäistä kertaa, sinua pyydetään syöttämään tietokannan asetukset.

- **Palvelimen nimi**: Tietokantapalvelimen nimi tai IP-osoite, johon sovellus yrittää yhdistää.(Oletuksena localhost, jos tietokanta on asennettu omalle koneelle)
- **Port**: Tietokantapalvelimen portti, johon sovellus yrittää yhdistää.(Oletuksena 5432)
- **Tietokanta**: Tietokannan nimi, johon sovellus yrittää yhdistää. Laita tähän luomasi tietokannan nimi.
- **Käyttäjä**: Tietokannan käyttäjätunnus, jolla sovellus yrittää yhdistää tietokantaan. Laita tähän luomasi käyttäjätunnus.
- **Salasana**: Tietokannan käyttäjätunnuksen salasana, jolla sovellus yrittää yhdistää tietokantaan. Laita tähän luomasi käyttäjätunnuksen salasana.

Kun olet syöttänyt tiedot, voit testata yhteyden painamalla **Testaa yhteys**-painiketta. Jos yhteys onnistuu, paina **Tallenna**-painiketta. Jos yhteys ei onnistu, tarkista syöttämäsi tiedot ja yritä uudelleen. Voit muuttaa tietokannan asetuksia myöhemmin valitsemalla **Tietokanta**-valikosta "Palvelinasetukset...".

Ennen kuin voit alkaa syöttämään kaatoja, sinun tulee täyttää metsästysseuran tiedot. Tämä onnistuu valitsemalla "Ylläpito" välilehden. Täyttä seuran tiedot seuraavassa järjestyksessä:

1. Seura: Täytä seuran tiedot
2. Jäsen: Lisää seuran jäsenet. Alkuun kaikkia jäseniä ei tarvitse lisätä, mutta jäsenet jotka toimii seurueiden johtajina tulee lisätä.
3. Seurue: Lisää seuran seurueet. Seurueen johtajaksi tulee valita seuran jäsen.
4. Ryhmä: Lisää seuran ryhmät.
5. Loput Jäsenet: Lisää loput seuran jäsenet.
6. Jäsenyydet: Lisää seuran jäsenten jäsenyydet seurueisiin ja ryhmiin.

Viimeiseksi lisää "Luvat"-välilehdellä seuran luvat. Tämän jälkeen voit alkaa syöttämään kaatoja.

## Sovelluksen käyttö

### Yhteenveto-välilehti

Yhteenveto-välilehdellä näet kaksi taulukkoa, joissa on listattuna jaetut lihat ryhmittäin sekä ryhmien jäsen määrät ja osuudet. Taulukoiden tiedot päivittyvät sivun uudelleen latauksen yhteydessä, kun tietoja muokattu. Sivulla on myös sankey-kaavio, joka näyttää miten eaadot eläimittäin on jakautunut käytöille ja siitä eteenpäin miten lihat on jaettu joko ryhmittäin.

### Kaato-välilehti

Kaato-välilehdellä voit lisätä uusia kaatoja ja muokata olemassa olevia kaatoja. Lisättäessä kaatoa voit määritelle mihin käyttötarkoitukseen kaato menee. Mikäli haluat jakaa lihat ryhmien kesken valitse "Seurueelle"-vaihtoehto tai jos haluat jakaa lihat suoraan jäsenille niin valitse "Jäsenille"-vaihtoehto. Muita käyttötarkoituksia ovat "Hävitetään", "Seuralle" ja "Myyntiin". Käyttöliittymä antaa mahdollisuuden tehdä yhdelle kaadolle kaksi eri käyttötarkoitusta.

### Lihajako-välilehti

Tällä väliehdellä voit jakaa kaatoja joille on annettu käyttötarkoitukseksi "Seurueelle". Voit jakaa kaadon eri paloina.
Nämä vaihtoehdot ovat:

- Koko
- Puolikas
- Neljännes

Huomioi, että kaato ei välttämätte ei ole kokonaan annettu käyttöön. Tällöin kannattaa pitää huoli, että kaadon jakaminen on suhteessa käyttöön annettuun osuuteen. Sovellus ei tarkista tätä, joten käyttäjän tulee itse pitää huoli, ettei kaatoa ole jaettu yli käyttöön annetun osuuden.

### Jako jäsenille-välilehti

Tällä väliehdellä voit jakaa kaatoja joille on annettu käyttötarkoitukseksi "Jäsenille". Voit jakaa kaadon eri paloina.
Nämä vaihtoehdot ovat:

- Koko
- Puolikas
- Neljännes

Huomioi, että kaato ei välttämätte ei ole kokonaan annettu käyttöön. Tällöin kannattaa pitää huoli, että kaadon jakaminen on suhteessa käyttöön annettuun osuuteen. Sovellus ei tarkista tätä, joten käyttäjän tulee itse pitää huoli, ettei kaatoa ole jaettu yli käyttöön annetun osuuden.

### Luvat-välilehti

Luvat-välilehdellä voit lisätä ja muokata seuran lupia.

### Ylläpito-välilehti

Ylläpito-välilehdellä voit lisätä ja muokata seuran tietoja.
