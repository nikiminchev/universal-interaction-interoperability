[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Principios arquitectónicos

**Traducción automática mediante IA — sin revisión independiente.** Toda traducción humana de calidad o corrección es bienvenida mediante una pull request. En caso de ambigüedad, consúltese [el original en inglés](../../PRINCIPLES.md); la traducción no modifica la norma.

1. Universalidad por defecto, no mediante previsión expresa.
2. Independencia respecto de los sistemas operativos, los entornos de escritorio, los gestores de ventanas, los métodos de entrada, los dispositivos y los protocolos de comunicación.
3. Independencia de la ubicación: interacción local, remota, virtualizada, distribuida y anidada.
4. Accesibilidad y escalado por defecto, sin presuponer capacidades sensoriales o físicas determinadas.
5. Resolución reversible de conflictos de atajos y entrada, bajo el control del usuario siempre que sea técnicamente posible.
6. Preservación de la entrada intencionada; aclarar la ambigüedad en lugar de ignorar silenciosamente la intención.
7. Tolerancia por defecto a errores individuales y a errores que interactúan entre sí.
8. Seguridad accesible: la accesibilidad no debe exigir debilitar la seguridad; la seguridad no debe exigir sacrificar la accesibilidad.
9. Independencia por defecto del dispositivo de autenticación respecto del dispositivo de destino; preferir las pruebas criptográficas a la transferencia de secretos reutilizables.
10. Pruebas independientes y continuas de vulnerabilidades por seres humanos y diversos sistemas de IA constitucionales y de otros tipos. Registrar los fallos, las medidas de mitigación y las reevaluaciones periódicas. No se reivindica una cobertura exhaustiva.

11. Aislamiento por defecto de los componentes independientes de interacción, no mediante previsión expresa. La activación simultánea intencionada sigue siendo posible cuando se autoriza explícitamente.

## Criterio general de conformidad

No se acepta como compatible con esta norma un sistema que haya ocultado conocimientos al usuario.

Texto de referencia en inglés:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Principio de armonía dinámica

Inspirado en el yin y el yang: los principios opuestos pero mutuamente necesarios no deben excluirse por defecto; deben conciliarse dinámicamente según las circunstancias. La armonía no implica igualdad ni un compromiso obligatorio. Buscar mejoras simultáneas cuando sea posible. No utilizar la armonía para justificar vulneraciones arbitrarias de derechos o garantías de seguridad.

## Párrafo 23 — ¡Espera lo inesperado!

Ninguna arquitectura ni marco de pruebas puede anticipar todas las circunstancias o vulnerabilidades futuras. Mantener la apertura a nuevos mecanismos, críticas independientes, revisiones y fallos imprevistos.

Estos principios son compromisos de investigación, no restricciones adicionales de licencia.
