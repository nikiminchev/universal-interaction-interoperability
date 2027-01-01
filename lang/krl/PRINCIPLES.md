[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Arkkitehtuurin periaattehet

Versio 0.2.0 — 2026-12-12

> Tämä on AI:n tekemä konekiännöksen luonnos. Kielellistä eikä teknistä riippumatonta tarkistusta ole vielä tehty. [Englanninkielini alkuperäisteksti](../../PRINCIPLES.md) on vertailun pohjana. Karjalan kielen tuntijoijen korjaukset ollah tervetullehet pull requestin kautta.

1. Yleisyš on oletukšena eikä erikšen järještettävä ominaišuš.
2. Riippumattomuus käyttöjärjestelmistä, työpöyistä, ikkunanhallintaohjelmista, syöttötavoista, laittehista ta viestintäprotokollista.
3. Riippumattomuus paikasta: paikallini, etäinen, virtualisoitu, hajautettu ta sisäkkäini vuorovaikutus.
4. Saavutettavuus ta mittakaavan muuttamini oletukšena, ilman oletusta tietyistä aistien tahi ruumiin kyvyistä.
5. Käyttäjä hallitsee pikakomentoijen ta syötön ristiriitojen ratkaisua; ratkaisu voitais peruuttoa aina kun se on teknisesti mahollista.
6. Säilytetäh se syöttö, jonka käyttäjä tarkoitti; epäselvä tarkoitus selvitetäh eikä korvata hiljaisuudessa toisella.
7. Oletukšena kestävyys yksittäisille virheille ta virheille, jotka vaikuttavat toine toiseh.
8. Saavutettava turvallisuus: saavutettavuus ei šua vaatie turvallisuuden heikentämistä eikä turvallisuus saavutettavuuen menettämistä.
9. Tunnistamislaitteen riippumattomuus kohdelaittehesta oletukšena; kryptografista todistusta (cryptographic proof) käytetäh mieluummin kun uuvelleh käytettävien salaisuuksien siirtämistä.
10. Ihmiset ta erilaiset konstitutionaaliset sekä muut AI-järjestelmät tutkitah jatkuvasti ta riippumattomasti haavoittuvuuksia. Kirjatah epäonnistumiset, riskien vähentämistoimet ta määräaikaiset uuvelleh arvioinnit. Ei väitetä, jotta tutkimus kattais kaiken.
11. Riippumattomat vuorovaikutuksen osat erotetah toisistah oletukšena eikä vain erikšen järjestämällä. Useita osia voipi tietoisesti aktivoija yhtä aikaa, kun siihen on annettu selvä lupa.

## Yleini vaatimustenmukaisuuen ehto

Järjestelmyä, joka on salannu käyttäjältä tietoa, ei hyväksytä tämän standardin mukaseksi.

Englanninkielini alkuperäisteksti:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Muuttuvan sopusoinnun periaate

Yin ta yang ovat esikuvana: vastakkaiset, vain toisih nähteh tarpehelliset periaattehet ei oletukšena šaisi sulkie toine toista pois. Ne sovitetah yhteen muuttuvien olojen mukah. Sopusointu ei tarkoita yhtäsuuruutta eikä pakollista kompromissia. Ečitäh yhtäaikaista parannusta aina kun šuatetah. Sopusointua ei šua käyttie oikeuksien tahi turvallisuustakeitten mielivaltaisen rikkomisen perusteluna.

## Pykälä 23 — Vuota vuottamatonta!

Mikään arkkitehtuuri tahi testausjärjestelmä ei voi ennakoija kaikkia tulevia oloja tahi haavoittuvuuksia. Ollah avoimina uusille mekanismeille, riippumattomalle kritiikille, uuvelleh katsomiselle ta ennakoimattomille epäonnistumisille.

Nämä periaattehet ollah tutkimuksen sitoumuksia, eivät lisenssin lisärajoituksia.
