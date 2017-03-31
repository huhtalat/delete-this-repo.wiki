# Käyttötapaus 1

## Tunnusten luominen
Tässä käsitellään kuinka luoda tunnukset palveluun

### Laatija Toni Huhtala
 *30.3.2017 /Versio v0.9
 *Prosessi kuvataan mihin käyttötapaus kuuluu.
 *Esim. Asiakastietojen käsittelyprosessi

### Käyttäroolit kuvattuna
 *rooli 1 Opiskelija (kaikki oikeudet)
 *rooli 2 ohjaaja (kaikki oikeudet)
 *rooli 3 tilaaja (kaikki oikeudet)

### Ehdot
Kuvataan käyttötapauksen esiehdot, mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee. Mitä tulee olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus saadaan suoritettua.
 *Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeronsa järjestelmään salasanoineen. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne asiakkaalle.

### Käyttötapauksen kuvaus
 * 1 Sisäänkirjautuminen
 * 2 Etusivulla linkki, josta tehdä uudet tunnukset
 * 3 Sivulla täytetään kysytyt kohdat ja järjestelmä luo käyttäjälle uudet tunnukset ja salasanan
 * 4 Salasana saapuu sähköpostiin ja jälleenkirjautuminen uusilla tunnuksilla
 * 5 Järjestelmä tallentaa hyväksytyt osoitetiedot tietokantaan ja ilmoittaa käyttäjälle onnistumisestaan
 * 6 (P1)
 * 7 Järjestelmä antaa uuden salasanan sähköpostiin

### Poikkeukset
 *P1 Linkkiä salasanaan ei olla aktivoitu viikkoon mennessä, salasana poistuu käytöstä. Käyttäjä rekisteröityy uudelleen.
 *P2 Tunnuksia tehtäessä järjestelmä ilmoittaa sähköpostiosoitteen jo olevan käytössä. Järjestelmä lähettää uuden salasanan sähköpostiin.

### Lopputulos
Käyttäjä voi luoda uudet tunnukset, vaihtaa salasanan ja palauttaa sen.


# Käyttötapaus 2

## Opinnäytetyön arviointi
Yleinen kuvaus kuinka antaa arviointi sivuilla ja ohjeita

### Laatija Toni Huhtala
 * 30.3.2017
 * Prosessi kuvataan mihin käyttötapaus kuuluu.
 * Opinnäytetyön arviointi prosessi

### Käyttäjäroolit Kuvataan käyttötapauksen käyttäjäroolien oikeuksista
 * rooli 1 ohjaaja luku- ja kirjoitusoikeudet
 * rooli 2 vertainen luku- ja kirjoitusoikeudet
 * rooli 3 koulutusvastaava kaikki oikeudet

### Ehdot
 * Kuvataan käyttötapauksen ehdot, mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa.
 * Käsittelijä on kirjautuneena järjestelmään. Käsittelijä on syöttänyt asiakasnumeronsa. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus
 * 1 Arvioija kirjautuu järjestelmään.
 * 2 Hän menee Arvioi sivulle.
 * 3 Arvioija syöttää arvionsa työstä ja tallentaa tulokset (P1)
 * 4 Hän muuttaa annettua arviointia (P2)
 * 5 Hän jättää arvion antamatta

### Poikkeukset
 * P1 Järjestelmä varmistaa kysymällä arvioijalta. "haluatko muuttaa jo annettua arviointia?" Käyttäjä voi muokata vain omaa jätettyä arviointia.
 * P2 Sähköpostiin tulee muistutus jos arvioija unohtaa käydä antamassa arviointinsa. Aikavälinä on 2 viikkoa sähköpostin saamisesta.

### Käyttötiheys
Käyttötapausta kuvataan käyttötapauksen määriä tarkastellen. Muutoksia tehdään noin 1-5/päivittäin.

### Lopputulos
Varmistutaan jokaisen käyttäjän arvioista ja niiden muokkausmahdollisuudesta. Arviointien tarkastelu ja muuttaminen helpompaa. 