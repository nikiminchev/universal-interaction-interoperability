[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Mga prinsipyo sa arkitektura

**Awtomatikong gihubad kini sa tabang sa AI. Wala pa kini masusi sa mga independenteng tigsusi sa pinulongan ug sa teknikal nga sulod.** Dawaton namo ang maayong mga hubad nga gihimo sa mga tawo ug ang mga pagtul-id pinaagi sa pull request. Kon adunay kalainan sa kahulogan, ang [orihinal nga teksto sa Iningles](../../PRINCIPLES.md) maoy sundon. Walay giusab kining hubara sa teknikal nga espesipikasyon.

1. Ang katakos sa paglihok sa tanang kahimtang angay nga daan nang anaa sa sistema, bisan sa mga kaso nga walay tin-aw nga probisyon alang niini.
2. Ang interaksiyon dili angay nga magsalig sa mga operating system, desktop environment, window manager, pamaagi sa pagsulod sa datos, himan o protokol sa komunikasyon.
3. Dili angay nga magdepende sa lugar ang interaksiyon. Mahimo kini sa lokal nga himan, gikan sa layo, sa usa ka virtualized nga palibot, sa nagkalainlaing bahin sa usa ka distributed system o sulod sa laing interaksiyon.
4. Ang aksesibilidad ug ang katakos sa pag-usab sa gidak-on angay nga anaa na sa default nga mga setting. Ayaw hunahunaa daan nga ang tiggamit adunay piho nga katakos sa iyang mga igbalati o lawas.
5. Kon mahimo sa teknikal nga bahin, ang tiggamit maoy magbuot kon unsaon pagsulbad sa mga panagsumpaki nga may kalabotan sa mga shortcut ug sa pagsulod sa datos. Kinahanglan nga mabawi usab niya ang kausaban aron mabalik ang kanhing kahimtang.
6. Tipigi ang input nga gustong isulod sa tiggamit. Kon adunay dili klaro, pangayo og katin-awan imbes ibaliwala ang iyang tuyo nga wala siya mahibalo.
7. Sa default nga mga setting, ang sistema kinahanglang makapadayon sa paglihok bisan pag adunay tagsa-tagsa nga mga sayop o mga sayop nga makaapekto sa usag usa.
8. Ang mga pamaagi sa seguridad kinahanglang magamit sa tanan. Dili angay nga huyangon ang seguridad aron makab-ot ang aksesibilidad, ug dili usab angay nga isakripisyo ang aksesibilidad aron mapanalipdan ang seguridad.
9. Sa default nga kahimtang, ang himan nga gigamit sa pagpamatuod sa identidad dili magsalig sa himan nga gustong ma-access. Unaha ang paggamit sa kriptograpikong pamatuod (cryptographic proof) kay sa pagpadala sa sekretong impormasyon nga magamit pag-usab.
10. Ang mga tawo ug nagkalainlaing sistema sa AI, lakip ang mga sistemang gibase sa konstitusyon (Constitutional AI) ug uban pang matang sa AI, kinahanglang magpadayon sa independenteng pagsulay aron masuta ang mga kahuyang sa seguridad. Irekord ang mga kapakyasan, mga lakang sa pagpamenos sa risgo ug mga resulta sa regular nga pagsusi pag-usab. Wala kami mag-angkon nga nasakop sa mga pagsulay ang tanang posibilidad.

11. Sa default nga kahimtang, bulag sa usag usa ang mga independenteng bahin sa interaksiyon bisan pag walay tin-aw nga probisyon nga magbulag niini sa matag kaso. Kon adunay tin-aw nga pagtugot, mahimo gihapong tuyoon ang pagpaandar sa mga bahin sa samang higayon.

## Kinatibuk-ang sukdanan sa pagsunod

Ang sistema nga nagtago og kahibalo gikan sa tiggamit dili dawaton isip sistema nga nagsuporta niini nga sumbanan.

Orihinal nga teksto sa Iningles

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Prinsipyo sa panag-uyon nga mopahiangay sa kahimtang

Kini nga prinsipyo naggikan sa ideya sa yin ug yang. Kon duha ka prinsipyo ang magkasumpaki apan nagkinahanglan sa usag usa, dili angay nga awtomatikong isalikway ang usa tungod sa lain. Angay silang ipahiuyon sa usag usa samtang nag-usab ang kahimtang. Ang panag-uyon wala magpasabot nga kinahanglang managsama ang duha ka bahin o nga pugson sila sa pagkompromiso. Kon mahimo, pangita og paagi nga dungan nga mouswag ang duha ka bahin. Ayaw gamita ang panag-uyon aron hatagag katarongan ang paglapas sa mga katungod o mga garantiya sa seguridad sumala lang sa kaugalingong pagbuot.

## Parapo 23 — Dahoma ang wala damha!

Walay arkitektura o balangkas sa pagsulay nga makatagna sa tanang kahimtang o kahuyang nga mahimong motungha sa umaabot. Dawata uban sa abling hunahuna ang bag-ong mga mekanismo, independenteng pagsaway ug mga sugyot sa pag-usab. Pangandam sa wala damhang mga kapakyasan.

Kini nga mga prinsipyo mao ang among mga pasalig sa panukiduki. Wala kini magdugang og mga pagdili sa lisensiya.
