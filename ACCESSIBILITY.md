# Zpráva o přístupnosti

Osobní stránka Jakuba Grize, cíl WCAG 2.2 úroveň AA. Testováno v Chrome
(emulace media rules v DevTools), validátorem W3C, klávesnicí a ručně.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | neměřeno | neměřeno |
| WAVE (Errors a Contrast Errors) | neměřeno | neměřeno |
| Validátor W3C (HTML) | 0 chyb, 0 varování | 0 chyb, 0 varování |
| Test klávesnicí | vše dosažitelné Tabem, fokus vidět, skip link funguje | beze změny, navíc video ohlásí jméno |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Barva odkazů `#2e9e5b` po vyřešení konfliktu měla kontrast jen 2,7–3,4:1 | výpočet kontrastu barev proti pozadí | `f607b1c` | 1.4.3 |
| Video z lezení nemělo přístupné jméno, čtečka hlásila jen „video“ | kontrola přístupných jmen v konzoli prohlížeče | `c58e2bd` | 4.1.2 |
| Video nemělo stopu s titulky | kontrola prvku `video` (chybí `track kind="captions"`) | `77f4aa7` | 1.2.2 |
| Anglické názvy (Fields of Holy Spirit, Vampire Survivors) bez `lang="en"`, čtečka je četla česky | ruční kontrola jazyka částí textu | `f69c4f9` | 3.1.2 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | tmavé pozadí, světlý text 15:1, odkazy 7,5:1, tmavé posuvníky i ovládání videa | ano |
| prefers-contrast: more | bílé pozadí bez přechodu, černý text 21:1, silnější okraje, podtržené odkazy i menu | ano |
| prefers-reduced-motion: reduce | karty se nenačítají animací ani nezvedají, menu bez přechodu barev, skok na kotvu bez plynulého rolování | ano |
| prefers-reduced-transparency: reduce | karty, tabulka a tlačítka mají plné pozadí, bez rozostření | ano |
| forced-colors: active | karty, tabulka, tlačítka a video mají okraj v systémové barvě, fokus jako obrys `Highlight` | ano |
| dark + contrast: more (kombinace) | černé pozadí, bílý text 21:1, odkazy 12,3:1 | ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/. Úrovně A a AA mají dohromady 55 kritérií
(31 úrovně A a 24 úrovně AA). Kritérium 4.1.1 Parsing bylo ve verzi 2.2 odstraněno.
Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | všechny obrázky mají výstižný `alt`, video má `aria-label` a popis děje pro čtečky (`.sr-only`) |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Splněno | video z lezení nemá informační zvuk (jen ruch), textovou alternativou je popis děje pro čtečky (`.sr-only`) propojený přes `aria-describedby` |
| 1.2.2 | Captions (Prerecorded) | A | Splněno | video má stopu titulků `lezeni.cs.vtt`, která uvádí, že zní jen ruch haly a nikdo nemluví |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Splněno | textová alternativa popisuje celý děj videa (popis pro čtečky u videa) |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | na stránce není živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | zvuk videa nenese informace, video se posuzuje jako video-only (viz 1.2.1), děj je popsaný textem |
| 1.3.1 | Info and Relationships | A | Splněno | `header`, `nav`, `main`, `section`, `article`, `footer`, `address`; nadpisy h1–h3; tabulka s `caption` a `th` se `scope` |
| 1.3.2 | Meaningful Sequence | A | Splněno | pořadí v HTML odpovídá pořadí čtení, CSS grid pořadí nemění |
| 1.3.3 | Sensory Characteristics | A | Splněno | žádný pokyn se neodkazuje na tvar, barvu, polohu ani zvuk |
| 1.3.4 | Orientation | AA | Splněno | stránka funguje na výšku i na šířku, orientace není zamčená |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | na stránce není formulář |
| 1.4.1 | Use of Color | A | Splněno | odkazy v textu jsou podtržené, menu má tvar tlačítek s okrajem, barva nic nenese sama |
| 1.4.2 | Audio Control | A | Nevztahuje se | nic se nepřehrává samo, video se spouští jen ručně |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | text nejméně 13,6:1, odkazy `#17663a` nejméně 5,6:1, šedý text nejméně 6,6:1; v tmavém režimu vše nad 7:1 |
| 1.4.4 | Resize Text | AA | Splněno | velikosti v `rem`, při přiblížení na 200 % se nic neztratí ani nepřekrývá |
| 1.4.5 | Images of Text | AA | Splněno | žádný text není jako obrázek |
| 1.4.10 | Reflow | AA | Splněno | na šířce 320 px (400 % z 1280 px) bez vodorovného posouvání, menu ve dvou sloupcích |
| 1.4.11 | Non-text Contrast | AA | Splněno | okraj tlačítek menu 5,6:1, obrys fokusu `#b3261e` přes 5:1 proti pozadí |
| 1.4.12 | Text Spacing | AA | Splněno | po přepsání `line-height` 1,5, `letter-spacing` 0,12em, `word-spacing` 0,16em a mezer odstavců se na 320 px nic neořízne |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | při najetí ani fokusu se neobjevuje žádný další obsah |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | všechny odkazy, menu i ovládání videa jdou ovládat klávesnicí (Tab, Enter, mezerník) |
| 2.1.2 | No Keyboard Trap | A | Splněno | z videa i ostatních prvků se jde dostat Tabem i Shift+Tabem |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | stránka nemá žádné klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | nic není časově omezené |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | jediná animace (náběh karet) trvá 0,5 s, nic se nehýbe déle než 5 s, video se spouští ručně |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | nic na stránce nebliká |
| 2.4.1 | Bypass Blocks | A | Splněno | skip link „Přejít na obsah“ jako první prvek a orientační body `header`, `nav`, `main` |
| 2.4.2 | Page Titled | A | Splněno | `<title>Jakub Griz – osobní stránka</title>` |
| 2.4.3 | Focus Order | A | Splněno | fokus jde shora dolů ve stejném pořadí jako obsah |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | texty odkazů dávají smysl samy (sekce, e-mail, telefon, „mém profilu na Letterboxd“, „Lešení Štěchovice“) |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | web má jedinou stránku, kritérium se týká sady stránek |
| 2.4.6 | Headings and Labels | AA | Splněno | nadpisy popisují obsah sekcí, popisky „E-mail:“ a „Telefon:“ |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` s obrysem 3 px, ve vynucených barvách `Highlight` |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | stránka nemá lepivou hlavičku ani překryvy, zaostřený prvek je vždy vidět |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | nic se neovládá gesty |
| 2.5.2 | Pointer Cancellation | A | Splněno | jen nativní odkazy a ovládání videa, akce proběhne až po uvolnění |
| 2.5.3 | Label in Name | A | Splněno | viditelný text odkazů je jejich přístupným jménem |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | nic se neovládá pohybem zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | stránka nemá vlastní přetahování, posuvník videa jde ovládat i kliknutím a klávesnicí |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | tlačítka menu mají výšku 44 px, odkazy v kontaktu jsou v řádku textu (výjimka) |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">` |
| 3.1.2 | Language of Parts | AA | Splněno | anglické názvy (hra, Vampire Survivors, Dead Poets Society, Letterboxd) mají `lang="en"` |
| 3.2.1 | On Focus | A | Splněno | zaostření nic nespustí ani nepřesměruje |
| 3.2.2 | On Input | A | Nevztahuje se | na stránce nejsou formulářové prvky |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | web má jedinou stránku |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | web má jedinou stránku |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | web má jedinou stránku, kontakt je v sekci Kontakt |
| 3.3.1 | Error Identification | A | Nevztahuje se | na stránce není formulář |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | na stránce není formulář |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | na stránce není formulář |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | stránka nic neodesílá |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | uživatel nic nezadává |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | stránka nemá přihlašování |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | jen nativní prvky (odkazy, video s `aria-label`), validátor W3C bez chyb |
| 4.1.3 | Status Messages | AA | Nevztahuje se | stránka nic dynamicky neohlašuje |
