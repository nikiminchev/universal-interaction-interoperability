[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Parimet e arkitekturës

**Përkthim automatik me ndihmën e inteligjencës artificiale (IA). Ende nuk i është nënshtruar një shqyrtimi të pavarur gjuhësor dhe teknik.** Mirëpresim përkthime cilësore të bëra nga njerëzit dhe korrigjime përmes një pull request. Në rast mospërputhjeje, përparësi ka [origjinali në anglisht](../../PRINCIPLES.md). Ky përkthim nuk e ndryshon specifikimin.

1. Universaliteti si parazgjedhje, jo vetëm kur parashikohet shprehimisht.
2. Pavarësia nga sistemet operative, mjediset e punës (desktop), menaxhuesit e dritareve, metodat e futjes së të dhënave, pajisjet dhe protokollet e komunikimit.
3. Pavarësia nga vendndodhja. Ndërveprimi mund të jetë vendor, në distancë, i virtualizuar, i shpërndarë ose i përfshirë brenda një ndërveprimi tjetër.
4. Qasshmëria dhe mundësia për të ndryshuar shkallën e paraqitjes si parazgjedhje, pa supozuar se përdoruesi ka aftësi të caktuara shqisore ose fizike.
5. Kudo ku është teknikisht e mundur, përdoruesi kontrollon zgjidhjen e konflikteve që lidhen me shkurtoret dhe futjen e të dhënave dhe mund ta zhbëjë zgjidhjen e zbatuar.
6. Të ruhet ajo që përdoruesi synon të fusë. Kur ka paqartësi, të sqarohet synimi i përdoruesit në vend që të shpërfillet pa dijeninë e tij.
7. Si parazgjedhje, tolerohen si gabimet e veçuara, ashtu edhe ato që ndikojnë te njëri-tjetri.
8. Siguri e qasshme. Qasshmëria nuk duhet të kërkojë dobësimin e sigurisë dhe as siguria nuk duhet të kërkojë sakrifikimin e qasshmërisë.
9. Si parazgjedhje, pajisja e autentikimit është e pavarur nga pajisja e synuar. Preferoni një provë kriptografike në vend që të transferoni të dhëna sekrete që mund të ripërdoren.
10. Testim i vazhdueshëm dhe i pavarur për të zbuluar cenueshmëri, nga njerëzit dhe nga sisteme të ndryshme të IA-së, si ato kushtetuese, ashtu edhe të tjerat. Të dokumentohen dështimet, masat për zbutjen e rreziqeve dhe rezultatet e rivlerësimeve periodike. Nuk pretendohet se testimi mbulon çdo rast.

11. Izolimi i përbërësve të pavarur të ndërveprimit si parazgjedhje, jo vetëm kur parashikohet shprehimisht. Aktivizimi i qëllimshëm i tyre në të njëjtën kohë mbetet i mundur kur autorizohet shprehimisht.

## Kriteri i përgjithshëm i përputhshmërisë

Një sistem që i ka fshehur njohuri përdoruesit nuk pranohet si sistem që e mbështet këtë standard.

Teksti i referencës në anglisht

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Parimi i harmonisë dinamike

Sipas idesë së yin-it dhe yang-ut, parimet e kundërta që kanë nevojë për njëri-tjetrin nuk duhet ta përjashtojnë njëri-tjetrin si parazgjedhje. Ato duhen harmonizuar në mënyrë dinamike sipas rrethanave. Harmonia nuk nënkupton barazi ose kompromis të detyrueshëm. Kur është e mundur, synoni përmirësimin e njëkohshëm në të dyja drejtimet. Mos e përdorni harmoninë për të justifikuar veprime arbitrare që shkelin të drejtat ose garancitë e sigurisë.

## Paragrafi 23 — Prisni të papriturën!

Asnjë arkitekturë ose kornizë testimi nuk mund të parashikojë të gjitha rrethanat ose cenueshmëritë e ardhshme. Qëndroni të hapur ndaj mekanizmave të rinj, kritikës së pavarur dhe rishikimit. Jini të përgatitur për dështime të paparashikuara.

Këto parime përcaktojnë angazhime kërkimore dhe nuk vendosin kufizime shtesë mbi licencën.
