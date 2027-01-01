[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Arkitektoniske principper

**Maskinoversættelse ved hjælp af AI — ikke uafhængigt verificeret.** Menneskelige oversættelser og rettelser af høj kvalitet er velkomne via en pull request. Ved tvivl henvises til [den engelske original](../../PRINCIPLES.md); oversættelsen ændrer ikke standarden.

1. Universalitet som standard, frem for ved særskilte, udtrykkelige foranstaltninger.
2. Uafhængighed af operativsystemer, skrivebordsmiljøer, vindueshåndteringsprogrammer, inputmetoder, enheder og kommunikationsprotokoller.
3. Uafhængighed af placering: lokal, fjernbaseret, virtualiseret, distribueret og indlejret interaktion.
4. Tilgængelighed og skalering som standard, uden at forudsætte bestemte sansemæssige eller fysiske evner.
5. Reversibel løsning af konflikter mellem genvejstaster og input under brugerens kontrol, hvor det er teknisk muligt.
6. Bevarelse af det tilsigtede input; afklar tvetydighed frem for stiltiende at tilsidesætte brugerens hensigt.
7. Tolerance over for enkeltstående og indbyrdes samvirkende fejl som standard.
8. Tilgængelig sikkerhed: tilgængelighed må ikke kræve en svækkelse af sikkerheden; sikkerhed må ikke kræve, at tilgængelighed ofres.
9. Autentifikationsenhedens uafhængighed af målenheden som standard; foretræk kryptografisk bevis frem for overførsel af genanvendelige hemmeligheder.
10. Løbende, uafhængig sårbarhedstest udført af mennesker og forskellige konstitutionelle og andre AI-systemer. Registrer fejl, afhjælpende foranstaltninger og regelmæssige revurderinger. Der fremsættes ingen påstand om udtømmende dækning.

11. Isolation af uafhængige interaktionskomponenter som standard, frem for ved særskilte, udtrykkelige foranstaltninger. Tilsigtet samtidig aktivering er fortsat mulig, når den udtrykkeligt er godkendt.

## Generelt overensstemmelseskriterium

Et system, der har skjult viden for brugeren, anerkendes ikke som et system, der understøtter denne standard.

Engelsk referencetekst:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Princippet om dynamisk harmoni

Inspireret af yin og yang: modsatrettede, men gensidigt nødvendige principper bør ikke som standard udelukke hinanden; de bør forenes dynamisk efter omstændighederne. Harmoni indebærer hverken lighed eller et obligatorisk kompromis. Søg samtidige forbedringer, hvor det er muligt. Brug ikke harmoni til at retfærdiggøre vilkårlige krænkelser af rettigheder eller sikkerhedsgarantier.

## Paragraf 23 — Forvent det uventede!

Ingen arkitektur eller testramme kan forudse alle fremtidige omstændigheder eller sårbarheder. Bevar åbenhed over for nye mekanismer, uafhængig kritik, revision og uforudsete fejl.

Disse principper er forskningsmæssige forpligtelser, ikke yderligere licensbegrænsninger.
