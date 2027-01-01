[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Principii arhitecturale

**Traducere automată cu ajutorul IA — fără verificare independentă.** Orice traducere umană de calitate sau corectură este binevenită printr-un pull request. În caz de ambiguitate, consultați [originalul în limba engleză](../../PRINCIPLES.md); traducerea nu modifică standardul.

1. Universalitate în mod implicit, nu doar prin prevederi explicite.
2. Independență față de sisteme de operare, medii desktop, manageri de ferestre, metode de introducere a datelor, dispozitive și protocoale de comunicații.
3. Independență față de localizare: interacțiune locală, la distanță, virtualizată, distribuită și imbricată.
4. Accesibilitate și scalare implicite, fără a presupune anumite capacități senzoriale sau fizice.
5. Rezolvarea reversibilă a conflictelor dintre comenzile rapide și metodele de introducere a datelor, sub controlul utilizatorului, ori de câte ori este posibil din punct de vedere tehnic.
6. Păstrarea datelor pe care utilizatorul intenționează să le introducă; clarificarea ambiguităților în locul ignorării în tăcere a intenției.
7. Toleranță implicită la erori individuale și la erori care interacționează.
8. Securitate accesibilă: accesibilitatea nu trebuie să impună slăbirea securității; securitatea nu trebuie să impună sacrificarea accesibilității.
9. Independența implicită a dispozitivului de autentificare față de dispozitivul țintă; preferarea dovezilor criptografice în locul transferului de secrete reutilizabile.
10. Testarea continuă și independentă a vulnerabilităților de către oameni și diverse sisteme de IA constituționale sau de alte tipuri. Înregistrarea eșecurilor, a măsurilor de atenuare și a reevaluărilor periodice. Nu se revendică o acoperire exhaustivă.

11. Izolarea implicită a componentelor independente de interacțiune, nu prin prevedere explicită. Activarea simultană intenționată rămâne posibilă atunci când este autorizată în mod explicit.

## Criteriu general de conformitate

Un sistem care a ascuns cunoștințe utilizatorului nu este acceptat ca sistem care susține acest standard.

Text de referință în limba engleză:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Principiul armoniei dinamice

Inspirat de yin și yang: principiile opuse, dar reciproc necesare, nu trebuie să se excludă în mod implicit; ele trebuie reconciliate dinamic, în funcție de circumstanțe. Armonia nu implică egalitate sau compromis obligatoriu. Se urmărește îmbunătățirea simultană ori de câte ori este posibil. Armonia nu trebuie folosită pentru a justifica încălcarea arbitrară a drepturilor sau a garanțiilor de securitate.

## Paragraful 23 — Așteaptă-te la neașteptat!

Nicio arhitectură și niciun cadru de testare nu pot anticipa toate circumstanțele sau vulnerabilitățile viitoare. Mențineți deschiderea către mecanisme noi, critică independentă, revizuire și eșecuri neprevăzute.

Aceste principii sunt angajamente de cercetare, nu restricții suplimentare de licențiere.
