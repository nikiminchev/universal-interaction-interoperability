[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Arhitekturna načela

**Strojni prevod, izdelan s pomočjo umetne inteligence — brez neodvisnega preverjanja.** Kakovostni človeški prevodi in popravki so dobrodošli prek pull requesta. Ob nejasnostih glejte [angleški izvirnik](../../PRINCIPLES.md); prevod ne spreminja standarda.

1. Univerzalnost privzeto, ne šele na podlagi izrecne določbe.
2. Neodvisnost od operacijskih sistemov, namiznih okolij, upravljalnikov oken, načinov vnosa, naprav in komunikacijskih protokolov.
3. Neodvisnost od lokacije: lokalna, oddaljena, virtualizirana, porazdeljena in ugnezdena interakcija.
4. Dostopnost in spreminjanje merila privzeto, brez predpostavljanja določenih čutnih ali telesnih zmožnosti.
5. Reverzibilno reševanje sporov med bližnjicami in vnosom pod nadzorom uporabnika, kjer je to tehnično mogoče.
6. Ohranjanje vnosa, ki ga uporabnik namerava vnesti; razjasnitev dvoumnosti namesto tihega zanemarjanja namena.
7. Privzeta toleranca posameznih napak in napak, ki medsebojno učinkujejo.
8. Dostopna varnost: dostopnost ne sme zahtevati oslabitve varnosti; varnost ne sme zahtevati žrtvovanja dostopnosti.
9. Privzeta neodvisnost naprave za avtentikacijo od ciljne naprave; prednost kriptografskemu dokazu pred prenosom skrivnosti za večkratno uporabo.
10. Neprekinjeno neodvisno preizkušanje ranljivosti, ki ga izvajajo ljudje in različni ustavni ter drugi sistemi umetne inteligence. Beleženje neuspehov, ukrepov za ublažitev tveganj in rednih ponovnih ocen. Ne zatrjuje se popolna pokritost.

11. Izolacija neodvisnih komponent interakcije privzeto, ne šele na podlagi izrecne določbe. Namerna sočasna aktivacija ostaja mogoča, kadar je izrecno dovoljena.

## Splošno merilo skladnosti

Sistem, ki je uporabniku prikril znanje, ni sprejet kot sistem, ki podpira ta standard.

Referenčno besedilo v angleščini:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Načelo dinamične harmonije

Po navdihu jina in janga: nasprotujoča si, vendar medsebojno nujna načela se privzeto ne bi smela izključevati; dinamično jih je treba usklajevati glede na okoliščine. Harmonija ne pomeni enakosti ali obveznega kompromisa. Kjer je mogoče, si prizadevati za sočasno izboljšanje. Harmonije ne uporabljati za upravičevanje samovoljnih kršitev pravic ali varnostnih jamstev.

## Paragraf 23 — Pričakuj nepričakovano!

Nobena arhitektura ali okvir preizkušanja ne more predvideti vseh prihodnjih okoliščin ali ranljivosti. Ohranjati odprtost za nove mehanizme, neodvisne kritike, revizije in nepredvidene neuspehe.

Ta načela so raziskovalne zaveze, ne dodatne licenčne omejitve.
