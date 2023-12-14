## Asiakasvaatimukset

Asiakas on määritellyt seuraavat vaatimukset sovelluksen 2.0 versiolle:

- Sovelluksesta tulee olla Android versio
- Sovelluksen tiedot tulee olla tallennettu etä tietokantaan, jotta tietoja voidaan käyttää useammasta paikasta ja laitteesta
- Sovellukseen tulee rakentaa käyttäjähallinta, jotta voidaan määritellä keillä on oikeus tietojen muokkaamiseen ja katseluun.
- Sovelluksessa tulee olla mahdollisuus jakaa kaatojo myös jäsenten kesken.
- Työpöytä versioon tulee lisätä mahdollisuus vertailla kaatoja vuosittain.

## Perusarkkitehtuuri

Sovellukseen on valittu seuraava perusarkkitehtuuri täyttämään asiakasvaatimukset:

- Työpöytäsovellus PyQt5
- Android sovellus: React Native (expo)
- Tietokanta: PostgreSQL
- Palvelin: Express.js

### Työpöytäsovellus

Työpöytäsovellus on toteuteutettu Pythonin PyQt5 kirjastolla, jolla käyttöliittymä on rakennettu käyttäen QtDesigner ohjelmaa. Itse koodissa ui-tiedostot ladataan ja itse sovelukksen logiikka on toteutettu Pythonilla.

### Android sovellus

Android sovellus on toteutettu React Native kirjastolla, joka on asennettu expo:n avulla. Käyttöliittymän rakentamiseen käytetään React Native Paper kirjostoa, joka antaa valmiita, Material Desing 3 mukaisia komponentteja. Navigaatio sovelluksessa on toteutettu React Navigation kirjastolla. Palvelimelle kommunikointi on toteutettu Noden sisäänrakennetulla fetch paketilla.

### Tietokanta

Tietokanta on toteutettu PostgreSQL 14.0 versiolla.

### Palvelin

Palvelin on toteutettu Express.js kirjastolla. Palvelin kommunikoi tietokannan kanssa käyttäen Prisma ORM kirjastoa. Palvelin lähetää tietoa sovellukselle JSON muodossa REST API:n avulla. Datan validointiin käytetään Zod kirjastoa.
