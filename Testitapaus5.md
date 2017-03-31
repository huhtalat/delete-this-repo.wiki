# Testitapaus 5:

## Testitapaus ID: TETA005
* Testitapauksen suunnittelija: Toni Huhtala
* Testitapauksen hyväksyjä: Toni Huhtala
* Luontipvm: 30.3.2017

## Päivityshistoria
* versio 0.1 - 30.3.2017 - Toni Huhtala - testitapaus luotu

## Testitapauksen kuvaus
Palvelua pystytään käyttämään mobiililaitteella

## Lähde testille
Testi suunniteltu [REC001](https://github.com/huhtalat/delete-this-repo/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* Myös mobiililaitteella voi käyttää palvelua.

## Alkutilanne (Pre-state):
* mobiililaite

## Testiaskeleet

| Askel | Odotettu tulos |
|:-:|:-:|
| 1. Mennään Jamkin arviointipalvelunsivuille | Sivu aukeaa |
| 2. Kirjaudutaan sisään | Kirjautuminen onnistuu normaalisti |
| 3. Palvelua käytetään normaalisti. Annetaan arviointeja, tarkastellaan muiden antamia arviointeja jne. | Palvelun käyttäminen onnistuu normaalisti |
| 4. Kirjaudutaan ulos | uloskirjautuminen onnistuu ja palvelu toimii normaalisti |

## Testin lopputilanne (End-State)
* Kaikki toimii odotetusti. Palvelua voidaan käyttää myös mobiililaitteella.

## Testin tulos (Pass/Fail Criteria):
* Pass: Palvelua voidaan käyttää mobiililaitteella.
* Fail: Palvelua ei voida käyttää mobiililaitteella tai palvelusta puuttuu ominaisuus mobiilialustalla.