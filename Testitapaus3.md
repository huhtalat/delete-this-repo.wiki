# Testitapaus 3:

## Testitapaus ID: TETA003
* Testitapauksen suunnittelija: Toni Huhtala
* Testitapauksen hyväksyjä: Toni Huhtala
* Luontipvm: 30.3.2017

## Päivityshistoria
* versio 0.1 - 30.3.2017 - Toni Huhtala - testitapaus luotu

## Testitapauksen kuvaus
Testataan, että tunnukset ovat käyttäjäkohtaisia

## Lähde testille
Testi suunniteltu [GUWUQ001](https://github.com/huhtalat/delete-this-repo/wiki/vaatimusmaarittely#tuotteen-yleisi%C3%A4-toiminnallisia-vaatimuksia-general-requirements)
* Vain omilla tunnuksilla voi kirjautua palveluun.

## Alkutilanne (Pre-state):
* Käyttäjätunnukset palveluun

## Testiaskeleet

| Askel | Odotettu tulos |
|:-:|:-:|
| 1. Kirjaudutaan palveluun | Kirjautuminen onnistuu ja etusivu aukeaa |
| 2. Toinen käyttäjä menee luomaan tunnukset ja yrittää muuttaa ensimmäisen käyttäjän tunnuksia | Käyttäjä2. ei voi muokata käyttäjä1:sen tietoja |
| 3. Käyttäjä2 kirjautuu ulos | uloskirjautuminen onnistuu |
| 4. Käyttäjä1 kirjautuu ulos | uloskirjautuminen onnistuu ja käyttäjätiedot pysyvät omina |

## Testin lopputilanne (End-State)
* Kaikki toimii odotetusti. Käyttäjä ei voi muuttaa toisten tietoja.

## Testin tulos (Pass/Fail Criteria):
* Pass: Käyttäjä ei voi muokata toisen henkilön tietoja.
* Fail: Käyttäjä voi muokata toisen henkilön tietoja.