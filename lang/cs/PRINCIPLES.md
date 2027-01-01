[Other Languages](../../Other%20Languages.md) · [Languages](../README.md)

# Architektonické principy

**Strojový překlad vytvořený pomocí AI — bez nezávislého ověření.** Kvalitní lidské překlady a opravy jsou vítány prostřednictvím pull requestu. V případě nejasností se řiďte [anglickým originálem](../../PRINCIPLES.md); překlad standard nemění.

1. Univerzálnost ve výchozím nastavení, nikoli až na základě výslovného opatření.
2. Nezávislost na operačních systémech, prostředích pracovní plochy, správcích oken, metodách zadávání, zařízeních a komunikačních protokolech.
3. Nezávislost na umístění: místní, vzdálená, virtualizovaná, distribuovaná a vnořená interakce.
4. Přístupnost a škálování ve výchozím nastavení bez předpokladu konkrétních smyslových či tělesných schopností.
5. Vratné řešení konfliktů klávesových zkratek a vstupu pod kontrolou uživatele všude, kde je to technicky možné.
6. Zachování vstupu, který uživatel zamýšlí zadat; vyjasňovat nejednoznačnost namísto tichého přehlížení záměru.
7. Výchozí tolerance jednotlivých i vzájemně působících chyb.
8. Přístupná bezpečnost: přístupnost nesmí vyžadovat oslabení bezpečnosti; bezpečnost nesmí vyžadovat obětování přístupnosti.
9. Výchozí nezávislost autentizačního zařízení na cílovém zařízení; upřednostňovat kryptografický důkaz před přenosem opakovaně použitelných tajných údajů.
10. Průběžné nezávislé testování zranitelností lidmi a různými konstitučními i jinými systémy AI. Zaznamenávat selhání, opatření ke zmírnění rizik a pravidelná přehodnocení. Úplné pokrytí se netvrdí.

11. Izolace nezávislých komponent interakce ve výchozím nastavení, nikoli až na základě výslovného opatření. Záměrná současná aktivace zůstává možná, je-li výslovně povolena.

## Obecné kritérium shody

Systém, který před uživatelem zatajil znalosti, se nepovažuje za systém podporující tento standard.

Anglický referenční text:

> A system that has concealed knowledge from the user is not accepted as supporting this standard.

## Princip dynamické harmonie

Inspirováno jin a jang: protikladné, avšak vzájemně nezbytné principy se nemají ve výchozím nastavení vylučovat; mají být dynamicky uváděny do souladu podle okolností. Harmonie neznamená rovnost ani povinný kompromis. Tam, kde je to možné, usilovat o současné zlepšení. Nepoužívat harmonii k ospravedlnění svévolného porušování práv či bezpečnostních záruk.

## Paragraf 23 — Očekávej neočekávané!

Žádná architektura ani rámec testování nemůže předvídat všechny budoucí okolnosti či zranitelnosti. Zachovávat otevřenost vůči novým mechanismům, nezávislé kritice, revizím a nepředvídaným selháním.

Tyto principy jsou výzkumné závazky, nikoli dodatečná licenční omezení.
