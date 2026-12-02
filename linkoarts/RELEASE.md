**English** · [Русский ниже](#русский)

A test build for NVIDIA cards with 8 GB.

> **0.18 is build 0.17 with two changes: the mouse turns the camera without stopping, and
> foxhound 0.8.3's memory work is on.** The shader cache is the same as 0.16's and 0.17's, so
> **after 0.16 or 0.17 the shaders need not be prepared again**. Not measured by us: if 0.18 runs
> worse than 0.17 on your PC, go back to 0.17 and tell us.

### New in 0.18

- **Mouse.** The camera turned for half a second to a second and then stopped: the hidden pointer
  reached the window's edge and moved no further. Now it goes back to the window's centre after
  every reading (`VICTORY_MOUSE_WARP=1`), so the camera turns as long as the mouse moves. Players
  and the author saw the fault; the fix was tried only briefly here.
- **From foxhound 0.8.3** (readmet3xt-lab/foxhound), switched on in the launch table:
  `VICTORY_PRESSURE_RELATIVE=1` (memory pressure by this PC's own RAM and commit limit),
  `VICTORY_STREAM_BOUND=1` (vertex streams end at the next texture in use: less copied to the card),
  `VICTORY_LOOSE_READ=1` (the choice of a loose memory window looked up under the read lock),
  `VICTORY_WINDOW_TAILS=1` and `VICTORY_KEEP_SHOWN=2`. On foxhound's PC (12 GB card) they gave
  about 280 MB less video memory and smoother heavy scenes. **Not measured on an 8 GB card by us.**
  Each can be set back to `0` in the table (`1` for `KEEP_SHOWN`).
- Windows 10 as in 0.17: the runner fetches Microsoft's Direct3D 12 at the first start.

> **0.17 is build 0.16 that starts on Windows 10.** Until now every start on Windows 10, from the
> launcher or from `Играть.cmd`, ended within a second with exit code 3: Windows 10's own Direct3D 12
> stops at shader model 6.5, and the translated shaders need 6.6. At its first start on Windows 10,
> 0.17 fetches Microsoft's newer Direct3D 12 runtime (the D3D12 Agility SDK, about 22 MB from
> nuget.org) into `runner\D3D12`. Nothing else changed: on Windows 11 it does exactly what 0.16 did,
> with the same settings and the same shader cache, so **after 0.16 the shaders need not be prepared
> again**.

### New in 0.17

- **Windows 10 starts the game.** The runner looks at the Windows build before Direct3D 12 is
  loaded; on Windows 10, where `runner\D3D12\D3D12Core.dll` is missing, it fetches it, as
  `LinkoArts-VI.exe get-d3d12` does by hand. Found with a player's log on 2 Dec 2026 (RTX 5060,
  Windows 10 22H2, driver 591.74: "highest shader model here 0x65"); after `get-d3d12` by hand the
  same PC ran the game. It is fetched again after an update of the build replaces the runner folder.
- If the download fails (no internet, a blocked site), the start stops and says why; run
  `LinkoArts-VI.exe get-d3d12` in the `runner` folder by hand, or use Windows 11.
  `VICTORY_GET_D3D12=0` leaves the fetch out.
- **PCs with 16 GB of RAM:** the game takes about 17-22 GB of memory here, so with 16 GB the rest goes
  to the page file. Players with 16 GB reported 3-4 frames a second and crashes. Set the page file
  to at least 40 GB on an SSD and close other programs. Not tested by us: our PC has 32 GB.
- **Not checked:** the automatic fetch was not run on a real Windows 10 here (the author's PC runs
  Windows 11); on Windows 11 the runner skips it.

### New in 0.16

- **Shaders read the game's data four words at a time** (from VIctory-Turing, where the game's
  work on an RTX 2060 went from 74.8 to 71.0 ms a frame). At the dock on an RTX 4060 the frame
  rate is the same with it and without it (24.2 against 23.9-24.8): there the layer's own thread
  is the limit, not the card. It is on for the scenes where the card is.
- **Memory given back to Windows while the PC is short of it** (from Leila, with VIctory-Turing's
  fix): while less than 4 GB of the PC's memory is free, pages the game touched once while
  loading are taken out of the runner's working set. One run here: once, 1.3 GB, the frame rate
  unchanged. `VICTORY_TRIM_BELOW_MB=0` in `-More` turns it off.
- The game's buffers are found by tiers of size instead of a scan over all of them (from
  VIctory-Turing; not measured apart).
- A switch, off: a texture's slot is held until its first upload has run
  (`VICTORY_SHOW_UPLOADED=1`).
- **The V key is the View button, which in the game is the map**, not the camera as the notes of
  0.15 said: the key was right, its name in the manuals was wrong.
- Shader cache folder: `cache-victory-nvidia-b5`.
- Not in this build: VIctory-Turing's cheaper legacy multiply and its packing of shader groups
  (they do not apply to this tree as they are), and its earlier changes, with which the runner
  ended at the start twice in 17 starts.
### New in 0.15

- **GTA V's keyboard layout by default**: `Shift` sprint, `Space` jump, `R` reload and melee, `F`
  get in a vehicle, `Tab` weapon wheel, `Q` cover, `Ctrl` stealth, `C` or the middle mouse button
  look behind, `V` camera, `E` context action, `Esc` or `P` the menu; `Enter` and `Backspace`
  still select and go back in menus. Driving: `W` / `S` throttle and brake, `Space` handbrake,
  `E` horn, `F` get out. Before: Space or Enter was A, Q / E the bumpers, F and Shift the left
  stick's click, and jumping and getting in a vehicle were on the X and Y keys.
- The game reads gamepad buttons, and the keys are put on buttons. What each button does is
  taken from the base's notes where they say it (Y gets in a vehicle, the left bumper is the
  wheel, the right bumper the handbrake, the left stick's click the horn) and from GTA V's
  gamepad layout elsewhere: tell us if a key does something else in the game.
- Not there: GTA V's character switch on Alt and special ability on Caps Lock.
- The closing line of the shader preparation names today's numbers (25,789 shaders, 196 that do
  not translate). It said 25,756 and 229, and a tester took the difference for a fault.
### New in 0.14

- **New base: VIctory-NVIDIA v2026.11.30.03** (commit `e1251c31`), its authors' three releases of
  30 Nov with 194 pull requests. By their notes: rooms that fell to 4-8 frames a second because of
  particle lights run properly; no grid of white dots in the shade; trees and objects no longer
  vanish while their shader is being made (a short hitch instead); one-frame flashes are gone; a
  crash shortly after the start on some PCs is fixed; on the keyboard F enters vehicles again.
- **Video memory.** When the card is full, a new texture is made from its small levels and shown
  at once instead of staying black, and gets its large levels when room comes (the base's own
  work). In ten minutes of play on the same PC, build 0.12 went 13 % over the card's memory
  budget and fell to 7 frames a second; the new base, 6 % over its budget, stayed at 17-21. One
  play each, in different places: an observation, not a measurement.
- **Fifteen launch settings of the base's authors**, each group measured here before it went in
  (the dock, one session): eight for speed, 24.2-24.8 frames a second in three runs against
  22.7-24.0 in four without them; seven for memory, the same frame rate with about 1 GB less
  memory committed and 0.9 GB less shared GPU memory.
- **From foxhound v0.8.2** (readmet3xt-lab, the base's own base): on NVIDIA cards the shaders' max,
  min, med3 and legacy multiply are written as the card's own instructions (`VICTORY_HOST_FLOAT`,
  on; its authors' gain was in a night city frame, at the dock here it measured no difference),
  and a fourth kind of GPU particle emitter is translated instead of dropped. Two water switches
  came with it, off.
- **The window is named after the build**: `LinkoArts | v0.14 | 24 fps ...` (after the first
  seconds, in which it keeps the caption the game gives it).
- **Shaders have to be prepared again** (`Подготовка шейдеров (один раз).cmd`, or the launcher's
  button): the base translates them differently, and the build keeps its cache in a folder of its
  own, `cache-victory-nvidia-b4`. The cache of 0.12 is not touched.
- **Tried for this build and left out**, with the reason: texture levels on demand (textures stay
  unloaded: pale characters, dark walls); telling the game its own memory use instead of the
  whole program's (it asks once, at the start, when both answers are the same); the low-memory
  set of VIctory-Turing (2 frames a second slower on a PC with 32 GB). VIctory-Turing's code
  changes are on the `next` branch and not in this build: the runner with them ended at the
  start twice in 17 starts, the one without them never in 13.
- There was no build 0.13.

### How to run it

The easy way is **LinkoArts Launcher** (the release named so on this page): it downloads this
build, checks it and starts it, and its Changes tab can go back to the previous build.

By hand:

1. Unpack all of `LinkoArts-build.zip` into the game's folder, next to `Game`.
2. Once: `Подготовка шейдеров (один раз).cmd` (Prepare shaders). **Needed again after every earlier build, 0.15 too.**
3. Optional, once: `Скачать DLSS (один раз).cmd` (Download DLSS).
4. `Играть.cmd` (Play).

The English how-to is [linkoarts/HOW-TO-RUN.en.md](https://github.com/linkoovosh/LinkoArts-build/blob/main/linkoarts/HOW-TO-RUN.en.md); the manual inside the archive is in Russian.

The archive contains no game files and no NVIDIA files. The runner `runner\LinkoArts-VI.exe` is built from this repository's source at this tag (base commit `e1251c31` plus the local changes); the file is not signed.

---

## Русский

Тестовый билд для видеокарт NVIDIA с 8 ГБ.

> **0.18 — это билд 0.17 с двумя правками: мышь поворачивает камеру без остановки, и включена
> работа с памятью из foxhound 0.8.3.** Кэш шейдеров тот же, что у 0.16 и 0.17, так что **после
> 0.16 или 0.17 готовить шейдеры заново не нужно**. Нами не замерено: если на вашем ПК 0.18 идёт хуже
> 0.17 — вернитесь на 0.17 и напишите нам.

### Что нового в 0.18

- **Мышь.** Камера поворачивалась полсекунды-секунду и останавливалась: спрятанный курсор доезжал до
  края окна и дальше не двигался. Теперь после каждого замера он возвращается в центр окна
  (`VICTORY_MOUSE_WARP=1`), и камера поворачивается, пока движется мышь. Проблему видели игроки и
  автор; исправление здесь проверено только коротко.
- **Из foxhound 0.8.3** (readmet3xt-lab/foxhound), включено в таблице запуска:
  `VICTORY_PRESSURE_RELATIVE=1` (давление памяти по оперативной памяти и пределу этого ПК),
  `VICTORY_STREAM_BOUND=1` (вершинные потоки кончаются у следующей текстуры: меньше копируется в
  видеокарту), `VICTORY_LOOSE_READ=1` (окно свободной памяти ищется под общим замком),
  `VICTORY_WINDOW_TAILS=1` и `VICTORY_KEEP_SHOWN=2`. На ПК автора foxhound (видеокарта 12 ГБ) это дало
  около 280 МБ видеопамяти меньше и ровнее тяжёлые сцены. **На карте 8 ГБ нами не замерено.** Каждую
  можно вернуть в таблице на `0` (`KEEP_SHOWN` — на `1`).
- Windows 10 как в 0.17: раннер при первом запуске скачивает Direct3D 12 от Microsoft.

> **0.17 — это билд 0.16, который запускается на Windows 10.** До сих пор любой запуск на Windows 10,
> из лаунчера или из `Играть.cmd`, через секунду заканчивался кодом 3: встроенный Direct3D 12
> Windows 10 доходит только до Shader Model 6.5, а переведённым шейдерам нужна 6.6. При первом
> запуске на Windows 10 билд 0.17 сам скачивает новый Direct3D 12 от Microsoft (D3D12 Agility SDK,
> около 22 МБ с nuget.org) в папку `runner\D3D12`. Больше ничего не менялось: на Windows 11 он делает
> ровно то же, что 0.16, с теми же настройками и тем же кэшем шейдеров, так что **после 0.16 готовить
> шейдеры заново не нужно**.

### Что нового в 0.17

- **Игра запускается на Windows 10.** Раннер смотрит номер сборки Windows до загрузки Direct3D 12; на
  Windows 10, если нет `runner\D3D12\D3D12Core.dll`, он скачивает его — то же делает вручную
  `LinkoArts-VI.exe get-d3d12`. Найдено по логу игрока 02.12.2026 (RTX 5060, Windows 10 22H2,
  драйвер 591.74: «highest shader model here 0x65»); после ручного `get-d3d12` на том же ПК игра
  запустилась. После обновления билда, которое заменяет папку раннера, файл скачивается заново.
- Если скачать не вышло (нет интернета, сайт заблокирован), запуск остановится и скажет почему;
  тогда запустите `LinkoArts-VI.exe get-d3d12` в папке `runner` вручную или используйте Windows 11.
  `VICTORY_GET_D3D12=0` отключает скачивание.
- **ПК с 16 ГБ оперативной памяти:** здесь игра занимает около 17–22 ГБ памяти, и при 16 ГБ остальное
  уходит в файл подкачки. Игроки с 16 ГБ писали о 3–4 кадрах в секунду и вылетах. Поставьте файл
  подкачки не меньше 40 ГБ на SSD и закройте другие программы. Нами не проверялось: у нас 32 ГБ.
- **Не проверено:** автоматическое скачивание не запускалось на настоящей Windows 10 (у автора
  Windows 11); на Windows 11 раннер его пропускает.

### Что нового в 0.16

- **Шейдеры читают данные игры по четыре слова за раз** (из VIctory-Turing, где работа игры на
  RTX 2060 сократилась с 74,8 до 71,0 мс на кадр). У причала на RTX 4060 частота с этим и без этого
  одна и та же (24,2 против 23,9–24,8): там упор в поток самого слоя, а не в карту. Включено ради
  сцен, где упор в карту.
- **Память возвращается Windows, пока её у ПК мало** (из Leila, с исправлением VIctory-Turing):
  пока свободно меньше 4 ГБ, страницы, которые игра тронула один раз при загрузке, убираются из
  рабочего набора раннера. Один прогон здесь: сработало один раз, 1,3 ГБ, частота та же.
  `VICTORY_TRIM_BELOW_MB=0` через `-More` выключает.
- Буферы игры ищутся по ступеням размера, а не перебором всех (из VIctory-Turing; отдельно не
  замерено).
- Переключатель, выключен: ячейка текстуры придерживается, пока не прошла её первая загрузка
  (`VICTORY_SHOW_UPLOADED=1`).
- **Клавиша V — это кнопка View, которая в игре открывает карту**, а не меняет камеру, как было
  написано в описании 0.15: клавиша была верной, неверной была подпись в инструкциях.
- Папка кэша шейдеров: `cache-victory-nvidia-b5`.
- Не вошло: более дешёвое умножение и упаковка групп шейдеров из VIctory-Turing (к этому коду они
  в готовом виде не подходят) и его более ранние правки, с которыми раннер дважды из 17 запусков
  завершился на старте.
### Что нового в 0.15

- **Раскладка клавиатуры как в GTA V — по умолчанию**: `Shift` — бег, пробел — прыжок, `R` —
  перезарядка и удар, `F` — сесть в машину, `Tab` — круг выбора оружия, `Q` — укрытие, `Ctrl` —
  скрытность, `C` или средняя кнопка мыши — взгляд назад, `V` — вид камеры, `E` — действие, `Esc`
  или `P` — меню; `Enter` и `Backspace` по-прежнему выбирают и возвращают в меню. За рулём: `W` /
  `S` — газ и тормоз, пробел — ручной тормоз, `E` — гудок, `F` — выйти. Раньше: пробел или Enter
  были кнопкой A, Q / E — бамперами, F и Shift — нажатием левого стика, а прыжок и посадка в
  машину стояли на клавишах X и Y.
- Игра читает кнопки геймпада, клавиши назначены на кнопки. Что делает каждая кнопка, взято из
  заметок авторов основы там, где они это говорят (Y — сесть в машину, левый бампер — круг,
  правый бампер — ручной тормоз, нажатие левого стика — гудок), а в остальном — из раскладки
  геймпада GTA V: если какая-то клавиша в игре делает другое, напишите.
- Чего нет: смены персонажа на Alt и особой способности на Caps Lock, как в GTA V.
- Последняя строка подготовки шейдеров называет нынешние числа (25 789 шейдеров, 196 не
  переводятся). Было написано 25 756 и 229, и тестер принял разницу за ошибку.
### Что нового в 0.14

- **Новая основа: VIctory-NVIDIA v2026.11.30.03** (коммит `e1251c31`), три выпуска её авторов за
  30.11 со 194 принятыми правками. По их описанию: комнаты, где частота падала до 4–8 кадров из-за
  света от частиц, идут нормально; в тени нет сетки белых точек; деревья и предметы больше не
  пропадают, пока готовится их шейдер (вместо этого короткая заминка); вспышек на один кадр нет;
  исправлен вылет вскоре после старта на части ПК; на клавиатуре F снова сажает в машину.
- **Память видеокарты.** Когда карта заполнена, новая текстура делается из мелких уровней и
  показывается сразу, а не остаётся чёрной, и получает крупные уровни, когда место появится
  (работа авторов основы). За десять минут игры на том же ПК билд 0.12 ушёл на 13 % выше бюджета
  памяти карты и упал до 7 кадров в секунду; новая основа, на 6 % выше бюджета, держала 17–21.
  По одной игре, в разных местах: это наблюдение, не замер.
- **Пятнадцать настроек запуска от авторов основы**, каждая группа замерена здесь до включения
  (причал, одна сессия): восемь на скорость — 24,2–24,8 кадра в секунду в трёх прогонах против
  22,7–24,0 в четырёх без них; семь на память — частота та же, выделенной памяти меньше примерно
  на 1 ГБ, общей памяти видеокарты — на 0,9 ГБ.
- **Из foxhound v0.8.2** (readmet3xt-lab, основа нашей основы): на картах NVIDIA max, min, med3 и
  старое умножение в шейдерах записаны родными командами карты (`VICTORY_HOST_FLOAT`, включено; у
  авторов выигрыш был в ночном городском кадре, у причала здесь разницы не намерено), и четвёртый
  вид излучателя частиц на карте переводится, а не отбрасывается. Два переключателя воды пришли
  вместе с этим, выключены.
- **Окно названо по билду**: `LinkoArts | v0.14 | 24 fps ...` (после первых секунд, пока оно
  носит название, которое даёт игра).
- **Шейдеры нужно подготовить заново** («Подготовка шейдеров (один раз).cmd» или кнопка в
  запускателе): основа переводит их иначе, и кэш этого билда лежит в своей папке,
  `cache-victory-nvidia-b4`. Кэш билда 0.12 не трогается.
- **Пробовали для этого билда и не взяли**, с причиной: уровни текстур по требованию (текстуры
  остаются непрогруженными: бледные персонажи, тёмные стены); сообщать игре её собственный расход
  памяти вместо расхода всей программы (она спрашивает один раз, на старте, когда оба ответа
  одинаковы); набор экономии памяти из VIctory-Turing (на ПК с 32 ГБ на 2 кадра в секунду
  медленнее). Правки кода VIctory-Turing лежат в ветке `next` и в этот билд не вошли: раннер с
  ними дважды из 17 запусков завершился на старте, без них — ни разу из 13.
- Билда 0.13 не было.

### Как запустить

Проще всего через **LinkoArts Launcher** (релиз с таким названием на этой странице): он сам
скачает этот билд, проверит и запустит, а на вкладке «Изменения» можно вернуться к прежнему билду.

Вручную:

1. Распакуйте `LinkoArts-build.zip` целиком в папку игры, рядом с папкой `Game`.
2. Один раз: «Подготовка шейдеров (один раз).cmd». **Нужно заново после любого прежнего билда, и после 0.15 тоже.**
3. По желанию один раз: «Скачать DLSS (один раз).cmd».
4. «Играть.cmd».

Подробности — в `README.md` и `КАК ЗАПУСТИТЬ.txt` внутри архива.

В архиве нет файлов игры и файлов NVIDIA. Раннер `runner\LinkoArts-VI.exe` собран из исходников этого репозитория по этому тегу (коммит основы `e1251c31` + местные правки); файл не подписан.
