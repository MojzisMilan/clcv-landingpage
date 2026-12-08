# Kontext projektu: landing pages ICT Pro

Stav k 7. 12. 2026. Výpis toho, co je v konverzaci o projektu (zadání, rozhodnutí, soubory, otevřené body).

## 1. Zadání

Jednostránkové HTML vstupní stránky (landing pages) pro marketingové kampaně, které propagují školení ICT Pro z www.skoleni-ict.cz. Česky, jeden soubor, inline CSS a JS, bez frameworků, responzivní (zlom 900 px).

Pořadí požadavků:
1. Landing page pro kurz CLVC (Claude AI – vibe coding a tvorba aplikací bez programování).
2. Barvy a fonty podle webu skoleni-ict.cz, logo ICT Pro v index.html.
3. CLAUDE.md s instrukcemi pro tvorbu dalších stránek.
4. Landing page pro kurz CLPRG1 (Claude Code – autonomní agentní vývoj a MCP integrace).
5. Obsah CLAUDE.md přesunout do instrukce.md; CLAUDE.md, AGENTS.md a GEMINI.md na něj odkazují.
6. Plné znění Obchodních podmínek (11 kapitol, obsah, copyright řádek) na index.html.
7. Výpis kontextu do content.md (tento soubor).

## 2. Vizuální identita (z skoleni-ict.cz)

| Prvek | Hodnota |
|---|---|
| Text / tmavá | #381a0c |
| Žlutá (tlačítka) | #ecac00, hover #fab90f |
| Pozadí | #f4f3f2 |
| Linky | #c5c6c7, #eceded |
| Šedá | #808285 |
| Odkazy | #6e8792 |
| Logo | #3f1b00 a #fbba00 (jen na světlém pozadí) |
| Tlačítka | hranatá (radius 0) |
| Nadpisy a tlačítka | VAG Rounded (`vag-rounded-ce-black`), fallback Arial Rounded MT Bold, Arial |
| Text | Arial |

Fonty VAG Rounded se nepodařilo stáhnout (403). Stránka je hledá v `./fonts/` a jako záložní zdroj má URL na skoleni-ict.cz.

Logo je inline SVG `<symbol id="ictpro-logo">` použité přes `<use href="#ictpro-logo"/>`. Zdroj: `https://www.skoleni-ict.cz/css/design/ictpro-logotype.svg`.

## 3. Objednávky a UTM

- Termín: `https://www.skoleni-ict.cz/Objednavka_kurzu.aspx?K=<KOD>&T=<kód termínu>`; odkaz sestavuje skript z atributů `data-t` a předává dál parametry `utm_*`.
- Školení na míru: `Objednavka_kurzu_na_miru.aspx?K=<KOD>`.

## 4. Soubory (složka `C:\Users\Student\Desktop\clcv-landingpage\`)

| Soubor | Obsah |
|---|---|
| `index.html` | Stránka CLVC. Hlavička s logem, hero s chat mockupem, fakta (2 dny, 0 řádků kódu, 6 termínů, 9 800 Kč bez DPH), 3 karty, přínosy, osnova 8 modulů v `<details>`, pro koho, 6 termínů (T: 49044, 49045, 49052, 49178, 49050, 49051), cena 9 800 Kč bez DPH / 11 858 Kč s DPH, FAQ, závěrečná výzva s kontaktem (Klára Homolková, +420 775 864 951, klara.homolkova@ictpro.cz), sekce Obchodní podmínky, patička. |
| `clprg1.html` | Stránka CLPRG1 ze stejné šablony. Terminálový mockup, fakta (2 dny, 20 modulů, 3 termíny, 15 800 Kč bez DPH), 8 skupin osnovy pro 20 modulů, termíny 18.–19. 2. 2027 (T=45278, garantováno), 13.–14. 5. 2027 (T=45722), 5.–6. 8. 2027 (T=49214), vše Praha, hybridně; cena 15 800 Kč bez DPH / 19 118 Kč s DPH; lektor Martin Nuc. Neobsahuje obchodní podmínky ani novou patičku. |
| `instrukce.md` | Postup tvorby dalších stránek: zadání, postup, struktura (11 bloků), identita, objednávky a UTM, extrakce dat z webu, kontrolní seznam. |
| `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` | Odkaz na `instrukce.md` plus pokyn přečíst ho jako první a řádek `@instrukce.md`. |

## 5. Obchodní podmínky v index.html

- Sekce `<section class="white vop" id="obchodni-podminky">` před `</main>`, s obsahem `.vop-toc` a kapitolami `#vop-1` až `#vop-11`.
- Kapitoly: Základní ustanovení, Přihlášení do kurzu, Platební podmínky, Storno podmínky, Organizace kurzů, Náplň kurzů, Reklamační řád, Záruka získaných znalostí, Organizační změny, Ochrana autorských práv, Ochrana osobních údajů.
- Text je slovo od slova, včetně překlepů originálu (např. „Platbu probíhá“, „není nepřínosné absolvování kurzu“). Opravu je vhodné nechat na ICT Pro.
- Patička: `© 2026 ICT Pro s.r.o. | tel.: +420 517 546 191 | skoleni@ictpro.cz | www.skoleni-ict.cz | www.ictpro.cz | Obchodní podmínky` (poslední položka odkazuje na `#obchodni-podminky`).
- Odkazy na Prohlášení o ochraně soukromí a na ictpro.cz zůstaly externí.

## 6. Technický postup a omezení

- Data a styly z webu: WebFetch (jen text), vestavěný prohlížeč a JavaScript (CSS, SVG, font-face).
- Soubory se skládají ve workspace (`/mnt/user-data/outputs/`, Python) a zapisují na počítač přes `device_commit_files`.
- Shell nemá přístup na skoleni-ict.cz (allowlist), proto nešly stáhnout fonty.
- Vestavěný prohlížeč neotevře `file://`, takže stránky nebyly vizuálně zkontrolovány a objednávkové odkazy nebyly otestovány.

## 7. Otevřené body

- Vizuální kontrola obou stránek v prohlížeči a test objednávkových odkazů.
- Doplnit soubory VAG Rounded do `fonts/` nebo stránku hostovat na skoleni-ict.cz.
- `instrukce.md` stále uvádí podsložku `<kod-kurzu>-landingpage/index.html`, zatímco `clprg1.html` leží ve stejné složce jako `index.html`; sjednotit.
- Rozhodnout, zda vložit obchodní podmínky a novou patičku i do `clprg1.html` a zda je přidat do `instrukce.md` jako povinný blok.
- Rozhodnout, zda opravit překlepy v obchodních podmínkách (u zdroje).
- Kontext: 216,5k z 500k tokenů (43 %) před `/compact`.
