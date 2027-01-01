[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Arhitektūras principi

**Ar mākslīgā intelekta palīdzību veikts mašīntulkojums — nav neatkarīgi pārbaudīts.** Kvalitatīvi cilvēku tulkojumi un labojumi ir gaidīti, iesniedzot pull request. Neskaidrību gadījumā izmantojiet [angļu valodas oriģinālu](../../PRINCIPLES.md); tulkojums nemaina standartu.

1. Universalitāte pēc noklusējuma, nevis tikai ar īpaši paredzētiem pasākumiem.
2. Neatkarība no operētājsistēmām, darbvirsmas vidēm, logu pārvaldniekiem, ievades metodēm, ierīcēm un sakaru protokoliem.
3. Neatkarība no atrašanās vietas: lokāla, attālināta, virtualizēta, izkliedēta un ligzdota mijiedarbība.
4. Pieejamība un mērogošana pēc noklusējuma, nepieņemot noteiktas maņu vai fiziskās spējas.
5. Atgriezeniska īsinājumtaustiņu un ievades konfliktu risināšana lietotāja kontrolē, kur vien tas ir tehniski iespējams.
6. Lietotāja paredzētās ievades saglabāšana; neskaidrības noskaidrot, nevis nemanāmi ignorēt lietotāja nolūku.
7. Atsevišķu un savstarpēji mijiedarbojošos kļūdu tolerance pēc noklusējuma.
8. Pieejama drošība: pieejamība nedrīkst prasīt drošības vājināšanu; drošība nedrīkst prasīt atteikšanos no pieejamības.
9. Autentifikācijas ierīces neatkarība no mērķierīces pēc noklusējuma; dot priekšroku kriptogrāfiskam pierādījumam, nevis atkārtoti izmantojamu noslēpumu pārsūtīšanai.
10. Nepārtraukta, neatkarīga ievainojamību testēšana, ko veic cilvēki un dažādas konstitucionālās un citas mākslīgā intelekta sistēmas. Reģistrēt neveiksmes, riska mazināšanas pasākumus un periodiskus atkārtotus novērtējumus. Netiek apgalvots, ka aptvērums ir pilnīgs.

11. Neatkarīgu mijiedarbības komponentu izolācija pēc noklusējuma, nevis tikai ar īpaši paredzētiem pasākumiem. Apzināta vienlaicīga aktivizēšana joprojām ir iespējama, ja tā ir nepārprotami atļauta.

## Vispārējais atbilstības kritērijs

Sistēma, kura ir slēpusi zināšanas no lietotāja, netiek atzīta par sistēmu, kas atbalsta šo standartu.

Atsauces teksts angļu valodā:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Dinamiskās harmonijas princips

Iedvesmojoties no iņ un jaņ: pretēji, bet savstarpēji nepieciešami principi pēc noklusējuma nedrīkstētu viens otru izslēgt; tie dinamiski jāsaskaņo atbilstoši apstākļiem. Harmonija nenozīmē vienlīdzību vai obligātu kompromisu. Kur iespējams, tiekties pēc vienlaicīga uzlabojuma. Neizmantot harmoniju, lai attaisnotu patvaļīgus tiesību vai drošības garantiju pārkāpumus.

## 23. paragrāfs — Gaidi negaidīto!

Neviena arhitektūra vai testēšanas sistēma nevar paredzēt visus nākotnes apstākļus vai ievainojamības. Saglabāt atvērtību jauniem mehānismiem, neatkarīgai kritikai, pārskatīšanai un neparedzētām neveiksmēm.

Šie principi ir pētniecības saistības, nevis papildu licences ierobežojumi.
