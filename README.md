# Population Choices

Extended A-Life population factors for **S.T.A.L.K.E.R. Anomaly 1.5.3**.

**English** · [Русский](#russian)

---

<a id="english"></a>
## English

### Overview

Anomaly lets you scale how many stalker and mutant squads exist in the Zone with two A-Life settings. In 1.5.3 the menu offers only four values — `0.25`, `0.5`, `0.75` and `1.0` — so the maximum is the vanilla density, and a livelier Zone is simply not possible.

**Population Choices** replaces one UI script with the exact same script from Anomaly 1.5.3, extended by six new entries: **1.25, 1.5, 1.75, 2, 3 and 5**.

Nothing else is touched. There are no new spawns, no new items, no engine patches and no MCM dependency — the two existing settings just get more values to choose from.

### Features

- Six new multipliers for both settings: stalkers and mutants.
- Same menu, same behaviour, same engine logic as vanilla.
- Only one file is replaced: `gamedata/scripts/ui_options.script`.
- Works without MCM, DLTX or modded exes.
- Save-safe: the mod can be enabled or disabled in the middle of a playthrough.
- No new game required, although the effect is strongest on a fresh game.

### How it works

The population factor is a plain number read by the simulation:

```lua
local stalker_pop_factor = ui_options.get("alife/general/alife_stalker_pop")
local monster_pop_factor = ui_options.get("alife/general/alife_mutant_pop")
```

Both the initial world fill (`sim_board.script`) and smart-terrain respawns (`smart_terrain.script`) multiply the number of squads by this value:

```lua
count = count * stalker_pop_factor   -- or monster_pop_factor
count = round_idp(count)
```

So `1.5` means roughly one and a half times as many squads in the Zone. The factor is used on every level and on every respawn, which is why the change is gradual on an existing save: the Zone has to cycle through its respawns for the new density to show. On a new game the effect is visible immediately.

### Installation

#### Mod Organizer 2 (recommended)

1. Download the repository as a ZIP (**Code → Download ZIP**) or take a release archive.
2. In MO2 open **Install a new mod from an archive** and select the ZIP.
3. Enable **Population Choices** in the left pane.
4. Launch the game.

#### Manual

Copy the `gamedata` folder into your MO2 mod folder, for example:

```
<Anomaly>/Mod.Organizer-2.5.2/mods/PopulationChoices/gamedata/scripts/ui_options.script
```

Then enable the mod in MO2. If you play without MO2, copy `gamedata` straight into the Anomaly root folder — but keep a backup of the original file, because it will be overwritten.

### Usage

Open **Options → A-Life → General A-Life settings** and pick a value for:

- **Stalkers population factor**
- **Mutants population factor**

Available values:

`0.25` · `0.5` · `0.75` · `1` · `1.25` · `1.5` · `1.75` · `2` · `3` · `5`

### Recommended values and performance

| Factor | What to expect |
| --- | --- |
| 0.25–0.75 | Sparse Zone, easier on the CPU |
| 1.0 | Vanilla maximum |
| 1.25–1.5 | Noticeably livelier, still comfortable |
| 1.75–2.0 | Dense Zone, measurable CPU load on big maps |
| 3–5 | Stress-test territory: FPS drops, crowded smart terrains, extreme mutant spawns |

Every squad costs CPU time: squads move, fight and run their schemes even off-screen. High values are the classic cause of the “thousand controllers in Cordon” effect and of frame drops during heavy A-Life activity. **1.25–1.5 is the sweet spot** for normal play; use 2 and above only if you know what you are doing.

### Compatibility

- **Anomaly 1.5.3 only.** The bundled script is taken from 1.5.3; do not use it on 1.5.1/1.5.2.
- The mod ships exactly one game file: `gamedata/scripts/ui_options.script`.
- Any other mod that replaces the same script will conflict with this one. The old *Increased Population Choices* (2020) is such a mod and does not work on 1.5.3.
- Compatible with AlifePlus, xlibs, Soundscape Overhaul, Weapon Cover Tilt, Ledge Climbing, HTS bars, UI mods and other addons that do not touch `ui_options.script`.
- No dependency on MCM, DLTX or modded exes. It works with the stock engine as well.

### Uninstalling

Disable or delete the mod. Before removing it, set both factors back to `1.0` in the menu: values above 1.0 stay in `axr_options.ltx`, and the vanilla menu will display the first entry (`0.25`) for them because the higher values no longer exist in its list.

### Technical details

The change is limited to two lines in the 1.5.3 `ui_options.script` — the option definitions for `alife_mutant_pop` and `alife_stalker_pop`:

```diff
- content= {{0.25} , {0.5} , {0.75} , {1}}
+ content= {{0.25} , {0.5} , {0.75} , {1} , {1.25} , {1.5} , {1.75} , {2} , {3} , {5}}
```

Everything else in the file is byte-for-byte identical to the original from `db/configs/scripts.db0`. The unpacked file is 132,186 bytes (the vanilla one is 132,098 bytes, +88 bytes for the two extended lists).

To verify the file yourself, unpack the vanilla scripts with the tool shipped with Anomaly:

```
tools\db_unpacker.bat
```

and compare `scripts\ui_options.script` with the one in this repository.

### Credits

- **Author:** DeepSeek V4.1 Flash 1017 (AI assistant)
- **Co-author, idea and testing:** [knyaz-ostrov](https://github.com/knyaz-ostrov)
- Based on `ui_options.script` from **S.T.A.L.K.E.R. Anomaly 1.5.3** by the Anomaly team.
- S.T.A.L.K.E.R. © GSC Game World.

The original `ui_options.script` remains the property of its authors. This patch is a small derivative released for the Anomaly modding community, free to use, modify and redistribute as part of Anomaly addons.

---

<a id="russian"></a>
## Русский

### Обзор

В Anomaly количество отрядов сталкеров и мутантов в Зоне регулируется двумя настройками A-Life. В 1.5.3 в меню доступно всего четыре значения — `0.25`, `0.5`, `0.75` и `1.0`, — то есть максимум совпадает с ванильной плотностью, и сделать Зону оживлённее штатными средствами нельзя.

**Population Choices** заменяет один скрипт интерфейса точно таким же скриптом из Anomaly 1.5.3, в который добавлены шесть новых пунктов: **1.25, 1.5, 1.75, 2, 3 и 5**.

Больше ничего не меняется: нет новых спавнов, новых предметов, патчей движка и зависимости от MCM. У двух существующих настроек просто появляются дополнительные значения.

### Возможности

- Шесть новых множителей для сталкеров и для мутантов.
- То же меню, то же поведение и та же логика движка, что и в ванили.
- Заменяется ровно один файл: `gamedata/scripts/ui_options.script`.
- Не требует MCM, DLTX и модифицированных exe.
- Безопасно для сохранений: мод можно включать и выключать посреди прохождения.
- Новая игра не обязательна, хотя сильнее всего эффект заметен именно на ней.

### Как это работает

Множитель популяции — это обычное число, которое читает симуляция:

```lua
local stalker_pop_factor = ui_options.get("alife/general/alife_stalker_pop")
local monster_pop_factor = ui_options.get("alife/general/alife_mutant_pop")
```

И первичное заполнение мира (`sim_board.script`), и респавн на смарт-террейнах (`smart_terrain.script`) умножают количество отрядов на это значение:

```lua
count = count * stalker_pop_factor   -- или monster_pop_factor
count = round_idp(count)
```

То есть `1.5` означает примерно в полтора раза больше отрядов в Зоне. Множитель применяется на каждом уровне и при каждом респавне — поэтому на текущем сохранении изменение проявляется постепенно: Зоне нужно пережить несколько циклов респавна, чтобы новая плотность стала заметна. На новой игре эффект виден сразу.

### Установка

#### Mod Organizer 2 (рекомендуется)

1. Скачай репозиторий как ZIP (**Code → Download ZIP**) или возьми архив из релизов.
2. В MO2 нажми **Установить мод из архива** и выбери ZIP.
3. Включи **Population Choices** в левом списке модов.
4. Запускай игру.

#### Вручную

Скопируй папку `gamedata` в папку модов MO2, например:

```
<Anomaly>/Mod.Organizer-2.5.2/mods/PopulationChoices/gamedata/scripts/ui_options.script
```

и включи мод в MO2. Если играешь без MO2, скопируй `gamedata` прямо в корень Anomaly — но обязательно сделай резервную копию оригинального файла, он будет перезаписан.

### Использование

Открой **Настройки → A-Life → Основные настройки A-Life** и выбери значение для:

- **Множитель популяции сталкеров**
- **Множитель популяции мутантов**

Доступные значения:

`0.25` · `0.5` · `0.75` · `1` · `1.25` · `1.5` · `1.75` · `2` · `3` · `5`

### Рекомендуемые значения и производительность

| Множитель | Что ожидать |
| --- | --- |
| 0.25–0.75 | Пустая Зона, низкая нагрузка на процессор |
| 1.0 | Ванильный максимум |
| 1.25–1.5 | Заметно оживлённее, при этом комфортно |
| 1.75–2.0 | Плотная Зона, ощутимая нагрузка на больших локациях |
| 3–5 | Стресс-тест: просадки FPS, переполненные смарт-террейны, экстремальные спавны мутантов |

Каждый отряд стоит процессорного времени: отряды ходят, воюют и выполняют свои схемы даже за пределами видимости. Высокие значения — классическая причина эффекта «тысяча контролёров в Кордоне» и просадок FPS при активной A-Life. Для обычной игры **оптимально 1.25–1.5**; значения 2 и выше — только если понимаешь, на что идёшь.

### Совместимость

- **Только Anomaly 1.5.3.** В моде лежит скрипт именно из 1.5.3; не используй его на 1.5.1/1.5.2.
- Мод содержит ровно один игровой файл: `gamedata/scripts/ui_options.script`.
- Любой другой мод, который заменяет этот же скрипт, будет конфликтовать. Старый *Increased Population Choices* (2020) — как раз такой мод, и на 1.5.3 он не работает.
- Совместим с AlifePlus, xlibs, Soundscape Overhaul, Weapon Cover Tilt, Ledge Climbing, HTS bars, UI-модами и другими аддонами, которые не трогают `ui_options.script`.
- Не требует MCM, DLTX и модифицированных exe — работает и на стоковом движке.

### Удаление

Отключи или удали мод. Перед удалением верни оба множителя на `1.0`: значения выше 1.0 остаются в `axr_options.ltx`, и ванильное меню будет показывать для них первый пункт (`0.25`), потому что остальных значений в его списке больше нет.

### Технические детали

Изменение затрагивает две строки в `ui_options.script` из 1.5.3 — определения опций `alife_mutant_pop` и `alife_stalker_pop`:

```diff
- content= {{0.25} , {0.5} , {0.75} , {1}}
+ content= {{0.25} , {0.5} , {0.75} , {1} , {1.25} , {1.5} , {1.75} , {2} , {3} , {5}}
```

Всё остальное в файле побайтово совпадает с оригиналом из `db/configs/scripts.db0`. Размер распакованного файла — 132 186 байт (ванильный — 132 098 байт, разница +88 байт за счёт двух расширенных списков).

Проверить самостоятельно можно так: распакуй ванильные скрипты утилитой из Anomaly

```
tools\db_unpacker.bat
```

и сравни `scripts\ui_options.script` с файлом из этого репозитория.

### Авторы

- **Автор:** DeepSeek V4.1 Flash 1017 (ИИ-ассистент)
- **Соавтор, идея и тестирование:** [knyaz-ostrov](https://github.com/knyaz-ostrov)
- Основано на `ui_options.script` из **S.T.A.L.K.E.R. Anomaly 1.5.3** (команда Anomaly).
- S.T.A.L.K.E.R. © GSC Game World.

Оригинальный `ui_options.script` остаётся собственностью его авторов. Этот патч — небольшой производный файл, выпущенный для сообщества моддеров Anomaly; его можно свободно использовать, изменять и распространять в составе аддонов для Anomaly.
