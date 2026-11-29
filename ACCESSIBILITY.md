# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0/0 | 0/0 |
| Test klávesnicí | Bez chyb | Beze změn |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Barva odkazů měla nízký kontrast | kontrastní nástroj WebAIM | `1b7b9b4` | 1.4.3 |
| Při vyšším kontrastu v tmavém režimu se zobrazila světlá stránka | emulace prefers-contrast a prefers-color-scheme | `48b2ce5` | 1.4.3 |
| Odkazy se v textu lišily jen barvou | kontrola kritéria 1.4.1 | `22137a8` | 1.4.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text, světle modré odkazy a světlejší okraje, skip link má bílý okraj. | Ano |
| prefers-contrast: more | Černý text na bílém, silnější okraje, výrazně podtržené odkazy. | Ano |
| prefers-reduced-motion: reduce | Odkaz v navigaci se při najetí neposune, kliknutí na odkaz skočí bez plynulého rolování. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné pozadí bez rozostření. | Ano |
| forced-colors: active | Karty, tabulka a navigace mají viditelné okraje, odkazy jsou podtržené, fokus je ve výrazné systémové barvě. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Projekty mají popisný `alt`, anonymní obrázek je dekorativní (`alt=""`). |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Žádné audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Žádné video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Žádné video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Žádný živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Žádné video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické prvky, nadpisy `h1`–`h3`, tabulka s `caption` a `th scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá vizuálnímu. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny nezávisí na tvaru, barvě ani poloze. |
| 1.3.4 | Orientation | AA | Splněno | Funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Žádná formulářová pole. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené, hover mění i okraj. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | WAVE hlásí 0 Contrast Errors a Lighthouse 100 ve světlém i tmavém schématu. |
| 1.4.4 | Resize Text | AA | Splněno | Písmo v `rem`, při 200 % se nic neztratí. |
| 1.4.5 | Images of Text | AA | Splněno | Žádný text v obrázcích. |
| 1.4.10 | Reflow | AA | Splněno | Při 400 % jeden sloupec bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje a fokus mají kontrast alespoň 3 : 1. |
| 1.4.12 | Text Spacing | AA | Splněno | Po přepsání rozestupů v DevTools se nic nepřekrývá. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí ani zaostření se nic nezobrazuje. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Vše ovladatelné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Nikde neuvíznu. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Žádné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Nic se nehýbe samo, pohyb se vypíná při `prefers-reduced-motion`. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic neblikává. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link na `#obsah`. |
| 2.4.2 | Page Titled | A | Splněno | Popisný `<title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá HTML. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy mají popisný text. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jednostránkový web. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy popisují obsah sekcí. |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` s outline. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Žádný sticky ani pevný prvek. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Žádná gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Nativní odkazy. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odpovídá názvu odkazu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Ovládání nepoužívá pohyb zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Žádné přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají `padding: 0.75rem 1rem`. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Celý text je česky, žádné cizojazyčné části. |
| 3.2.1 | On Focus | A | Splněno | Zaostření nevyvolá změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Žádná vstupní pole. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Jediná navigace, vždy ve stejném pořadí. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky mají stejné pojmenování. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nemá mechanismus nápovědy. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Žádné formuláře. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Žádné formuláře. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Žádné formuláře. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Žádné formuláře ani transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Žádné zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Žádné přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Nativní prvky (`a`, `nav`, `table`), navigace má `aria-label`. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Nic se na stránce nemění samo. |
