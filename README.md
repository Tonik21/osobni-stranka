# Osobní stránka – Antonín Kordík

Jednoduchá osobní stránka v čistém HTML a CSS. Obsahuje sekci O mně,
přehled mých projektů (Train-PWA, GIF-Clicker, Dino-Jumper-Game),
tabulku dovedností a kontakt. Stránka je přístupná podle WCAG 2.2 AA
a přizpůsobuje se nastavení uživatele pomocí media rules.

Nasazená verze: https://tonik21.github.io/osobni-stranka/

Zpráva o přístupnosti: [ACCESSIBILITY.md](ACCESSIBILITY.md)

## Media rules

### Zlomy šířky okna

| Šířka | Co se změní |
| --- | --- |
| základ (mobil) | Navigace zobrazuje odkazy pod sebou, obsah má jeden sloupec a okraje 1rem po stranách. |
| 40em | Navigace se změní na vodorovnou (odkazy se v případě potřeby zalomí), obsah má nejvýš 45rem a je vycentrovaný. |
| 60em | Projekty se zobrazí ve dvou sloupcích (CSS grid), obsah se rozšíří na 60rem. |
| 80em | Projekty se zobrazí ve třech sloupcích, obsah se rozšíří na 75rem. |

### Uživatelská nastavení

| Nastavení | Co se změní |
| --- | --- |
| prefers-color-scheme: dark | Při zapnutém tmavém režimu systému se přepne pozadí stránky na tmavé, text a odkazy na světlé barvy a přizpůsobí se také karty. Prohlížeč upraví i posuvníky a formulářové prvky, aby stránka neoslňovala při používání ve tmě. |
| prefers-contrast: more | Použijí se barvy na úrovni AAA, plná pozadí, výraznější okraje a podtržené odkazy (i v kombinaci s tmavým režimem), aby se stránka lépe četla lidem se slabším zrakem. |
| prefers-reduced-motion: reduce | Vypne animaci karet, plynulé rolování i přechody barev v navigaci, protože lidem s vestibulárními potížemi může pohyb na obrazovce způsobovat závratě nebo nevolnost. |
| prefers-reduced-transparency: reduce | Karty dostanou plné pozadí a okraje bez průhlednosti a vypne se rozostření pozadí (i v tmavém režimu), protože průhledné vrstvy zhoršují čitelnost lidem se slabším zrakem nebo s potížemi se soustředěním. |
| forced-colors: active | Prohlížeč nahradí barvy systémovými (např. kontrastní motivy ve Windows), proto mají karty a skip link okraj v systémové barvě a odkazy v navigaci při najetí i fokusu obrys v barvě `Highlight`, aby nic nebylo vidět jen díky barvě pozadí. Na stránce nejsou tlačítka; jako tlačítka se chovají odkazy navigace a skip link, které mají okraj nebo obrys. |