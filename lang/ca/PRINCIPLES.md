[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Principis arquitectònics

**Traducció automàtica amb ajuda de la IA — pendent de revisió lingüística i tècnica independent.** Tota traducció humana de qualitat o correcció és benvinguda mitjançant una pull request. En cas de dubte, consulteu l'[original en anglès](../../PRINCIPLES.md); aquesta traducció no modifica l'especificació.

1. Universalitat per defecte, i no per previsió explícita.
2. Independència respecte dels sistemes operatius, els entorns d'escriptori, els gestors de finestres, els mètodes d'entrada, els dispositius i els protocols de comunicació.
3. Independència respecte de la ubicació: interacció local, remota, virtualitzada, distribuïda i imbricada.
4. Accessibilitat i ajust d'escala per defecte, sense pressuposar capacitats sensorials o físiques determinades.
5. Resolució reversible dels conflictes entre dreceres i mecanismes d'entrada, sota el control de l'usuari, sempre que sigui tècnicament possible.
6. Preservació de l'entrada que l'usuari pretén fer; cal aclarir les ambigüitats en lloc d'ignorar la intenció de manera silenciosa.
7. Tolerància per defecte als errors individuals i als errors que interactuen entre si.
8. Seguretat accessible: l'accessibilitat no ha d'exigir afeblir la seguretat; la seguretat no ha d'exigir sacrificar l'accessibilitat.
9. Independència per defecte del dispositiu d'autenticació respecte del dispositiu de destinació; cal preferir la prova criptogràfica a la transferència de secrets reutilitzables.
10. Proves de vulnerabilitats contínues i independents, efectuades per persones i per diversos sistemes d'IA constitucionals i d'altres tipus. Cal registrar les fallades, les mesures de mitigació i les reavaluacions periòdiques. No es reivindica una cobertura exhaustiva.
11. Aïllament per defecte dels components d'interacció independents, i no per previsió explícita. L'activació simultània intencionada continua sent possible quan s'autoritza explícitament.

## Criteri general de conformitat

No s'accepta que un sistema que hagi ocultat coneixements a l'usuari sigui compatible amb aquest estàndard.

Text de referència en anglès:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Principi de l'harmonia dinàmica

Inspirat en el yin i el yang: els principis oposats però mútuament necessaris no s'han d'excloure entre si per defecte; s'han de conciliar dinàmicament segons les circumstàncies. L'harmonia no implica igualtat ni un compromís obligatori. Cal cercar una millora simultània sempre que sigui possible. No s'ha d'utilitzar l'harmonia per justificar vulneracions arbitràries dels drets o de les garanties de seguretat.

## Paràgraf 23 — Espereu l'inesperat!

Cap arquitectura ni marc de proves pot anticipar totes les circumstàncies o vulnerabilitats futures. Cal mantenir l'obertura a nous mecanismes, a la crítica independent, a la revisió i a les fallades imprevistes.

Aquests principis són compromisos de recerca, no restriccions addicionals de la llicència.
