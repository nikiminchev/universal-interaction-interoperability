[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Arkitekturprinciper

**Maskinöversättning framtagen med hjälp av AI — inte oberoende granskad.** Mänskliga översättningar och rättelser av hög kvalitet välkomnas via en pull request. Vid oklarheter, se [det engelska originalet](../../PRINCIPLES.md); översättningen ändrar inte standarden.

1. Universalitet som standard, snarare än genom uttryckliga särskilda åtgärder.
2. Oberoende av operativsystem, skrivbordsmiljöer, fönsterhanterare, inmatningsmetoder, enheter och kommunikationsprotokoll.
3. Platsoberoende: lokal, fjärrbaserad, virtualiserad, distribuerad och nästlad interaktion.
4. Tillgänglighet och skalning som standard, utan att förutsätta särskilda sensoriska eller fysiska förmågor.
5. Reversibel lösning av konflikter mellan kortkommandon och inmatning, under användarens kontroll, där det är tekniskt möjligt.
6. Bevarande av avsedd inmatning; klargör tvetydigheter i stället för att tyst åsidosätta användarens avsikt.
7. Tolerans för enskilda och samverkande fel som standard.
8. Tillgänglig säkerhet: tillgänglighet får inte kräva att säkerheten försvagas; säkerheten får inte kräva att tillgängligheten offras.
9. Autentiseringsenhetens oberoende av målenheten som standard; föredra kryptografiska bevis framför överföring av återanvändbara hemligheter.
10. Kontinuerlig, oberoende testning av sårbarheter av människor och olika konstitutionella och andra AI-system. Dokumentera misslyckanden, riskbegränsande åtgärder och regelbundna omprövningar. Ingen heltäckande täckning görs gällande.

11. Isolering av oberoende interaktionskomponenter som standard, snarare än genom uttryckliga särskilda åtgärder. Avsiktlig samtidig aktivering är fortfarande möjlig när den uttryckligen har godkänts.

## Allmänt kriterium för överensstämmelse

Ett system som har dolt kunskap för användaren godtas inte som ett system som stöder denna standard.

Engelsk referenstext:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Principen om dynamisk harmoni

Inspirerad av yin och yang: motsatta men ömsesidigt nödvändiga principer bör inte som standard utesluta varandra; de bör förenas dynamiskt utifrån omständigheterna. Harmoni innebär varken jämlikhet eller en obligatorisk kompromiss. Eftersträva samtidiga förbättringar där det är möjligt. Använd inte harmoni för att rättfärdiga godtyckliga kränkningar av rättigheter eller säkerhetsgarantier.

## Paragraf 23 — Förvänta dig det oväntade!

Ingen arkitektur eller testram kan förutse alla framtida omständigheter eller sårbarheter. Bevara öppenheten för nya mekanismer, oberoende kritik, revidering och oförutsedda misslyckanden.

Dessa principer är forskningsåtaganden, inte ytterligare licensbegränsningar.
