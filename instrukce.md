# Instrukce – vstupní stránky pro školení ICT Pro

Tato složka obsahuje jednostránkové marketingové landing pages pro školení z www.skoleni-ict.cz.
Referenční hotové stránky: `index.html` (kurz CLVC – Claude AI, vibe coding) a `clprg1.html` (kurz CLPRG1 – Claude Code). Pro další kurz je použij
jako šablonu: zachovej strukturu, styly a logo, vyměň obsah.

## Zadání a výstup

- Vstup: URL kurzu na skoleni-ict.cz (např. `https://www.skoleni-ict.cz/kurz/<nazev>-<KOD>.aspx`).
- Výstup: jeden samostatný soubor HTML, česky, bez externích knihoven a bez frameworků (CSS a JS přímo v souboru).
- Soubor ulož do složky kurzu. Pro nový kurz založ podsložku `<kod-kurzu>-landingpage` (nebo použij složku, kterou uživatel určil)
  a soubor pojmenuj `index.html`.
- Stránka musí být responzivní (rozbití layoutu na šířce kolem 900 px a na mobilu je chyba).
- Nad tuto složku nespouštěj nic složitého: žádný build, žádné npm. Jen HTML.

## Postup práce

1. Načti stránku kurzu (WebFetch) a vytáhni všechna fakta: název, kód, anotace, délka, cena bez DPH i s DPH,
   termíny včetně místa, formy výuky a objednávkového kódu T, cílová skupina, předpoklady, osnova, co účastník získá,
   certifikát, licence, dotace, privátní školení, kontaktní osoba, kontakty firmy.
2. Použij **jen údaje ze stránky kurzu**. Nic nevymýšlej (žádné reference, počty absolventů, slevy, lektory ani
   časově omezené akce). Co na stránce chybí, na landing page nepiš.
3. Napiš obsah podle struktury níže, text vlastními slovy (neopisuj dlouhé pasáže doslova).
4. Ulož soubor do složky na počítači uživatele a řekni, kde leží. Po uložení stránku otevři v prohlížeči
   a zkontroluj logo, barvy, tlačítka a mobilní zobrazení.
5. V odpovědi shrň, co je hotové, a upozorni na věci, které jsi neověřil (např. fungování objednávkových odkazů, písmo).

## Struktura stránky (shora dolů)

1. Lepicí hlavička: logo ICT Pro vlevo, tlačítko „Vybrat termín“ vpravo.
2. Hero: štítek s kódem a délkou kurzu, hlavní nadpis s přínosem, krátký perex, dvě tlačítka (objednat, osnova),
   odznaky (místa/formy, certifikát, licence), vpravo ilustrační ukázka (u Claude kurzu konverzace).
3. Pás s 4 fakty na hnědém pozadí (délka, klíčový přínos, počet termínů, cena bez DPH).
4. Proč kurz (3 karty).
5. Co získáte: výhody + box „Konkrétní výstupy z kurzu“.
6. Osnova jako rozbalovací položky `<details>` (první otevřená).
7. Pro koho je kurz + předpoklady a licence.
8. Termíny: řádek na termín (datum, město, forma, tlačítko Objednat) + cenový box + adresy učeben + dotace a privátní školení.
9. Časté otázky (`<details>`), jen z faktů ze stránky kurzu.
10. Závěrečná výzva na žlutém pozadí + kontaktní osoba.
11. Patička: logo, ICT Pro s.r.o., telefon, e-mail, web.

Tón: věcný, srozumitelný, konkrétní přínos místo marketingových frází. Vykání.

## Vizuální identita (převzato ze skoleni-ict.cz)

| Prvek | Hodnota |
|---|---|
| Text a tmavé plochy | `#381a0c` (hnědá) |
| Tlačítka a zvýraznění | `#ecac00` (žlutá), hover `#fab90f` |
| Pozadí stránky | `#f4f3f2` |
| Světlé šedé / okraje | `#eceded`, `#c5c6c7` |
| Šedý text | `#808285` |
| Odkazy | `#6e8792` |
| Logo | tmavá `#3f1b00`, žlutá `#fbba00` |

- Tlačítka mají **ostré rohy** (`border-radius:0`), žlutá výplň, hnědý text. Karty a boxy také hranaté, případně s žlutým horním proužkem.
- Vzor: světlé sekce střídavě `#f4f3f2` a bílá, tmavý hnědý pás s fakty, žlutá závěrečná výzva.
- **Písmo:** nadpisy, tlačítka a čísla VAG Rounded (`font-family:"VAG Rounded"` mapováno na váhu 700 se souborem
  `vag-rounded-ce-black`), běžný text Arial. Záložní řada: `"Arial Rounded MT Bold", Arial, sans-serif`.
  Soubory písma jsou licencované a ze sandboxu se nedají stáhnout (403). Stránka je odkazuje relativně ze složky `fonts/`
  a záložně z `https://www.skoleni-ict.cz/fonts/`. V odpovědi vždy zmiň, že je má uživatel doplnit do `fonts/`.
- **Logo:** originální SVG je na `https://www.skoleni-ict.cz/css/design/ictpro-logotype.svg`.
  V `index.html` je vložené jako `<symbol id="ictpro-logo">` a používá se přes `<use href="#ictpro-logo"/>`.
  Pro další stránky symbol zkopíruj z `index.html` beze změny. Logo dávej jen na světlé pozadí
  (tmavá část loga je na hnědém pozadí neviditelná). Výška v hlavičce 44 px (mobil 38 px), v patičce 34 px.

## Objednávkové odkazy a měření kampaně

- Tlačítko „Objednat“ u termínu vede na `https://www.skoleni-ict.cz/Objednavka_kurzu.aspx?K=<KOD>&T=<kód T>`.
  Kód kurzu a kód T vždy vezmi ze stránky kurzu (tlačítko Objednat u konkrétního termínu). Tvar odkazu je odvozený z příkladu
  na stránce, proto ho před spuštěním kampaně nech ověřit.
- Kódy T se ukládají do atributu `data-t` a skript na konci souboru z nich skládá odkaz.
- Skript předává parametry `utm_*` z adresy landing page do objednávkového odkazu, aby šla měřit kampaň. Zachovej ho.
- Telefon a e-mail dávej jako `tel:` a `mailto:` odkazy.

## Jak získat vzhled a data ze stránky

- WebFetch vrací jen shrnutí textu, neukáže CSS ani logo. Pro vzhled otevři stránku ve vestavěném prohlížeči
  a přes JavaScript (`getComputedStyle`, `document.styleSheets`, `fetch` na CSS a SVG) zjisti barvy, písma a zdroj loga.
- Stylesheety webu: `/css/style.css` a `/css/style-redesign-courses.css`.
- Shell v sandboxu na skoleni-ict.cz nedosáhne, nezkoušej curl opakovaně.

## Kontrola před odevzdáním

- Všechna fakta (ceny, DPH, data, místa, kódy T, kontakty) sedí se stránkou kurzu.
- Cena: uvádět bez DPH i s 21% DPH tak, jak je na stránce kurzu.
- Termíny jsou seřazené, forma (prezenčně / hybridně) odpovídá stránce.
- Logo se zobrazuje v hlavičce i patičce, tlačítka mají správné barvy.
- Žádné odkazy `#` na tlačítkách Objednat po spuštění skriptu, odkazy se otevírají v nové záložce.
- Soubor nemá žádné externí závislosti kromě volitelného odkazu na písmo.
