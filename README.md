# Planer siewów / Sowing planner

**Open it: https://marcheffffka.github.io/sowing-planner/**

A vegetable garden planner in Polish and English. It suggests when to sow or plant 30 crops, estimates when each will be ready, and staggers sowings so harvests follow one another.

- **Plan / Stagger:** pick a crop and get a run of sowing dates spaced by harvest date or by sowing date.
- **Mapa / Map:** lay out your garden to scale with beds, paths, trees, a shed and compost. Drag crops onto the beds, see how much room each takes on any day of the season, and get a warning when a crop does not fit or follows a relative too soon.
- **Mój ogród / My garden:** see each bed as a picture, with every plant drawn at its current stage, and slide the date to look ahead. Keep track of what is planned, sown, planted out and picked, and save reminders as a calendar file.
- **Kopia i import / Backup and import:** in My garden, save everything as a file or as text, then add it to another garden or replace one with it. Use it to move between devices.
- **Automatic copies:** one a day for the last 14 days, plus one before an import or when sowings are deleted. In Chrome and Edge on a computer you can also pick a folder, and a backup file keeps itself up to date there. A synced folder such as Google Drive or OneDrive protects it if the computer fails.
- **Co siać / What to sow:** see what suits each month.
- **Gleba / Soil:** give sowings a bed and see what grew there each year, how much nitrogen, phosphorus and potassium leaves with the harvest, which crops follow a relative too soon, and what to grow next. You can add crops from past years.

Set your frost dates first, because every date depends on them. Harvest dates and the regional frost dates are estimates, not weather data.

## Where the soil figures come from

Nutrient content, typical yields and nitrogen need come from the [LfL Bavaria base data](https://lfl.bayern.de/mam/cms07/iab/dateien/bas25_tabelle_1c_20241125.pdf) (tables 1a, 1c, 1d and [9c](https://lfl.bayern.de/mam/cms07/iab/dateien/bas25_tabelle_9c_20241125.pdf)), and for garlic from [Saxony table 3](https://www.landwirtschaft.sachsen.de/download/Tab_3_Naehrstgeh_Gemuese_Erdbeeren_2021_06_28.pdf). They describe commercial yields. Row spacings and the light, medium and heavy groups follow common garden practice. Crop families follow the [RHS rotation advice](https://www.rhs.org.uk/vegetables/crop-rotation). None of this replaces a soil test.

## Running it

Everything is in `index.html`. There is nothing to install or build: open the file in a browser. Your garden and its automatic copies are saved in that browser only, so clearing its data erases them unless you saved a file or picked a folder.

## Po polsku

Planer podpowiada, kiedy siać i sadzić 30 warzyw, kiedy będą gotowe i jak rozłożyć siewy, żeby zbiory następowały po sobie. Najpierw ustaw daty przymrozków. Dane zapisują się tylko w Twojej przeglądarce. Kopię zapasową zrobisz w widoku Mój ogród, przyciskiem Kopia i import. Kopie automatyczne powstają codziennie, a w Chrome i Edge na komputerze możesz też wybrać folder na plik kopii. W widoku Mapa rozłożysz grządki w skali i przeciągniesz na nie warzywa. W widoku Gleba zobaczysz, co rosło na każdej grządce, ile azotu, fosforu i potasu ubywa ze zbiorem i co posadzić potem. Język zmienisz w prawym górnym rogu.

## Licence

[MIT](LICENSE)
