# Osobní stránka – Antonín Kordík

Jednoduchá osobní stránka v čistém HTML a CSS. Obsahuje sekci O mně,
přehled mých projektů (Train-PWA, GIF-Clicker, Dino-Jumper-Game),
tabulku dovedností a kontakt. Stránka je přístupná podle WCAG 2.2 AA
a přizpůsobuje se nastavení uživatele pomocí media rules.

Nasazená verze: (doplním v kroku 6)

## Media rules


### Zlomy šířky okna

| Šířka | Co se změní |
| --- | --- |
| základ (mobil) | Navigace zobrazuje odkazy pod sebou… |
| 40em | Navigace se změní na vodorovnou… |
| 60em | Projekty se zobrazí ve dvou sloupcích… |
| 80em | Projekty se zobrazí ve třech sloupcích… |
| prefers-color-scheme: dark |Při zapnutém tmavém režimu systému se přepne pozadí stránky na tmavé, text a odkazy na světlé barvy a přizpůsobí se také karty. Prohlížeč upraví i posuvníky a formulářové prvky, aby stránka neoslňovala při používání ve tmě. |
| prefers-contrast: more | Použijí se barvy na úrovni AAA, plná pozadí, výraznější okraje a podtržené odkazy (i v kombinaci s tmavým režimem), aby se stránka lépe četla lidem se slabším zrakem. |
| prefers-reduced-motion: reduce | Vypne animaci karet, plynulé rolování i přechody barev v navigaci, protože lidem s vestibulárními potížemi může pohyb na obrazovce způsobovat závratě nebo nevolnost. |
| prefers-reduced-transparency: reduce | |
| forced-colors: active | |