[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Arhitektuurilised põhimõtted

**Tehisintellekti abil loodud masintõlge — sõltumatult kontrollimata.** Kvaliteetsed inimtõlked ja parandused on oodatud pull request’i kaudu. Ebaselguse korral lähtuge [ingliskeelsest originaalist](../../PRINCIPLES.md); tõlge ei muuda standardit.

1. Universaalsus vaikimisi, mitte üksnes sõnaselge meetme alusel.
2. Sõltumatus operatsioonisüsteemidest, töölauakeskkondadest, aknahalduritest, sisestusmeetoditest, seadmetest ja sideprotokollidest.
3. Sõltumatus asukohast: kohalik, kaug-, virtualiseeritud, hajutatud ja pesastatud interaktsioon.
4. Ligipääsetavus ja skaleerimine vaikimisi, eeldamata kindlaid sensoorseid või füüsilisi võimeid.
5. Klahvikombinatsioonide ja sisestuse konfliktide lahendamine kasutaja kontrolli all ning tagasipöörataval viisil, kus see on tehniliselt võimalik.
6. Kavandatud sisendi säilitamine; mitmetähenduslikkus tuleb selgitada, mitte kasutaja kavatsust vaikimisi eirata.
7. Üksikute ja vastastikku mõjuvate vigade taluvus vaikimisi.
8. Ligipääsetav turvalisus: ligipääsetavus ei tohi nõuda turvalisuse nõrgendamist; turvalisus ei tohi nõuda ligipääsetavusest loobumist.
9. Autentimisseadme sõltumatus sihtseadmest vaikimisi; eelistada krüptograafilist tõendit taaskasutatavate saladuste edastamisele.
10. Pidev sõltumatu haavatavuste testimine inimeste ning mitmesuguste konstitutsiooniliste ja muude tehisintellektisüsteemide poolt. Dokumenteerida ebaõnnestumised, leevendusmeetmed ja korrapärased kordushindamised. Ammendavat katvust ei väideta.

11. Sõltumatute interaktsioonikomponentide isoleerimine vaikimisi, mitte üksnes sõnaselge meetme alusel. Tahtlik samaaegne aktiveerimine jääb võimalikuks, kui see on sõnaselgelt lubatud.

## Üldine vastavuskriteerium

Süsteemi, mis on kasutaja eest teadmisi varjanud, ei aktsepteerita seda standardit toetava süsteemina.

Ingliskeelne lähtetekst:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Dünaamilise harmoonia põhimõte

Inspireeritud yin’ist ja yang’ist: vastandlikud, kuid vastastikku vajalikud põhimõtted ei tohiks teineteist vaikimisi välistada; neid tuleb oludest lähtuvalt dünaamiliselt ühitada. Harmoonia ei tähenda võrdsust ega kohustuslikku kompromissi. Võimaluse korral püütakse saavutada samaaegset paranemist. Harmooniat ei tohi kasutada õiguste või turvatagatiste meelevaldse rikkumise õigustamiseks.

## Paragrahv 23 — Oota ootamatut!

Ükski arhitektuur ega testimisraamistik ei suuda ette näha kõiki tulevasi asjaolusid või haavatavusi. Säilitada avatus uutele mehhanismidele, sõltumatule kriitikale, muudatustele ja ettenägematutele ebaõnnestumistele.

Need põhimõtted on uurimistööga seotud kohustused, mitte täiendavad litsentsipiirangud.
