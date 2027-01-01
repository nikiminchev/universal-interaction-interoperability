[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Prinċipji arkitettoniċi

**Traduzzjoni awtomatika magħmula bl-għajnuna tal-intelliġenza artifiċjali — mingħajr verifika indipendenti.** Traduzzjonijiet umani ta’ kwalità għolja u korrezzjonijiet huma milqugħa permezz ta’ pull request. Hija meħtieġa b’mod partikolari reviżjoni minn kelliema nattivi. F’każ ta’ ambigwità, irreferi [għat-test oriġinali bl-Ingliż](../../PRINCIPLES.md); it-traduzzjoni ma tbiddilx l-istandard.

1. Universalità b’mod awtomatiku, mhux biss permezz ta’ dispożizzjoni espliċita.
2. Indipendenza mis-sistemi operattivi, l-ambjenti tad-desktop, il-maniġers tat-twieqi, il-metodi ta’ input, l-apparati u l-protokolli ta’ komunikazzjoni.
3. Indipendenza mill-post: interazzjoni lokali, remota, virtwalizzata, distribwita u mdaħħla f’interazzjonijiet oħra.
4. Aċċessibbiltà u aġġustament tal-iskala b’mod awtomatiku, mingħajr ma jiġu preżunti kapaċitajiet sensorji jew fiżiċi partikolari.
5. Riżoluzzjoni riversibbli tal-kunflitti bejn shortcuts tat-tastiera u l-input taħt il-kontroll tal-utent, kull fejn ikun teknikament possibbli.
6. Preservazzjoni tal-input maħsub mill-utent; tiċċara l-ambigwità minflok ma tinjora l-intenzjoni fis-skiet.
7. Tolleranza għall-iżbalji individwali u għall-iżbalji li jinteraġixxu bejniethom, b’mod awtomatiku.
8. Sigurtà aċċessibbli: l-aċċessibbiltà ma għandhiex titlob li tiddgħajjef is-sigurtà; is-sigurtà ma għandhiex titlob li tiġi ssagrifikata l-aċċessibbiltà.
9. L-indipendenza tal-apparat ta’ awtentikazzjoni mill-apparat fil-mira b’mod awtomatiku; tingħata preferenza lil prova kriptografika aktar milli lit-trasferiment ta’ sigrieti li jistgħu jerġgħu jintużaw.
10. Ittestjar kontinwu u indipendenti tal-vulnerabbiltajiet minn bnedmin u minn sistemi varji tal-intelliġenza artifiċjali, kostituzzjonali u oħrajn. Jiġu rreġistrati l-fallimenti, il-miżuri ta’ mitigazzjoni u r-rivalutazzjonijiet perjodiċi. Ma ssirx pretensjoni ta’ kopertura eżawrjenti.

11. Iżolament tal-komponenti indipendenti ta’ interazzjoni b’mod awtomatiku, mhux biss permezz ta’ dispożizzjoni espliċita. Attivazzjoni simultanja intenzjonata tibqa’ possibbli meta tkun awtorizzata b’mod espliċitu.

## Kriterju ġenerali ta’ konformità

Sistema li tkun ħbiet għarfien mill-utent ma tiġix aċċettata bħala sistema li tappoġġja dan l-istandard.

Test ta’ referenza bl-Ingliż:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Prinċipju tal-armonija dinamika

Ispirat mill-yin u l-yang: il-prinċipji opposti iżda meħtieġa għal xulxin ma għandhomx jeskludu lil xulxin b’mod awtomatiku; għandhom jiġu rrikonċiljati b’mod dinamiku skont iċ-ċirkostanzi. L-armonija ma timplikax ugwaljanza jew kompromess obbligatorju. Għandu jsir sforz għal titjib simultanju fejn possibbli. L-armonija ma għandhiex tintuża biex tiġġustifika ksur arbitrarju tad-drittijiet jew tal-garanziji tas-sigurtà.

## Paragrafu 23 — Stenna dak li mhux mistenni!

L-ebda arkitettura jew qafas ta’ ttestjar ma jista’ jipprevedi kull ċirkostanza futura jew vulnerabbiltà. Tinżamm il-ftuħ għal mekkaniżmi ġodda, kritika indipendenti, reviżjoni u fallimenti mhux previsti.

Dawn il-prinċipji huma impenji ta’ riċerka, mhux restrizzjonijiet addizzjonali tal-liċenzja.
