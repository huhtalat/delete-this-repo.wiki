# Testitapaus 2:

## Testitapaus ID: TETA002
* Testitapauksen suunnittelija: Toni Huhtala
* Testitapauksen hyväksyjä: Toni Huhtala
* Luontipvm: 30.3.2017

## Päivityshistoria
* versio 0.1 - 30.3.2017 - Toni Huhtala - testitapaus luotu

## Testitapauksen kuvaus
Suorituksia ei merkata ennen kuin opinnäytetyö on ladattu palveluun.

## Lähde testille
Testi suunniteltu [GUWUQ008](https://github.com/huhtalat/delete-this-repo/wiki/vaatimusmaarittely#tuotteen-yleisi%C3%A4-toiminnallisia-vaatimuksia-general-requirements)
*Suorituksia ei voi merkata ilman opinnäytetyötä, jottei voi huijata edistymisprosessia.

## Alkutilanne (Pre-state):
* Ei työtä palvelussa
* Tallennnettu eri muotoinen tiedosto kuin vaaditaan

## Testiaskeleet

| Askel | Odotettu tulos |
|:-:|:-:|
| 1. Kirjaudutaan palveluun | Kirjautuminen onnistuu ja etusivu aukeaa |
| 2. Suoritusten merkkaus | Ei voida merkata suorituksia, koska työtä ei ole ladattu vielä |
| 3. Laata muuta kuin kyseisen työn | Tiedosto menee perille ja ilmoitus onnistuneesta latauksesta |
| 4. Suorituksen merkkaaminen ja tallentaminen | Ei onnistu koska oikean muotoista tiedostoa ei ole sivulla |

## Testin lopputilanne (End-State)
* Kaikki toimii odotetusti, suoritusten merkkaaminen ei onnistu ilman oikea muotoista tiedostoa.

## Testin tulos (Pass/Fail Criteria):
* Pass: Suorituksia ei voi merkata ilman opinnäytetyötä.
* Fail: Suorituksia ei voi merkata vaikka sivuille ei ole laitettu mitään.