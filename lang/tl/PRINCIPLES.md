[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Mga prinsipyo ng arkitektura

**Awtomatikong isinalin ang tekstong ito sa tulong ng AI. Hindi pa ito nasusuri ng mga independiyenteng tagasuri sa wika at teknolohiya.** Malugod naming tinatanggap ang mahuhusay na salin ng mga tao at mga pagwawasto sa pamamagitan ng pull request. Kung may pagkakaiba sa kahulugan, ang [orihinal na teksto sa Ingles](../../PRINCIPLES.md) ang masusunod. Walang binabago ang saling ito sa espesipikasyon.

1. Ang kakayahang gumana sa lahat ng sitwasyon ay dapat likas na bahagi ng sistema, kahit sa mga kasong walang tahasang probisyon para rito.
2. Hindi dapat nakadepende ang interaksiyon sa mga operating system, desktop environment, window manager, paraan ng pagpasok ng datos, aparato o protokol ng komunikasyon.
3. Hindi dapat nakatali sa lokasyon ang interaksiyon. Maaari itong maganap nang lokal, mula sa malayo, sa isang virtualized na kapaligiran, sa maraming bahagi ng isang distributed system o sa loob ng isa pang interaksiyon.
4. Dapat kasama sa mga default na setting ang aksesibilidad at ang kakayahang baguhin ang sukat. Huwag ipagpalagay na may partikular na kakayahang pandama o pisikal ang gumagamit.
5. Saanman posible sa teknikal na pananaw, dapat makontrol ng gumagamit kung paano lulutasin ang mga salungatan sa mga shortcut at pagpasok ng datos. Dapat din niyang maibalik ang dating kalagayan sa pamamagitan ng pagbawi sa ginawang pagbabago.
6. Panatilihin ang input na nilayon ng gumagamit. Kapag may kalabuan, humingi ng paglilinaw sa halip na balewalain ang layunin ng gumagamit nang hindi niya nalalaman.
7. Sa default na mga setting, dapat kayanin ng sistema ang mga pagkakamaling nangyayari nang hiwalay at ang mga pagkakamaling nakaaapekto sa isa’t isa.
8. Dapat magamit ng lahat ang mga hakbang sa seguridad. Hindi dapat kailangang pahinain ang seguridad para matiyak ang aksesibilidad, ni isakripisyo ang aksesibilidad para matiyak ang seguridad.
9. Bilang default, dapat independiyente ang aparatong ginagamit sa pagpapatunay ng pagkakakilanlan sa aparatong nais ma-access. Unahin ang paggamit ng kriptograpikong patunay kaysa sa pagpapadala ng lihim na impormasyong maaaring gamiting muli.
10. Ang mga tao at iba’t ibang sistema ng AI, kabilang ang mga nakabatay sa isang konstitusyon (Constitutional AI) at iba pang uri ng AI, ay dapat magsagawa ng tuloy-tuloy at independiyenteng mga pagsubok upang matukoy ang mga kahinaan sa seguridad. Itala ang mga kabiguan, mga hakbang sa pagbawas ng panganib at mga resulta ng pana-panahong muling pagsusuri. Hindi namin sinasabing saklaw ng mga pagsubok ang lahat ng posibilidad.

11. Bilang default, nakahiwalay sa isa’t isa ang mga independiyenteng bahagi ng interaksiyon, kahit walang tahasang probisyon para sa bawat kaso. Maaari pa ring sadyang paganahin nang sabay ang mga bahaging ito kapag may tahasang pahintulot.

## Pangkalahatang pamantayan sa pagsunod

Ang sistemang naglihim ng kaalaman sa gumagamit ay hindi kinikilalang sumusuporta sa pamantayang ito.

Orihinal na teksto sa Ingles

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Prinsipyo ng dinamikong pagkakatugma

Hango ang prinsipyong ito sa konsepto ng yin at yang. Kung magkasalungat ang dalawang prinsipyo ngunit kailangan nila ang isa’t isa, hindi dapat awtomatikong isantabi ang isa dahil sa isa pa. Dapat pag-ugnayin ang mga ito ayon sa nagbabagong kalagayan. Hindi nangangahulugan ang pagkakatugma na kailangang maging pantay ang dalawang panig o na sapilitan ang kompromiso. Hangga’t maaari, humanap ng paraan upang mapabuti nang sabay ang dalawang panig. Huwag gamiting katwiran ang pagkakatugma para sa di-makatwirang paglabag sa mga karapatan o mga garantiya sa seguridad.

## Talata 23 — Asahan ang hindi inaasahan!

Walang arkitektura o balangkas ng pagsubok na makapaghuhula sa lahat ng sitwasyon o kahinaang maaaring lumitaw sa hinaharap. Maging bukás sa mga bagong mekanismo, independiyenteng puna at pagbabago. Maghanda rin sa mga kabiguang hindi inaasahan.

Ang mga prinsipyong ito ay mga pangakong sinusunod namin sa pananaliksik. Hindi nagdaragdag ang mga ito ng mga paghihigpit sa lisensiya.
