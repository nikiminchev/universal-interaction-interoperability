[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Architektonické princípy

**Strojový preklad vytvorený pomocou AI — bez nezávislého overenia.** Kvalitné ľudské preklady a opravy sú vítané prostredníctvom pull requestu. V prípade nejasností sa riaďte [anglickým originálom](../../PRINCIPLES.md); preklad nemení štandard.

1. Univerzálnosť v predvolenom nastavení, nie až na základe výslovného opatrenia.
2. Nezávislosť od operačných systémov, prostredí pracovnej plochy, správcov okien, metód zadávania, zariadení a komunikačných protokolov.
3. Nezávislosť od umiestnenia: lokálna, vzdialená, virtualizovaná, distribuovaná a vnorená interakcia.
4. Prístupnosť a škálovanie v predvolenom nastavení bez predpokladu konkrétnych zmyslových alebo telesných schopností.
5. Vratné riešenie konfliktov klávesových skratiek a vstupu pod kontrolou používateľa všade, kde je to technicky možné.
6. Zachovanie vstupu, ktorý používateľ zamýšľa zadať; objasňovať nejednoznačnosť namiesto tichého obchádzania zámeru.
7. Predvolená tolerancia jednotlivých aj vzájomne pôsobiacich chýb.
8. Prístupná bezpečnosť: prístupnosť nesmie vyžadovať oslabenie bezpečnosti; bezpečnosť nesmie vyžadovať obetovanie prístupnosti.
9. Predvolená nezávislosť autentifikačného zariadenia od cieľového zariadenia; uprednostňovať kryptografický dôkaz pred prenosom opakovane použiteľných tajných údajov.
10. Priebežné nezávislé testovanie zraniteľností ľuďmi a rôznymi konštitučnými aj inými systémami AI. Zaznamenávať zlyhania, opatrenia na zmiernenie rizík a pravidelné prehodnotenia. Úplné pokrytie sa netvrdí.

11. Izolácia nezávislých komponentov interakcie v predvolenom nastavení, nie až na základe výslovného opatrenia. Zámerná súčasná aktivácia zostáva možná, ak je výslovne povolená.

## Všeobecné kritérium zhody

Systém, ktorý pred používateľom zatajil poznatky, sa nepovažuje za systém podporujúci tento štandard.

Anglický referenčný text:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Princíp dynamickej harmónie

Inšpirované jin a jang: protikladné, ale vzájomne nevyhnutné princípy sa nemajú v predvolenom nastavení navzájom vylučovať; majú sa dynamicky zosúlaďovať podľa okolností. Harmónia neznamená rovnosť ani povinný kompromis. Usilovať sa o súčasné zlepšenie, kde je to možné. Nepoužívať harmóniu na ospravedlnenie svojvoľného porušovania práv alebo bezpečnostných záruk.

## Paragraf 23 — Očakávaj neočakávané!

Žiadna architektúra ani rámec testovania nemôže predvídať všetky budúce okolnosti alebo zraniteľnosti. Zachovávať otvorenosť voči novým mechanizmom, nezávislej kritike, revíziám a nepredvídaným zlyhaniam.

Tieto princípy sú výskumné záväzky, nie dodatočné licenčné obmedzenia.
