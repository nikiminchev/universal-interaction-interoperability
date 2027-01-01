[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Arkkitehtuuriperiaatteet

**Tekoälyn avulla tuotettu konekäännös — ei riippumattomasti tarkastettu.** Laadukkaat ihmisten tekemät käännökset ja korjaukset ovat tervetulleita pull requestin kautta. Epäselvissä tapauksissa katso [englanninkielistä alkuperäistekstiä](../../PRINCIPLES.md); käännös ei muuta standardia.

1. Universaalisuus oletusarvoisesti, ei vasta nimenomaisten järjestelyjen perusteella.
2. Riippumattomuus käyttöjärjestelmistä, työpöytäympäristöistä, ikkunanhallintaohjelmista, syöttömenetelmistä, laitteista ja viestintäprotokollista.
3. Riippumattomuus sijainnista: paikallinen, etä-, virtualisoitu, hajautettu ja sisäkkäinen vuorovaikutus.
4. Saavutettavuus ja skaalautuminen oletusarvoisesti, olettamatta tiettyjä aisteihin liittyviä tai fyysisiä kykyjä.
5. Pikanäppäin- ja syöttöristiriitojen palautettavissa oleva ratkaiseminen käyttäjän hallinnassa aina, kun se on teknisesti mahdollista.
6. Tarkoitetun syötteen säilyttäminen; epäselvyydet on selvitettävä sen sijaan, että käyttäjän tarkoitus sivuutetaan hiljaisesti.
7. Yksittäisten ja keskenään vuorovaikuttavien virheiden sieto oletusarvoisesti.
8. Saavutettava turvallisuus: saavutettavuus ei saa edellyttää turvallisuuden heikentämistä; turvallisuus ei saa edellyttää saavutettavuudesta luopumista.
9. Todennuslaitteen riippumattomuus kohdelaitteesta oletusarvoisesti; suositaan kryptografista todistetta uudelleenkäytettävien salaisuuksien siirtämisen sijaan.
10. Jatkuva riippumaton haavoittuvuustestaus ihmisten sekä erilaisten perustuslaillisten ja muiden tekoälyjärjestelmien toimesta. Kirjataan epäonnistumiset, lieventämistoimet ja säännölliset uudelleenarvioinnit. Kattavuuden ei väitetä olevan tyhjentävä.

11. Riippumattomien vuorovaikutuskomponenttien eristäminen oletusarvoisesti, ei vasta nimenomaisten järjestelyjen perusteella. Tarkoituksellinen samanaikainen aktivointi on edelleen mahdollinen, kun siihen on nimenomainen lupa.

## Yleinen vaatimustenmukaisuuskriteeri

Järjestelmää, joka on salannut tietoa käyttäjältä, ei hyväksytä tätä standardia tukevaksi järjestelmäksi.

Englanninkielinen lähdeteksti:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Dynaamisen harmonian periaate

Yinistä ja yangista vaikutteita saanut periaate: vastakkaiset mutta toisilleen välttämättömät periaatteet eivät saisi oletusarvoisesti sulkea toisiaan pois; ne on sovitettava dynaamisesti yhteen olosuhteiden mukaan. Harmonia ei tarkoita tasavertaisuutta eikä pakollista kompromissia. Pyritään samanaikaiseen parantamiseen mahdollisuuksien mukaan. Harmoniaa ei saa käyttää oikeuksien tai turvallisuustakeiden mielivaltaisten loukkausten oikeuttamiseen.

## Pykälä 23 — Odota odottamatonta!

Mikään arkkitehtuuri tai testauskehys ei voi ennakoida kaikkia tulevia olosuhteita tai haavoittuvuuksia. Säilytetään avoimuus uusille mekanismeille, riippumattomalle kritiikille, muutoksille ja ennakoimattomille epäonnistumisille.

Nämä periaatteet ovat tutkimussitoumuksia, eivät lisäkohtia lisenssirajoituksiin.
