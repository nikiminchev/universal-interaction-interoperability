[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Arhitektonska načela

**Strojni prijevod izrađen uz pomoć umjetne inteligencije — bez neovisne provjere.** Kvalitetni ljudski prijevodi i ispravci dobrodošli su putem pull requesta. U slučaju nejasnoća pogledajte [engleski izvornik](../../PRINCIPLES.md); prijevod ne mijenja standard.

1. Univerzalnost prema zadanim postavkama, a ne tek na temelju izričite odredbe.
2. Neovisnost o operacijskim sustavima, radnim okruženjima, upraviteljima prozora, načinima unosa, uređajima i komunikacijskim protokolima.
3. Neovisnost o lokaciji: lokalna, udaljena, virtualizirana, distribuirana i ugniježđena interakcija.
4. Pristupačnost i skaliranje prema zadanim postavkama, bez pretpostavljanja određenih osjetilnih ili tjelesnih sposobnosti.
5. Reverzibilno rješavanje sukoba tipkovničkih prečaca i unosa pod nadzorom korisnika, gdje god je to tehnički moguće.
6. Očuvanje unosa koji korisnik namjerava unijeti; razjasniti nejasnoće umjesto prešutnog zanemarivanja namjere.
7. Tolerancija pojedinačnih pogrešaka i pogrešaka koje međusobno djeluju prema zadanim postavkama.
8. Pristupačna sigurnost: pristupačnost ne smije zahtijevati slabljenje sigurnosti; sigurnost ne smije zahtijevati žrtvovanje pristupačnosti.
9. Neovisnost uređaja za autentifikaciju o ciljnom uređaju prema zadanim postavkama; dati prednost kriptografskom dokazu pred prijenosom tajnih podataka za višekratnu uporabu.
10. Kontinuirano neovisno ispitivanje ranjivosti koje provode ljudi i raznovrsni konstitucijski i drugi sustavi umjetne inteligencije. Bilježiti neuspjehe, mjere ublažavanja rizika i periodična preispitivanja. Ne tvrdi se da je obuhvat iscrpan.

11. Izolacija neovisnih komponenti interakcije prema zadanim postavkama, a ne tek na temelju izričite odredbe. Namjerna istodobna aktivacija ostaje moguća kada je izričito dopuštena.

## Opći kriterij sukladnosti

Sustav koji je prikrio znanje od korisnika ne prihvaća se kao sustav koji podržava ovaj standard.

Referentni tekst na engleskom jeziku:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Načelo dinamičke harmonije

Nadahnuto yinom i yangom: suprotstavljena, ali međusobno nužna načela ne bi se trebala isključivati prema zadanim postavkama; treba ih dinamički usklađivati ovisno o okolnostima. Harmonija ne podrazumijeva jednakost ni obvezan kompromis. Težiti istodobnom poboljšanju gdje je to moguće. Ne koristiti harmoniju za opravdavanje proizvoljnog kršenja prava ili sigurnosnih jamstava.

## Paragraf 23 — Očekuj neočekivano!

Nijedna arhitektura ni okvir za testiranje ne može predvidjeti sve buduće okolnosti ili ranjivosti. Zadržati otvorenost prema novim mehanizmima, neovisnoj kritici, reviziji i nepredviđenim neuspjesima.

Ova su načela istraživačke obveze, a ne dodatna licencna ograničenja.
