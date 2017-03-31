# Testitapaus 1:

## Testitapaus ID: TETA001
* Testitapauksen suunnittelija: Toni Huhtala
* Testitapauksen hyväksyjä: Toni Huhtala
* Luontipvm: 30.3.2017

## Päivityshistoria
* versio 0.1 - 30.3.2017 - Toni Huhtala - testitapaus luotu

## Testitapauksen kuvaus
Suoritettujen kohtien raksittaminen ja sen näkyminen muille palvelun sisällä

## Lähde testille
Testi suunniteltu [ominaisuus1](https://github.com/huhtalat/delete-this-repo/wiki/Ominaisuus1)
* Kohtia pitää voida raksittaa opinnäytetyöarviointiprosessin edistymisen seuraamiseksi.

## Alkutilanne (Pre-state):
* Käyttäjätunnukset palveluun
* Versio opinnäytyöstä

## Testiaskeleet

| Askel | Odotettu tulos |
|:-:|:-:|
| 1. Kirjaudutaan palveluun | Kirjautuminen onnistuu ja etusivu aukeaa |
| 2. Lataa opinnäytetyön sivulle | Tiedosto tulee ja ilmoitus onnistuneesta latauksesta |
| 3. Suoritettujen kohtien raksittaminen ja tallentaminen | Raksitetut kohdat tallentuu ja tieto välittyy ohjaajalle |
| 4. Tieto ohjaajalla | Ohjaaja näkee raksitetut tiedot |
| 5. Ohjaaja keittää kupin kahvia onnistuneen palvelun käytön johdosta | Tyytyväinen käyttäjä |

## Testin lopputilanne (End-State)
* Kaikki toimii odotetusti, kohtien raksittaminen, tallentaminen ja niiden ilmentyminen ohjaajalle.

## Testin tulos (Pass/Fail Criteria):
* Pass: Tapahtumat tallentuu ja näkyy molemmille osapuolille.
* Fail: Tieto ei tallennu tai näy ohjaajalle tai opiskelijalle.