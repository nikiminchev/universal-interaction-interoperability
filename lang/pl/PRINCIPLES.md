[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Zasady architektoniczne

**Tłumaczenie maszynowe z wykorzystaniem AI — bez niezależnej weryfikacji.** Każde wysokiej jakości tłumaczenie wykonane przez człowieka lub poprawka są mile widziane w formie pull request. W razie niejasności należy odwołać się do [angielskiego oryginału](../../PRINCIPLES.md); tłumaczenie nie zmienia standardu.

1. Uniwersalność domyślna, a nie wymagająca wyraźnego przewidzenia.
2. Niezależność od systemów operacyjnych, środowisk graficznych pulpitu, menedżerów okien, metod wprowadzania danych, urządzeń i protokołów komunikacyjnych.
3. Niezależność od lokalizacji: interakcja lokalna, zdalna, zwirtualizowana, rozproszona i zagnieżdżona.
4. Dostępność i skalowanie domyślnie, bez zakładania określonych zdolności sensorycznych lub fizycznych.
5. Odwracalne rozwiązywanie konfliktów skrótów klawiszowych i metod wprowadzania danych pod kontrolą użytkownika, wszędzie tam, gdzie jest to technicznie możliwe.
6. Zachowanie danych, które użytkownik zamierza wprowadzić; wyjaśnianie niejednoznaczności zamiast cichego ignorowania intencji.
7. Domyślna tolerancja błędów pojedynczych i wzajemnie oddziałujących.
8. Dostępne bezpieczeństwo: dostępność nie może wymagać osłabienia bezpieczeństwa; bezpieczeństwo nie może wymagać rezygnacji z dostępności.
9. Domyślna niezależność urządzenia uwierzytelniającego od urządzenia docelowego; preferowanie dowodów kryptograficznych zamiast przekazywania sekretów wielokrotnego użytku.
10. Ciągłe, niezależne testowanie pod kątem podatności przez ludzi oraz różnorodne konstytucyjne i inne systemy AI. Rejestrowanie niepowodzeń, środków ograniczających ryzyko i okresowych ponownych ocen. Nie deklaruje się wyczerpującego zakresu testów.

11. Domyślna izolacja niezależnych komponentów interakcji, a nie dopiero na podstawie wyraźnego przewidzenia. Zamierzona jednoczesna aktywacja pozostaje możliwa po uzyskaniu wyraźnego zezwolenia.

## Ogólne kryterium zgodności

System, który ukrył wiedzę przed użytkownikiem, nie jest uznawany za system wspierający ten standard.

Tekst źródłowy w języku angielskim:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Zasada dynamicznej harmonii

Inspirowana yin i yang: przeciwstawne, lecz wzajemnie niezbędne zasady nie powinny domyślnie się wykluczać; należy je dynamicznie godzić stosownie do okoliczności. Harmonia nie oznacza równości ani obowiązkowego kompromisu. Tam, gdzie jest to możliwe, należy dążyć do jednoczesnej poprawy. Nie należy wykorzystywać harmonii do uzasadniania arbitralnego naruszania praw lub gwarancji bezpieczeństwa.

## Paragraf 23 — Oczekuj nieoczekiwanego!

Żadna architektura ani ramy testowania nie są w stanie przewidzieć wszystkich przyszłych okoliczności lub podatności. Należy zachować otwartość na nowe mechanizmy, niezależną krytykę, rewizje i nieprzewidziane niepowodzenia.

Zasady te są zobowiązaniami badawczymi, a nie dodatkowymi ograniczeniami licencyjnymi.
