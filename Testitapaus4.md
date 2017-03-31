# Testitapaus 4:

## Testitapaus ID: TETA004
* Testitapauksen suunnittelija: Toni Huhtala
* Testitapauksen hyväksyjä: Toni Huhtala
* Luontipvm: 30.3.2017

## Päivityshistoria
* versio 0.1 - 30.3.2017 - Toni Huhtala - testitapaus luotu

## Testitapauksen kuvaus
Vain ohjaaja pääse lisäämään ja muokkaamaan aikataulullisia päivämääriä

## Lähde testille
Testi suunniteltu [GURUQ008](https://github.com/huhtalat/delete-this-repo/wiki/vaatimusmaarittely#tuotteen-yleisi%C3%A4-toiminnallisia-vaatimuksia-general-requirements)
* Vain ohjaaja pääse lisäämään ja muokkaamaan aikataulullisia päivämääriä.

## Alkutilanne (Pre-state):
* Jokaisella arvioijalla tunnukset palveluun.

## Testiaskeleet

| Askel | Odotettu tulos |
|:-:|:-:|
| 1. Kirjaudutaan palveluun | Kirjautuminen onnistuu ja etusivu aukeaa |
| 2. Käyttäjä yrittää mennä aukaisemaan aikataulullisia päivämääriä | Vain ohjaaja voi muokata kyseisiä asioita palvelussa |

## Testin lopputilanne (End-State)
* Kaikki toimii odotetusti. Vain ohjaaja voi muokata aikataulullisia päivämääriä.

## Testin tulos (Pass/Fail Criteria):
* Pass: Vain ohjaaja voi muokata aikataulullisia päivämääriä.
* Fail: Kukaan ei voi muokata aikataulullisia päivämääriä tai jokin muu kuin ohjaaja voi muokata niitä.