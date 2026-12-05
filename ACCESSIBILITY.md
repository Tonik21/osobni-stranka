# Zpráva o přístupnosti

Stránka byla testována proti WCAG 2.2 na úrovni AA (kritéria úrovně A i AA).
Testováno v Chrome (Lighthouse, WAVE, emulace v DevTools), validátorem W3C,
klávesnicí, se zoomem 200 % a 400 % a se čtečkou obrazovky NVDA.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | TODO | TODO |
| WAVE (Errors a Contrast Errors) | TODO | TODO |
| Test klávesnicí | Všechny odkazy dosažitelné tabulátorem, fokus vždy viditelný, nikde neuvíznu | Beze změny, v pořádku |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Alt texty obrázků nepopisovaly obsah a byly bez diakritiky („ja za par let“, „kocka ktera je ten gif“, „Snimek obrazovky repozitare“) | WAVE (Alerts) a ruční kontrola | `7aac54f` | 1.1.1 |
| Anglické slovo „Vibecoded“ v českém textu nemělo `lang="en"`, čtečka ho četla česky | Ruční kontrola, poslech v NVDA | `38aa0ec` | 3.1.2 |
| Tabulka dovedností při šířce 320 px (zoom 400 %) přetékala doprava a stránka se musela posouvat vodorovně | Zoom 400 % / zúžení okna na 320 px | `e141d49` | 1.4.10, 1.4.12 |
| Neplatná hodnota `<meta name="color-scheme" content="lightdark">` (chyběla mezera), prohlížeč ji ignoroval | Validátor W3C / ruční kontrola | `2ed9486` | 1.4.3 (správné barvy formulářových prvků a posuvníků v tmavém režimu) |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí `#121826`, světlý text a odkazy, karty poloprůhledné tmavé, kontrast textu přes 13 : 1 | Ano |
| prefers-contrast: more | Plná pozadí karet, tlustší okraje, podtržené odkazy, barvy na úrovni AAA; funguje i v kombinaci s tmavým režimem (černé pozadí, bílé okraje) | Ano |
| prefers-reduced-motion: reduce | Karty po načtení nevyjíždějí, odkaz v navigaci skočí na sekci okamžitě, barva odkazu v navigaci se při najetí změní okamžitě bez přechodu | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné pozadí (světle `#f1f5f9`, tmavě `#252a37`) a žádné rozostření; s vyšším kontrastem zůstávají barvy kontrastu | Ano |
| forced-colors: active | Karty a skip link mají okraj v systémové barvě, odkazy v navigaci mají při najetí i fokusu obrys `Highlight`, fokus je vidět všude | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny čtyři obrázky mají popisný `alt` s diakritikou (opraveno, viz nálezy) |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný zvuk ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické prvky `header`, `nav`, `main`, `section`, `article`, `footer`, `address`, `figure`/`figcaption`; nadpisy h1–h3; tabulka má `caption`, `th` se `scope="col"` a `scope="row"` |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá pořadí čtení; CSS (flex, grid) pořadí nemění |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádné pokyny typu „klikněte na zelené tlačítko vpravo“ |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku, orientace není nikde uzamčena |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka nemá formulářová pole |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené, ne jen barevné; najetí na odkaz v navigaci mění barvu pozadí i textu a fokus má obrys |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává žádný zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text `#1e293b` na bílé 14,6 : 1, odkazy `#3b3dbe` na bílé 8,09 : 1; v tmavém režimu text 13 : 1, odkazy 7,9 : 1; ověřeno WAVE a Lighthouse |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti v `rem`, při zoomu 200 % se nic neořízne ani nepřekrývá |
| 1.4.5 | Images of Text | AA | Splněno | Všechen text je skutečný text; snímek obrazovky Train-PWA je ukázka projektu, ne náhrada textu |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 px (zoom 400 %) jeden sloupec bez vodorovného posouvání; přetékající tabulka opravena (viz nálezy) |
| 1.4.11 | Non-text Contrast | AA | Splněno | Obrys fokusu `#2563eb` má na bílé 5,2 : 1, v tmavém režimu `#60a5fa` na `#121826` 7,0 : 1; okraje karet jsou dekorativní |
| 1.4.12 | Text Spacing | AA | Splněno | Po přepsání `line-height: 1.5`, `letter-spacing: 0.12em`, `word-spacing: 0.16em` se nic neořízne ani nepřekrývá |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí ani fokusu se nezobrazuje žádný další obsah (tooltipy, rozbalovací menu); mění se jen barva odkazu |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Skip link, všechny odkazy v navigaci i e-mail jsou dosažitelné tabulátorem a aktivovatelné Enterem |
| 2.1.2 | No Keyboard Trap | A | Splněno | Tabulátorem i Shift+Tab se dá projít celá stránka tam i zpět, nikde neuvíznu |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá žádné klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá žádné časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediný pohyb je jednorázové vyjetí karet (0,5 s) po načtení, nic se nepohybuje déle než 5 s ani se neopakuje; obrázky jsou statické |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic na stránce nebliká |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link „Přejít na obsah“ jako první prvek, při fokusu se zobrazí; navíc oblasti `header`, `nav`, `main` |
| 2.4.2 | Page Titled | A | Splněno | `<title>Antonin Kordik – osobní stránka</title>` popisuje stránku |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu: skip link → O mně → Projekty → Dovednosti → Kontakt → e-mail, odpovídá vizuálnímu pořadí |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů popisují cíl („O mně“, „Projekty“, e-mailová adresa); žádné „klikněte zde“ ani „více“ |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web má jen jednu stránku (kritérium se týká sady stránek); obsah je navíc dostupný přes navigaci |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy popisují obsah sekcí (O mně, Projekty, názvy projektů, Moje dovednosti, Kontakt); navigace má `aria-label="Hlavní navigace"` |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` s obrysem 0,2rem, v režimu vysokého kontrastu `currentColor`, ve vynucených barvách `Highlight` |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá žádný ukotvený prvek (`position: sticky`/`fixed`), který by mohl zakrýt fokus |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Žádná gesta více prsty ani gesta po dráze |
| 2.5.2 | Pointer Cancellation | A | Splněno | Používají se jen nativní odkazy, aktivují se až po uvolnění tlačítka myši |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název odkazů je stejný jako viditelný text |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Nic se neovládá pohybem nebo nakloněním zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce se nic netáhne myší |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají kolem 82 × 50 px (padding 0,75rem 1rem), skip link 144 × 42 px, minimum je 24 × 24 px; e-mailový odkaz je uvnitř věty (výjimka pro odkazy v textu) |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">` |
| 3.1.2 | Language of Parts | AA | Splněno | Anglické části mají `lang="en"` („mainly singleplayer“, „Vibecoded“ – opraveno, viz nálezy); názvy projektů a technologií jsou vlastní jména |
| 3.2.1 | On Focus | A | Splněno | Zaostření prvku nezpůsobí žádnou změnu kontextu, jen zobrazí obrys (u skip linku jeho zobrazení) |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá formulářové prvky |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jen jednu stránku, navigace je na jednom místě |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web má jen jednu stránku, žádné prvky se stejnou funkcí na více stránkách |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Web má jen jednu stránku a nenabízí nápovědu; kontakt je v sekci Kontakt |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formuláře, nemohou vzniknout chyby při zadávání |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nemá formulářová pole |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka nemá formuláře |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá žádná právní, finanční ani osobní data |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nemá formuláře ani vícekrokový proces |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používají se jen nativní prvky (`a`, `nav`, `table`) se správnou rolí a názvem z textu; žádné vlastní ovládací prvky z `div` |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se nic samo nemění ani nezobrazuje stavové zprávy, `aria-live` proto není potřeba |
