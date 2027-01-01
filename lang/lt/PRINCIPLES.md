[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Architektūriniai principai

**Dirbtinio intelekto (DI) sukurtas mašininis vertimas — nepriklausomai nepatikrintas.** Kokybiški žmonių vertimai ir pataisymai laukiami pateikiant pull request. Kilus neaiškumų, vadovaukitės [anglišku originalu](../../PRINCIPLES.md); vertimas standarto nekeičia.

1. Universalumas pagal numatytąją nuostatą, o ne tik esant aiškiai išreikštai specialiai nuostatai.
2. Nepriklausomumas nuo operacinių sistemų, darbalaukio aplinkų, langų tvarkyklių, įvesties metodų, įrenginių ir ryšio protokolų.
3. Nepriklausomumas nuo vietos: vietinė, nuotolinė, virtualizuota, paskirstyta ir įdėtinė sąveika.
4. Prieinamumas ir mastelio keitimas pagal numatytąją nuostatą, nedarant prielaidų apie konkrečius jutiminius ar fizinius gebėjimus.
5. Naudotojo kontroliuojamas ir grįžtamasis sparčiųjų klavišų bei įvesties konfliktų sprendimas, kai tik tai techniškai įmanoma.
6. Naudotojo numatytos įvesties išsaugojimas; dviprasmybes reikia išaiškinti, o ne tyliai nepaisyti ketinimų.
7. Pavienių ir tarpusavyje sąveikaujančių klaidų toleravimas pagal numatytąją nuostatą.
8. Prieinamas saugumas: prieinamumas neturi reikalauti silpninti saugumo; saugumas neturi reikalauti atsisakyti prieinamumo.
9. Autentiškumo patvirtinimo įrenginio nepriklausomumas nuo tikslinio įrenginio pagal numatytąją nuostatą; teikti pirmenybę kriptografiniam įrodymui, o ne pakartotinai naudojamų slaptų duomenų perdavimui.
10. Nuolatinis nepriklausomas pažeidžiamumų testavimas, kurį atlieka žmonės ir įvairios konstitucinės bei kitos DI sistemos. Registruoti nesėkmes, rizikos mažinimo priemones ir periodinius pakartotinius vertinimus. Neteigiama, kad aprėptis yra išsami.

11. Nepriklausomų sąveikos komponentų izoliavimas pagal numatytąją nuostatą, o ne tik esant aiškiai išreikštai specialiai nuostatai. Sąmoningas aktyvavimas vienu metu išlieka galimas, kai jis aiškiai leidžiamas.

## Bendrasis atitikties kriterijus

Sistema, kuri nuslėpė žinias nuo naudotojo, nepripažįstama šį standartą palaikančia sistema.

Referencinis tekstas anglų kalba:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Dinaminės harmonijos principas

Įkvėptas in ir jang: priešingi, bet vienas kitam būtini principai neturėtų iš esmės išskirti vienas kito; juos reikia dinamiškai derinti pagal aplinkybes. Harmonija nereiškia lygybės ar privalomo kompromiso. Jei įmanoma, siekti vienalaikio tobulėjimo. Harmonijos negalima naudoti savavališkiems teisių ar saugumo garantijų pažeidimams pateisinti.

## 23 paragrafas — Tikėkis netikėto!

Jokia architektūra ar testavimo sistema negali numatyti visų būsimų aplinkybių ar pažeidžiamumų. Išlikti atviriems naujiems mechanizmams, nepriklausomai kritikai, peržiūrai ir nenumatytoms nesėkmėms.

Šie principai yra mokslinių tyrimų įsipareigojimai, o ne papildomi licencijos apribojimai.
