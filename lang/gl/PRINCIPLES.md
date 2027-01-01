[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Principios arquitectónicos

**Tradución automática con axuda da IA — pendente de revisión lingüística e técnica independente.** Calquera tradución humana de calidade ou corrección é benvida mediante unha pull request. En caso de dúbida, consulte o [orixinal en inglés](../../PRINCIPLES.md); esta tradución non modifica a especificación.

1. Universalidade por defecto, e non por previsión explícita.
2. Independencia respecto dos sistemas operativos, dos contornos de escritorio, dos xestores de xanelas, dos métodos de entrada, dos dispositivos e dos protocolos de comunicación.
3. Independencia respecto da localización: interacción local, remota, virtualizada, distribuída e aniñada.
4. Accesibilidade e axuste de escala por defecto, sen dar por supostas capacidades sensoriais ou físicas específicas.
5. Resolución reversible dos conflitos entre atallos e mecanismos de entrada, baixo o control da persoa usuaria, sempre que sexa tecnicamente posible.
6. Preservación da entrada que se pretende realizar; aclarar as ambigüidades en lugar de contravir a intención de forma silenciosa.
7. Tolerancia por defecto aos erros individuais e aos erros que interactúan entre si.
8. Seguridade accesible: a accesibilidade non debe esixir debilitar a seguridade; a seguridade non debe esixir sacrificar a accesibilidade.
9. Independencia por defecto do dispositivo de autenticación respecto do dispositivo de destino; preferir a proba criptográfica á transferencia de segredos reutilizables.
10. Probas de vulnerabilidades continuas e independentes realizadas por persoas e por diversos sistemas de IA constitucionais e doutros tipos. Rexistrar os fallos, as medidas de mitigación e as reavaliacións periódicas. Non se afirma que a cobertura sexa exhaustiva.

11. Illamento por defecto dos compoñentes independentes de interacción, e non por previsión explícita. A activación simultánea intencionada segue a ser posible cando se autoriza de forma explícita.

## Criterio xeral de conformidade

Non se acepta que un sistema que ocultase coñecementos á persoa usuaria sexa compatible con este estándar.

Texto de referencia en inglés:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Principio da harmonía dinámica

Inspirado no yin e no yang: os principios opostos pero mutuamente necesarios non deben excluírse entre si por defecto; deben conciliarse de forma dinámica segundo as circunstancias. A harmonía non implica igualdade nin un compromiso obrigatorio. Procurar unha mellora simultánea sempre que sexa posible. Non utilizar a harmonía para xustificar vulneracións arbitrarias dos dereitos ou das garantías de seguridade.

## Parágrafo 23 — Agardar o inesperado!

Ningunha arquitectura nin marco de probas pode anticipar todas as circunstancias ou vulnerabilidades futuras. Manter a apertura a novos mecanismos, á crítica independente, á revisión e aos fallos imprevistos.

Estes principios son compromisos de investigación, non restricións adicionais da licenza.
