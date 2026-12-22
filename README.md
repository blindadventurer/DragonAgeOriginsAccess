# DAO Access

**Этот проект переехал и здесь больше не обновляется.** Новая версия мода, общая для Dragon Age: Origins и Dragon Age II: https://github.com/blindadventurer/DragonAgeAccess

**This project has moved and is no longer updated here.** The current mod, for both Dragon Age: Origins and Dragon Age II: https://github.com/blindadventurer/DragonAgeAccess

Мод, который делает Dragon Age: Origins доступной для незрячих игроков: игра говорит через экранный диктор.

English below.

## Что это

- DAO Access подключается к игре и озвучивает её через ваш экранный диктор с помощью библиотеки Prism. Проверено с NVDA.
- Мод говорит по-русски. Тексты самой игры звучат на языке, выбранном в игре.
- Это ранняя тестовая версия. Пройдены пролог, Остагар, Дикие земли Коркари и Лотеринг. Многое уже работает, многое ещё нет. Пожалуйста, сообщайте о проблемах во вкладке Issues.
- Есть соседний проект для Dragon Age II на той же основе: https://github.com/blindadventurer/DragonAge2Access

## Что уже умеет

- Читает меню: главное меню, настройки, создание персонажа целиком (раса, класс, внешность, характеристики, навыки, таланты, имя), диалоги с вариантами ответа.
- Инвентарь, лист персонажа, повышение уровня, умения, специализации, магазин: разделы переключаются стрелками влево и вправо, предметы читаются с описанием, покупка и продажа работают.
- Подарки спутникам, одобрение спутников, травмы.
- Выбор отряда в лагере.
- В мире есть сканер: список того, что вокруг, с расстоянием и направлением, по категориям: персонажи, статисты, добыча, объекты, выходы, места, задания, отряд, враги.
- Автоходьба к выбранному объекту, отмена клавишами движения.
- Текст текущего задания и подсказка, куда идти.
- Бой: список ближайших врагов, атака клавишей Enter, здоровье врагов и отряда, сообщения об убитых.
- Панель быстрого доступа: названия умений, перезарядка, включённые режимы.

## Что нужно

- Dragon Age: Origins - Ultimate Edition (проверено на версии GOG).
- Windows, экранный диктор (NVDA рекомендуется).
- Мод проверен только на файле игры DAOrigins.exe версии 1.05.13263.0 (GOG). На других сборках (Steam, EA app) он может не заработать. Если так случилось, приложите журнал мода к сообщению об ошибке.
- Рекомендуется включить для DAOrigins.exe флаг Large Address Aware (доступ к 4 ГБ памяти), например программой 4GB Patch. Без него игра в больших локациях упирается в предел памяти в 2 ГБ и вылетает. Сделайте копию exe перед этим.

## Установка

1. Скачайте архив из раздела Releases справа на странице.
2. В архиве две папки: bin_ship и override.
3. Содержимое папки bin_ship скопируйте в папку bin_ship игры, например: C:\GOG Games\Dragon Age Origins\bin_ship. Там появятся файл dinput8.dll и папка scripts.
4. Файл daoaccess.gfx из папки override скопируйте в папку Документы\BioWare\Dragon Age\packages\core\override. Если папки override нет, создайте её.
5. Запустите игру как обычно.
6. При запуске вы услышите «Dragon Age Access загружен».

Совет: игра приближает и отдаляет камеру клавишами Page Up и Page Down. Мод использует эти клавиши для сканера. Снимите их с камеры: в файле Документы\BioWare\Dragon Age\Settings\KeyBindings.ini у строк ZoomIn_1 и ZoomOut_1 поставьте значение (UNASSIGNED). Сделайте копию файла перед этим. Колесо мыши продолжит управлять камерой.

## Удаление

- Из папки bin_ship игры удалите файл dinput8.dll, файл scripts\DAOAccess.asi и папку scripts\DAOAccess.
- Из папки Документы\BioWare\Dragon Age\packages\core\override удалите файл daoaccess.gfx.

## Основные клавиши

В меню:

- Стрелки вверх и вниз: двигаться по пунктам.
- Enter: нажать.
- Tab и Shift+Tab: следующая и предыдущая группа пунктов.
- Стрелки влево и вправо: менять значение (списки выбора, ползунки, очки характеристик). В инвентаре, листе персонажа, повышении уровня и магазине: переключать разделы.
- Home и End в списке: первый и последний пункт раздела.
- Пробел: описание предмета или умения. В диалоге: повторить реплику собеседника.
- Shift+Enter на оружии в рюкзаке: надеть во вторую руку.

В мире:

- Page Down и Page Up: следующий и предыдущий объект в сканере.
- Ctrl+Page Down и Ctrl+Page Up: категория сканера.
- Home: повторить текущий объект. В бою: состояние боя.
- Shift+Home: здоровье, травмы и расстояние до каждого в отряде.
- End: идти к выбранному объекту. Клавиши движения отменяют ходьбу.
- Shift+End: позвать отставших спутников к себе.
- Enter: действие с выбранным объектом: поговорить, открыть, взять, атаковать.
- Правая и левая квадратная скобка (Ъ и Х): следующий и предыдущий ближайший враг.
- Delete: текст текущего задания, повторное нажатие: следующее задание.
- Shift+Delete: одобрение спутников.
- Backspace: панель быстрого доступа.
- Клавиши 1-0: умения игры, мод называет умение или его состояние.
- F1-F4: выбор персонажа отряда, мод называет его и здоровье.

## Журнал

Мод пишет журнал в bin_ship\scripts\DAOAccess.log. Если что-то не так, приложите этот файл к сообщению об ошибке.

## Сборка из исходников

- Нужен Visual Studio с инструментами C++ для x86.
- Нужны Java и FFDec 26.5.0 (https://github.com/jindrapetrik/jpexs-decompiler), распакованный в папку vendor\ffdec-26.5.0. Им собирается Flash-агент для меню (src\agent).
- Нужен Python 3.
- build.ps1 собирает build\DAOAccess.asi и build\daoaccess.gfx.
- deploy.ps1 собирает и копирует мод в игру. Путь к игре записан в начале файла.
- make_release.ps1 -Version X собирает архив релиза в папку release.
- Папка tools: скрипты на Python для изучения exe, архивов и таблиц игры.
- NOTEBOOK.md: рабочий журнал проекта: что доказано, что нет, история тестов.

## Лицензия

MIT, см. LICENSE. Prism распространяется по лицензии MPL-2.0, Ultimate ASI Loader по лицензии MIT.

Dragon Age: Origins принадлежит Electronic Arts и BioWare. Этот проект с ними не связан.

---

# DAO Access (English)

A mod that makes Dragon Age: Origins playable for blind players: the game speaks through your screen reader.

## What it is

- DAO Access hooks into the game and speaks it through your screen reader with the Prism library. Tested with NVDA.
- The mod's own messages are in Russian for now; the game's texts are spoken in the game's language. Translations are welcome.
- This is an early test version: the prologue, Ostagar, the Korcari Wilds and Lothering have been played. Please report problems in Issues.
- A sister project for Dragon Age II is built on the same code: https://github.com/blindadventurer/DragonAge2Access

## Features

- Menus read aloud: main menu, options, the whole character creation, conversations with their replies.
- Inventory, character record, level-up, abilities, specialisations and the store, with sections on Left and Right, item descriptions, buying and selling.
- Gifts to companions, approval, injuries.
- Party selection at camp.
- An object scanner in the world: what is around you, with distance and direction, by category (characters, extras, loot, objects, exits, places, quests, party, enemies).
- Walking to the selected object by itself; movement keys cancel it.
- Current quest text and hints where to go.
- Combat: nearest enemies, attack with Enter, enemy and party health, kill reports.
- Quickbar: ability names, cooldowns, sustained modes.

## Requirements

- Dragon Age: Origins - Ultimate Edition (proven on the GOG version).
- Windows and a screen reader (NVDA recommended).
- Proven only on DAOrigins.exe 1.05.13263.0 (GOG). Other builds (Steam, EA app) may not work; please attach the mod's log to a report.
- Setting the Large Address Aware flag on DAOrigins.exe (for example with 4GB Patch) is recommended: without it the game hits its 2 GB memory limit in large areas and crashes. Back up the exe first.

## Install

1. Download the archive from Releases.
2. The archive holds two folders, bin_ship and override.
3. Copy the contents of bin_ship into the game's bin_ship folder: dinput8.dll and a scripts folder appear there.
4. Copy daoaccess.gfx from override into Documents\BioWare\Dragon Age\packages\core\override (create the folder if it is missing).
5. Start the game as usual.
6. You hear "Dragon Age Access загружен" at start.

Tip: the game zooms the camera with Page Up and Page Down, which the scanner uses. Unbind them: in Documents\BioWare\Dragon Age\Settings\KeyBindings.ini set ZoomIn_1 and ZoomOut_1 to (UNASSIGNED) (back up the file first). The mouse wheel still zooms.

## Uninstall

Delete dinput8.dll, scripts\DAOAccess.asi and the scripts\DAOAccess folder from the game's bin_ship, and daoaccess.gfx from Documents\BioWare\Dragon Age\packages\core\override.

## Keys

Menus: Up and Down move, Enter presses, Tab and Shift+Tab jump between groups, Left and Right change values (pickers, sliders, attribute points) and switch sections on the inventory, record, level-up and store screens, Home and End first and last item of a section, Space item or ability description (in a conversation: repeat the other person's line), Shift+Enter on a backpack weapon equips it in the off hand.

World: Page Down / Page Up next and previous object, Ctrl+Page Down / Page Up category, Home repeat (in a fight: combat status), Shift+Home party health, injuries and distance, End walk to the object (movement keys cancel), Shift+End call lagging companions, Enter act on the object (talk, open, take, attack), ] and [ next and previous nearest enemy, Delete current quest text (again: next quest), Shift+Delete companion approval, Backspace quickbar, 1-0 the game's abilities (named by the mod), F1-F4 select a party member.

## Log

The mod writes bin_ship\scripts\DAOAccess.log. Attach it to bug reports.

## Building

Visual Studio with the x86 C++ tools, Java with FFDec 26.5.0 extracted to vendor\ffdec-26.5.0 (compiles the Flash menu agent in src\agent), and Python 3. build.ps1 builds build\DAOAccess.asi and build\daoaccess.gfx, deploy.ps1 builds and copies into the game (game path at the top), make_release.ps1 -Version X makes the release archive. tools\ holds Python scripts that study the game's exe, archives and tables. NOTEBOOK.md is the project's working log.

## Licence

MIT, see LICENSE. Prism is MPL-2.0, Ultimate ASI Loader is MIT. Dragon Age: Origins belongs to Electronic Arts and BioWare; this project is not affiliated with them.
