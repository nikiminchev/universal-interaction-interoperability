[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Architekturális alapelvek

**Mesterséges intelligenciával készült gépi fordítás — független ellenőrzés nélkül.** A jó minőségű emberi fordításokat és javításokat pull request formájában szívesen fogadjuk. Kétértelműség esetén [az angol eredeti szöveg](../../PRINCIPLES.md) az irányadó; a fordítás nem módosítja a szabványt.

1. Univerzalitás alapértelmezés szerint, nem csupán külön, kifejezett rendelkezés alapján.
2. Függetlenség az operációs rendszerektől, asztali környezetektől, ablakkezelőktől, beviteli módoktól, eszközöktől és kommunikációs protokolloktól.
3. Helyfüggetlenség: helyi, távoli, virtualizált, elosztott és egymásba ágyazott interakció.
4. Hozzáférhetőség és méretezés alapértelmezés szerint, meghatározott érzékszervi vagy fizikai képességek feltételezése nélkül.
5. A gyorsbillentyűk és a bevitel ütközéseinek visszafordítható megoldása a felhasználó irányítása alatt, ahol ez technikailag lehetséges.
6. A felhasználó által szándékolt bevitel megőrzése; a kétértelműség tisztázása a szándék észrevétlen felülbírálása helyett.
7. Egyedi és egymással kölcsönhatásban álló hibák tűrése alapértelmezés szerint.
8. Hozzáférhető biztonság: a hozzáférhetőség nem követelheti meg a biztonság gyengítését; a biztonság nem követelheti meg a hozzáférhetőség feláldozását.
9. A hitelesítő eszköz függetlensége a céleszköztől alapértelmezés szerint; az újrafelhasználható titkok továbbítása helyett a kriptográfiai bizonyíték előnyben részesítése.
10. A sérülékenységek folyamatos, független tesztelése emberek és különféle alkotmányos, illetve egyéb mesterségesintelligencia-rendszerek által. A kudarcok, a kockázatcsökkentő intézkedések és az időszakos újraértékelések dokumentálása. Nem állítjuk, hogy a lefedettség teljes körű.

11. A független interakciós komponensek elkülönítése alapértelmezés szerint, nem csupán külön, kifejezett rendelkezés alapján. A szándékos egyidejű aktiválás továbbra is lehetséges, ha azt kifejezetten engedélyezték.

## Általános megfelelőségi kritérium

Az a rendszer, amely tudást titkolt el a felhasználó elől, nem fogadható el e szabványt támogató rendszerként.

Angol nyelvű referenciaszöveg:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## A dinamikus harmónia elve

A jin és jang ihlette elv: az ellentétes, de egymás számára szükséges elvek alapértelmezés szerint ne zárják ki egymást; a körülményekhez igazodva dinamikusan össze kell hangolni őket. A harmónia nem jelent egyenlőséget vagy kötelező kompromisszumot. Ahol lehetséges, egyidejű javulásra kell törekedni. A harmóniát nem szabad a jogok vagy a biztonsági garanciák önkényes megsértésének igazolására használni.

## 23. paragrafus — Számíts a váratlanra!

Semmilyen architektúra vagy tesztelési keretrendszer nem képes minden jövőbeli körülményt vagy sérülékenységet előre látni. Meg kell őrizni a nyitottságot az új mechanizmusok, a független kritika, a felülvizsgálat és az előre nem látható kudarcok iránt.

Ezek az alapelvek kutatási kötelezettségvállalások, nem további licenckorlátozások.
