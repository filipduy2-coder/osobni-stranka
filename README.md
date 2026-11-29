# Osobní stránka

## O projektu

Tento projekt představuje mou osobní webovou stránku vytvořenou pomocí HTML a CSS. Stránka slouží k představení mé osoby, mých zájmů a projektů. Je navržena tak, aby byla přehledná, přístupná a dobře použitelná na mobilních telefonech, tabletech i počítačích.

## Nasazená verze

Web je zveřejněný pomocí GitHub Pages:

[Zobrazit osobní stránku](https://filipduy2-coder.github.io/osobni-stranka/)
## Media rules

| Pravidlo | Co se mění a proč |
|---|---|
| `min-width: 40em` | Navigace se řadí do řádku a projekty do dvou sloupců, protože na širším displeji je místo a jeden sloupec by ho plýtval. |
| `min-width: 60em` | Obsah (`main`) dostane maximální šířku `60rem`, vystředí se, zvětší se odsazení a projekty jsou ve třech sloupcích, protože příliš dlouhé řádky textu se špatně čtou. |
| `min-width: 80em` | Obsah se rozšíří na `75rem`, zvětší se odsazení a mezery mezi kartami, aby široký monitor nezůstal prázdný, ale text se neroztáhl přes celou obrazovku. |
| `prefers-color-scheme: dark` | Proměnné barev se přepnou na tmavé a skip link dostane bílý okraj, protože světlá stránka v tmavém prostředí oslňuje a unavuje oči. |
| `prefers-contrast: more` | Text je černý na bílém, okraje jsou silnější, odkazy výrazně podtržené a pozadí bez obrázků a přechodů, aby kontrast splňoval WCAG AAA (7 : 1) pro lidi se slabším zrakem. |
| `prefers-contrast: more` a `prefers-color-scheme: dark` | Stránka je bílá na černé se světle modrými odkazy, protože jinak by uživatel s tmavým režimem a vyšším kontrastem dostal světlou stránku. |
| `prefers-reduced-motion: reduce` | Vypne se plynulé rolování, animace a přechody se zkrátí na téměř nulu a odkaz v navigaci se při najetí neposune, protože pohyb může u citlivých lidí vyvolat závrať nebo nevolnost. |
| `prefers-reduced-transparency: reduce` | Karty dostanou plnou barvu a zmizí rozostření pozadí, protože text na průhledném nebo rozmazaném pozadí se hůř čte. |
| `forced-colors: active` | Zmizí přechod na pozadí stránky, okraje karet, tabulek, hlavičky, patičky a navigace i fokus dostanou systémové barvy (`CanvasText`, `LinkText`, `Highlight`), odkazy jsou podtržené a hover mění styl okraje na čárkovaný, protože prohlížeč přebije barvy pozadí a stíny a jen okraje a outline zůstanou vždy vidět. |
