[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Principes architecturaux

**Traduction automatique réalisée à l’aide de l’IA — non vérifiée de manière indépendante.** Toute traduction humaine de qualité ou correction est bienvenue par pull request. En cas d’ambiguïté, consulter [l’original anglais](../../PRINCIPLES.md) ; la traduction ne modifie pas la norme.

1. Universalité par défaut plutôt que par disposition explicite.
2. Indépendance vis-à-vis des systèmes d'exploitation, des environnements de bureau, des gestionnaires de fenêtres, des méthodes de saisie, des appareils et des protocoles de communication.
3. Indépendance vis-à-vis du lieu : interactions locales, distantes, virtualisées, distribuées et imbriquées.
4. Accessibilité et mise à l'échelle par défaut, sans présupposer de capacités sensorielles ou physiques particulières.
5. Résolution réversible des conflits de raccourcis et de saisie, sous le contrôle de l'utilisateur, dans la mesure du possible sur le plan technique.
6. Préservation de la saisie voulue ; clarifier les ambiguïtés plutôt que de passer outre l'intention sans avertissement.
7. Tolérance aux erreurs individuelles et aux erreurs qui interagissent entre elles, par défaut.
8. Sécurité accessible : l'accessibilité ne doit pas nécessiter d'affaiblir la sécurité ; la sécurité ne doit pas imposer de sacrifier l'accessibilité.
9. Indépendance par défaut du dispositif d'authentification vis-à-vis du dispositif cible ; préférer une preuve cryptographique au transfert de secrets réutilisables.
10. Tests de vulnérabilité indépendants et continus par des humains et divers systèmes d'IA constitutionnels ou autres. Consigner les échecs, les mesures d'atténuation et les réévaluations périodiques. Aucune couverture exhaustive n'est revendiquée.

11. Isolation par défaut des composants d'interaction indépendants, plutôt que par disposition explicite. Leur activation simultanée intentionnelle reste possible lorsqu'elle est expressément autorisée.

## Critère général de conformité

Un système qui a dissimulé des connaissances à l'utilisateur n'est pas considéré comme prenant en charge cette norme.

Texte anglais de référence :

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Principe d'harmonie dynamique

Inspiré du yin et du yang : des principes opposés mais mutuellement nécessaires ne doivent pas s'exclure par défaut ; ils doivent être conciliés dynamiquement selon les circonstances. L'harmonie n'implique ni égalité ni compromis obligatoire. Rechercher une amélioration simultanée lorsque cela est possible. Ne pas invoquer l'harmonie pour justifier des violations arbitraires de droits ou de garanties de sécurité.

## Paragraphe 23 — Attendez-vous à l'inattendu !

Aucune architecture ni aucun cadre de test ne peut anticiper toutes les circonstances ou vulnérabilités futures. Rester ouvert aux nouveaux mécanismes, à la critique indépendante, à la révision et aux échecs imprévus.

Ces principes constituent des engagements de recherche, et non des restrictions supplémentaires de licence.
