[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Princípios arquitetónicos

**Tradução automática com recurso a IA — sem revisão independente.** Qualquer tradução humana de qualidade ou correção é bem-vinda através de um pull request. Em caso de ambiguidade, consultar [o original em inglês](../../PRINCIPLES.md); a tradução não altera a norma.

1. Universalidade por predefinição, e não por previsão expressa.
2. Independência relativamente a sistemas operativos, ambientes de trabalho, gestores de janelas, métodos de introdução de dados, dispositivos e protocolos de comunicação.
3. Independência da localização: interação local, remota, virtualizada, distribuída e aninhada.
4. Acessibilidade e redimensionamento por predefinição, sem pressupor capacidades sensoriais ou físicas específicas.
5. Resolução reversível de conflitos de atalhos e de introdução de dados, sob controlo do utilizador, sempre que tecnicamente possível.
6. Preservação dos dados que se pretende introduzir; esclarecer ambiguidades em vez de contrariar silenciosamente a intenção.
7. Tolerância por predefinição a erros individuais e a erros que interagem entre si.
8. Segurança acessível: a acessibilidade não deve exigir o enfraquecimento da segurança; a segurança não deve exigir o sacrifício da acessibilidade.
9. Independência, por predefinição, do dispositivo de autenticação relativamente ao dispositivo de destino; preferir provas criptográficas à transferência de segredos reutilizáveis.
10. Testes contínuos e independentes de vulnerabilidades realizados por seres humanos e por diversos sistemas de IA constitucionais e de outros tipos. Registar falhas, medidas de mitigação e reavaliações periódicas. Não se reivindica uma cobertura exaustiva.

11. Isolamento dos componentes independentes de interação por predefinição, e não por previsão expressa. A ativação simultânea intencional continua a ser possível quando expressamente autorizada.

## Critério geral de conformidade

Um sistema que tenha ocultado conhecimentos ao utilizador não é aceite como um sistema que suporta esta norma.

Texto de referência em inglês:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Princípio da harmonia dinâmica

Inspirado no yin e no yang: princípios opostos, mas mutuamente necessários, não devem excluir-se por predefinição; devem ser conciliados dinamicamente consoante as circunstâncias. A harmonia não implica igualdade nem compromisso obrigatório. Procurar melhorias simultâneas sempre que possível. Não utilizar a harmonia para justificar violações arbitrárias de direitos ou garantias de segurança.

## Parágrafo 23 — Espera o inesperado!

Nenhuma arquitetura ou metodologia de testes pode antecipar todas as circunstâncias ou vulnerabilidades futuras. Manter a abertura a novos mecanismos, a críticas independentes, a revisões e a falhas imprevistas.

Estes princípios são compromissos de investigação, não restrições adicionais de licenciamento.
