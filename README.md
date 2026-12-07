# Osobní stránka – Jakub Griz

**Nasazená stránka:** https://grizjakub.github.io/osobni-stranka/

Osobní stránka studenta SPŠE Ječná v čistém HTML a CSS, bez frameworků a bez sestavování.
Obsahuje úvod, sekci O mně s fotkou, šest projektů a zájmů (vlastní hra Fields of Holy Spirit,
škola, brigády na stavbách, vaření, lezení s videem a film), tabulku dovedností a kontakt.
Stránka je přístupná podle WCAG 2.2 na úrovni AA (viz `ACCESSIBILITY.md`) a přizpůsobí se
šířce okna i nastavením systému, jako je tmavý režim nebo omezený pohyb.

## Struktura

- `index.html` – obsah stránky
- `css/style.css` – styly včetně media rules (tmavý režim, vyšší kontrast, omezení pohybu…)
- `img/` – obrázky
- `video/` – video z lezení a jeho titulky (`.vtt`)
- `.github/workflows/pages.yml` – automatické nasazení na GitHub Pages
- `ACCESSIBILITY.md` – zpráva o přístupnosti (WCAG 2.2 A a AA)

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `min-width: 40em / 60em / 80em` | Stránka je mobile first: na mobilu je vše pod sebou a menu ve dvou sloupcích, na širších displejích se menu srovná do řady a projekty do 2 a pak 3 sloupců, aby nikde nebyl vodorovný posuvník. |
| `prefers-color-scheme: dark` | Tmavé schéma jen přepíše CSS proměnné s barvami a přes `color-scheme` se přizpůsobí i posuvníky, aby stránka v noci neoslňovala a text měl pořád dost kontrastu. |
| `prefers-contrast: more` | Barvy se zvednou na úroveň AAA, okraje zesílí, odkazy jsou podtržené a za textem není přechod, aby se stránka dobře četla lidem se slabším zrakem. |
| `prefers-reduced-motion: reduce` | Vypne náběh karet, zvedání karet při najetí, přechody barev i plynulé rolování, protože pohyb může někomu způsobovat nevolnost. |
| `prefers-reduced-transparency: reduce` | Poloprůhledné karty dostanou plnou barvu a zmizí rozostření pozadí, aby text neležel na neklidném podkladu. |
| `forced-colors: active` | V režimu vysokého kontrastu ve Windows mají karty, tlačítka, tabulka a video okraj v systémových barvách a fokus je vidět jako obrys, protože stíny a pozadí systém zahodí. |
| `prefers-color-scheme: dark` **a** `prefers-contrast: more` | Kombinace obou nastavení dává černé pozadí a bílý text na úrovni AAA, jinak by vyšší kontrast nastavil v tmavém režimu černý text na tmavé pozadí. |

## Spuštění

Stačí otevřít `index.html` v prohlížeči. Video a titulky spolehlivě fungují přes lokální
server, například `python -m http.server` ve složce projektu.

## Zveřejnění

Stránka se nasazuje přes GitHub Actions na GitHub Pages po každém pushi do větve `main`:
https://grizjakub.github.io/osobni-stranka/

Odevzdaná verze je označená tagem `v1.0`.
