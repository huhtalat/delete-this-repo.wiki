# Vaatimusmäärittely


## Sisällysluettelo

* [Johdanto]()
* [Palvelukuvaus]()
* [Vaatimusmäärittelytyön tilaaja]()
* [Vaatimusmäärittelyn toimittaja]()
* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdanto

Tehtävänä on luoda digitaalinen ratkaisu opinnäytetyön arviointiin. Vaatimusmäärittelyssä pohditaan ratkaisuun liittyviä asioita. Kyseisen tehtävän antoi Karo Saharinen. Karo tarvitsee vielä käyttöliittymän sivuille.


### Palvelukuvaus

Palvelun tehtävä on pystyä arvioimaan opinnäytetyö digitaalisesti. Tämä nykyinen käytäntö JAMKissa on jo vanha käytäntö. Palvelussa asiakas eli opiskelija lähettää opinnäytetyönsä sähköisenä. Koulutusvastaava esitarkistaa opinnäytetyön ja määrittelee korjattavat kohteet. Seurauksena opiskelija korjaa opinnäytetyön ja koulutusvastaava joko hyväksyy tai laittaa uuden korjauspyynnön. Kun opinnäytetyö on hyväksytty, siirrytään arviointiin. Arvioinnin tekijät ovat opiskelija (itseisarviointi), vertaisopiskelija (vertaisarvointi), koulutusvastaavan arviointi, tilaajan eli asiakkaan arviointi ja kahden opettajaohjaajan arvioinnit. Asteikkona pisteet ovat 1-5. Itseisarvioinnin ja vertaisen arviointi vastaisivat koulutusvastaavan arviointia. Koulutusvastaavalla, opettajaohjaajilla ja tilaajilla olisi yhtä suuri painotus arvioinnissa. Ohjelman päätavoite on olla selkeä, yksinkertainen, nopea ja tehokas. Aluksi opiskelija määrittää sidosryhmän koulutusvastaavan kanssa. Jokaiselle luodaan ID:t arviointia ja turvallisuutta varten. Arviointitaulukon lopussa olisi vain yksi kiinteä kenttä jonne voisi perustella arvioinnin. 

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen.

### Vaatimusmäärittelyn toimittaja

Toni Huhtala.

## Asiakastarina

Paavo Peruspetteri saa opinnäytetyönsä lähes valmiiksi (v0.99). Hän haluaa saada työnsä arviointiin. Paavo lähettää opinnäytetyönsä opinnäytetyöarviointijärjestelmään. Järjestelmä lähettää työn jokaiselle arvioijalle. He käyvät työn läpi ja antavat arvosansa. Paavo antaa vielä itselleen arvosanan työstään. Arvosanoista otetaan keskiarvo painotuksen mukaan.

## Sidosryhmät ja profiilikuvaukset

* https://github.com/huhtalat/delete-this-repo/wiki/Sidosryhm%C3%A4t-ja-profiilikuvaukset

## Asiakaspolku

Asiakaspolkukuva
* https://github.com/huhtalat/delete-this-repo/wiki/Asiakaspolku

## Yleiset käyttötapaukset (General Use Cases)

as

![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


## Tuotteen yleisiä toiminnallisia vaatimuksia (General Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GUWUQ001 | Vain Jamkin opiskelijatunnuksilla järjestelmään kirjautuminen | ominaisuus | Toni Huhtala | 
| GUWUQ002 | Opettaja voi kirjautua vain tunnuksilla sisään | ominaisuus | Toni Huhtala | 
| GUWUQ003 | Tilaaja voi kirjautua vain tunnuksilla sisään (hetkelliset tunnukset), jotka hän saa Jamkilta | ominaisuus | Toni Huhtala | 
| GUWUQ004 | Opiskelijalla mahdollisuus seurata prosessin etenemistä | ominaisuus | Toni Huhtala | 
| GUWUQ005 | Palveluun ei voida ladata liian isoa tiedostoa kerrallaan tai useaa tiedostoa | ominaisuus | Toni Huhtala |
| GUWUQ006 | Palvelu lähettää ilmoituksen muutoksesta | ominaisuus | Toni Huhtala |
| GUWUQ007 | Käyttäjä voi vaihtaa salasanansa | ominaisuus | Toni Huhtala |
| GURUQ008 | Vain ohjaaja pääse lisäämään ja muokkaamaan aikataulullisia päivämääriä | käyttöoikeudet | Toni Huhtala |
| GURUQ009 | Vain ohjaaja voi merkata työnn täysin valmiiksi | käyttöoikeudet | Toni Huhtala |
| GURUQ010 | Tilaajan antaessa lopullisen arvioinnin työstä häneltä katoaa käyttöoikeudet | käyttöoikeudet | Toni Huhtala |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REC001 | Palvelua pystyy käyttämään mobiililaitteella | muu vaatimus | Toni Huhtala | 
| REC002 | Palvelua tulee voida käyttää suomeksi, ruotsiksi, venäjäksi ja englanniksi | muu vaatimus | Toni Huhtala | 
| REC003 | Palvelun pitää toimia kaikilla selaimilla | muu vaatimus | Toni Huhtala | 
| REC004 | Palvelun tulee toimia koulun verkon ulkopuolella | muu vaatimus | Toni Huhtala | 
| REC005 | Käyttäjän tiedon muuttaminen ja lisääminen tulee näkyä muille oikeutetuille 120 sekunnin kuluessa | muu vaatimus | Toni Huhtala | 


### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| SAP001 | Palvelun tulee kestää rasitusta 500 samanaikaista käyttäjää | Suorituskyky | Toni Huhtala | 
| SAP002 | Palvelu ei saa hidastua samanaikaisista palveluun ladattavista tiedostoista eri käyttäjiltä | Suorituskyky | Toni Huhtala | 
| SAP003 | Palvelussa tulee riittää muistikapasiteettia 20 vuodeksi | Suorituskyky | Toni Huhtala | 


### Luotettavuus?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| JEE001 | Tietokanta tulee olla varmuuskopioitu | Luotettavuus | Ylläpitäjä | 
| JEE002 | Palvelussa ei saa olla mainoksia | Luotettavuus | Ylläpitäjä | 
| JEE003 | Palvelussa ei saa olla sinne kuulumatonta materiaalia | Luotettavuus | Ylläpitäjä | 


### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| ROH001 | HTTPS salaus | Tietoturva | Ylläpitäjä | 
| ROH002 | Tunnistautuminen | Tietoturva | Ylläpitäjä | 
| ROH003 | Palvelun ohjelmakoodin ja tietokannan välillä oltava suojattu yhteys | Tietoturva | Ylläpitäjä | 
| ROH004 | Tietojen kalastelua varten oltava suojakeino | Tietoturva | Ylläpitäjä | 
| ROH005 | DoS-hyökkäystä vastaan oltava suojakeinoja | Tietoturva | Ylläpitäjä | 
| ROH006 | CSRF-hyökkäyksiä vastaan oltava suojakeinoja | Tietoturva | Ylläpitäjä | 

### Käytettävyys

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| JEU001 | Päivitettävyys mahdollisuus | Käytettävyys | Toni Huhtala | 
| JEU002 | Monialustainen tuki | Käytettävyys | Toni Huhtala | 
| JEU003 | Dynaaminen rakenne | Käytettävyys | Toni Huhtala | 


## Palvelu MockUp-prototyyppi


Tässä yksinkertainen malli käyttöliittymästä. Asiakas luo tunnukset palveluun. Opettajilla on tunnukset valmiina.
Koulutusvastaava jakaa tunnukset opparintilaajalle.

[Palvelu MockUp-prototyyppi] (https://www.fluidui.com/editor/live/preview/p_pbSMmk1t3SQl6PsxFZNqXL3pukMBhupn.1487268091995)


## Tärkeimmät tunnistetut ominaisuudet (Features)

q

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 