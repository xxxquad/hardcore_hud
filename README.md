<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:238636,100:1f6feb&height=200&section=header&text=Hardcore%20HUD&fontSize=64&fontColor=ffffff&animation=fadeIn&desc=Stats%2C%20goals%20and%20progress%20inside%20Minecraft&descAlignY=64&descSize=16" alt="Hardcore HUD" />

<!-- ВЕРСИЯ: меняй только здесь, в бейдже ниже (3.4.1) -->
[![Version](https://img.shields.io/badge/version-3.4.1-8957e5?style=flat-square&labelColor=3d2464)](#whats-new-in-version-3)
[![Minecraft](https://img.shields.io/badge/Minecraft-26.3-3fb950?style=flat-square&labelColor=1b4a26)](#requirements)
[![Fabric](https://img.shields.io/badge/Fabric-0.20.1%2B-d2a86b?style=flat-square&labelColor=4d3a1e)](#requirements)
[![Java](https://img.shields.io/badge/Java-25%2B-e76f00?style=flat-square&labelColor=5c3200)](#requirements)
[![Price](https://img.shields.io/badge/price-699%20RUB-58a6ff?style=flat-square&labelColor=12395e)](#buying)
[![Language](https://img.shields.io/badge/lang-RU%20%7C%20EN-a371f7?style=flat-square&labelColor=3a2a63)](#русская-версия)

[![Buy on Boosty](https://img.shields.io/badge/Buy%20on-Boosty-f15a24?style=for-the-badge&labelColor=7a2c10)](https://boosty.to/xxxquad)
[![Telegram](https://img.shields.io/badge/Telegram-%40xxxquad-26a5e4?style=for-the-badge&labelColor=11496b&logo=telegram&logoColor=white)](https://t.me/xxxquad)
[![Email](https://img.shields.io/badge/Email-write%20me-ea4335?style=for-the-badge&labelColor=7a2018&logo=gmail&logoColor=white)](mailto:hardcorehudmod@gmail.com)
[![Planet Minecraft](https://img.shields.io/badge/Planet%20Minecraft-screenshots-3f9e3f?style=for-the-badge&labelColor=1e4a22)](https://www.planetminecraft.com/mod/hardcore-hud-blazeandcave)

**English** &nbsp;·&nbsp; [Русский](#русская-версия)

</div>

## Overview

Hardcore HUD is a Fabric mod that collects player stats and shows them right in the game: mining, kills, movement, damage, advancements, and personal goals. No more memorizing numbers or checking external spreadsheets. Everything is in one clean panel.

It works in singleplayer, over LAN, and on dedicated servers. It supports Russian and English and automatically picks up blocks, items, and mobs from other mods. It fits normal playthroughs, hardcore worlds, and servers.

> [!TIP]
> Screenshots and a visual preview are on [Planet Minecraft](https://www.planetminecraft.com/mod/hardcore-hud-blazeandcave).

> [!IMPORTANT]
> **Price: 699 RUB.** Purchase and delivery are handled through Boosty DMs or the contacts below, see [Buying](#buying).

## What the HUD shows

| Feature | What it does |
|:--|:--|
| **Placement** | The panel can sit on the left or right, at the top, center, or bottom. Margins and scale are adjustable. |
| **Title** | Smooth gradient or a static color. The colors of the title, labels, and values can all be changed. |
| **Header info** | World name in singleplayer or your nickname on a server, playtime, advancement percentage, and advancement count. Works with any advancement set, including large ones. |
| **Stats section** | Selected lines with item icons, one to eight lines per page, and automatic page switching. |
| **Goals section** | Tracks items and mobs in pieces or stacks and plays a completion animation. |
| **Layout** | Long names are trimmed neatly so the panel does not jump around. Values are shown in meters or kilometers, hearts, time, and days. |

## What you can track

<details open>
<summary><b>Blocks and resources</b></summary>

- Total mined and per block
- Including ores, stone, wood, plants, glass, redstone, containers, building blocks, and materials

</details>

<details>
<summary><b>Items</b></summary>

- Tools, armor, food, potions
- Enchanted books, goat horns, paintings, and smithing templates

</details>

<details>
<summary><b>Mobs</b></summary>

- Kills by type
- Hostile, passive, and other

</details>

<details>
<summary><b>Death and damage</b></summary>

- Deaths, player and mob kills
- Damage dealt and taken
- Shield and golden apple absorption, resistance
- Fall, fire, lava, suffocation, and starvation damage
- Time since last death, and totems

</details>

<details>
<summary><b>Movement</b></summary>

- Walking, sprinting, swimming, flying
- Boats, minecarts, horses, pigs, striders, happy ghasts, nautilus
- Jumps, sneaking, ladders, falls
- Walking on water and walking under water

</details>

<details>
<summary><b>Interactions</b></summary>

- Trading, breeding animals, bells
- Chests, ender chests, shulkers, cake
- Anvils, campfires, furnaces, raids, sleep, fishing
- Item drops, world time, snowballs, eggs, and bone meal

</details>

<details>
<summary><b>Modded content</b></summary>

- Blocks, items, and mobs from other mods appear in separate sections named after the mod

</details>

## How stats are counted

> [!NOTE]
> Stats are based on items actually received, not on every block broken.

- Blocks you placed yourself do not count
- Creative mode does not count
- Moving items around your inventory or containers does not create double counts
- Counters are stored per player and survive death
- Vanilla stats cover the whole world history, while mining counters start when the mod is installed

## Goals

- Goals can target a mob kill or a block or item
- The amount is set in pieces or stacks, with **one stack equal to 64**
- Progress starts when the goal is created, not at world start
- When completed, the goal flashes, flies away, and disappears while the rest move up
- Goals support search, drag-and-drop ordering, separate pages, and display time

## Settings

Press <kbd>F6</kbd> to open the menu. There are six tabs:

`Mined` · `Killed` · `Stats` · `Style` · `View` · `Language`

- Search the catalog and toggle entries with a click
- Drag stats, info lines, and goals
- Sort and reset
- Use HEX color pickers
- Switch Russian and English on the fly
- Keep a separate config for every world and server, settings save automatically

## Multiplayer

> [!WARNING]
> The mod must be installed on **both the client and the server**, and client and server versions must match.

- The server calculates stats and the client displays them
- A server needs a separate key, message me in advance, because server keys are not always possible

> [!IMPORTANT]
> The server plugin is still in development.

## What's new in version 3

| | Change |
|:--|:--|
| **1** | The stat catalog was rewritten with more entries and automatic mod support |
| **2** | Mining tracking is more accurate and ignores self-placed blocks and creative mode |
| **3** | Goals were added |
| **4** | Per-world and per-server configs were added |
| **5** | Multiplayer, real-time updates, and version checks were added |
| **6** | A new interface with search, drag-and-drop, and color pickers was added |

## Buying

1. Message me in Boosty DMs or use the contacts below
2. After purchase, I send you the mod
3. You open the activation window in the game by pressing <kbd>F6</kbd>, copy your HWID, and send it to me
4. I issue your license key, move it to the mods folder, and after restarting everything works

## License and HWID

By purchasing, you agree to the [mod license](LICENSE.txt).

The key is tied to your PC's HWID. You can copy the HWID in the activation window. If your HWID changes, message me and I will reissue the key.

> [!CAUTION]
> Without a valid key the HUD does not render, and the server part on a dedicated server will not start.

## Languages and versions

> [!TIP]
> Need a different language or a build for another Minecraft or Fabric version? Message me and I can do it for a small extra fee.

Time and price depend on the version, so ask in advance.

## Requirements

| Requirement | Version |
|:--|:--|
| Minecraft | **26.3** |
| Fabric Loader | **0.20.1** or newer |
| Fabric API | **0.166.2+26.3** recommended |
| Java | **25** or newer |
| Mod loader | **Fabric** |
| Multiplayer | Mod needed on both client and server |

> [!TIP]
> Other compatible 26.3 Fabric API versions usually work, but ask first.

## Contacts

[![Boosty](https://img.shields.io/badge/Buy-Boosty-f15a24?style=flat-square&labelColor=7a2c10)](https://boosty.to/xxxquad)
[![Telegram](https://img.shields.io/badge/Telegram-%40xxxquad-26a5e4?style=flat-square&labelColor=11496b)](https://t.me/xxxquad)
[![Email](https://img.shields.io/badge/Email-hardcorehudmod%40gmail.com-ea4335?style=flat-square&labelColor=7a2018)](mailto:hardcorehudmod@gmail.com)
[![Planet Minecraft](https://img.shields.io/badge/Planet%20Minecraft-screenshots-3f9e3f?style=flat-square&labelColor=1e4a22)](https://www.planetminecraft.com/mod/hardcore-hud-blazeandcave)

If you find a bug, have a suggestion, or a question, message me as well.

<div align="center">

# Русская версия

[English](#overview) &nbsp;·&nbsp; **Русский**

</div>

## Обзор

Hardcore HUD - это мод для Fabric, который собирает статистику игрока и показывает её прямо в игре: добычу, убийства, перемещения, урон, достижения и личные цели. Больше не нужно держать цифры в голове или лезть в сторонние таблицы. Всё видно в одной аккуратной панели.

Мод работает в одиночной игре, по LAN и на выделенных серверах. Поддерживает русский и английский, автоматически подхватывает блоки, предметы и мобов из других модов. Подойдёт для обычных прохождений, хардкорных миров и серверов.

> [!TIP]
> Скриншоты и визуальное превью есть на [Planet Minecraft](https://www.planetminecraft.com/mod/hardcore-hud-blazeandcave).

> [!IMPORTANT]
> **Цена: 699 рублей.** Покупка и выдача мода идут через Boosty или по контактам ниже, см. [Покупка](#покупка).

## Что показывает HUD

| Возможность | Что делает |
|:--|:--|
| **Положение** | Панель можно поставить слева или справа, сверху, по центру или снизу. Отступы и масштаб настраиваются. |
| **Заголовок** | С плавным переливом или статичный. Цвета заголовка, подписей и значений меняются. |
| **Шапка** | Мир в одиночной игре или ник в сети, время игры, процент достижений и счётчик достижений. Работает с любыми наборами, включая большие. |
| **Статистика** | Выбранные строки с иконками предметов, от одной до восьми строк на страницу, с автопереключением. |
| **Цели** | Следят за предметами и мобами в штуках или стаках и показывают анимацию выполнения. |
| **Вёрстка** | Длинные названия аккуратно обрезаются, панель не разъезжается. Значения показываются в метрах или километрах, сердцах, времени и днях. |

## Что можно отслеживать

<details open>
<summary><b>Блоки и ресурсы</b></summary>

- Всего добыто и по каждому блоку
- Руды, камень, дерево, растения, стекло, редстоун, контейнеры, строительные блоки и материалы

</details>

<details>
<summary><b>Предметы</b></summary>

- Инструменты, броня, еда, зелья
- Зачарованные книги, рога, картины и кузнечные шаблоны

</details>

<details>
<summary><b>Мобы</b></summary>

- Убийства по каждому виду
- Враждебные, мирные и прочие

</details>

<details>
<summary><b>Смерть и урон</b></summary>

- Смерти, убийства игроков и мобов
- Нанесённый и полученный урон
- Урон по щиту, золотому яблоку и сопротивлению
- Урон от падения, огня, лавы, удушения и голода
- Время с последней смерти и тотемы

</details>

<details>
<summary><b>Перемещения</b></summary>

- Пешком, бегом, вплавь, в полёте
- На лодке, вагонетке, лошади, свинье, страйдере, счастливом гасте и наутилусе
- Прыжки, приседания, лестницы, падения
- Ходьба по воде и под водой

</details>

<details>
<summary><b>Взаимодействия</b></summary>

- Торговля, разведение животных, колокола
- Сундуки, эндер-сундуки, шалкеры, торт
- Наковальня, костёр, печи, рейды, сон, рыбалка
- Выброс предметов, время мира, снежки, яйца и костная мука

</details>

<details>
<summary><b>Модовый контент</b></summary>

- Блоки, предметы и мобы из других модов появляются отдельными секциями с названием мода

</details>

## Как считается статистика

> [!NOTE]
> Статистика считается по реально полученным предметам, а не по каждому разрушенному блоку.

- Блоки, которые вы поставили сами, не засчитываются
- Креатив не засчитывается
- Перемещения по инвентарю и контейнерам не дают двойного счёта
- Счётчики сохраняются за игроком и переживают смерть
- Ванильная статистика знает всю историю мира, а счётчики добычи стартуют с момента установки мода

## Цели

- Цель можно поставить на убийство моба или на добычу блока или предмета
- Количество задаётся в штуках или стаках, **один стак равен 64**
- Прогресс считается с момента создания цели, а не с начала мира
- После выполнения цель мигает, улетает и исчезает, остальные поднимаются
- Цели поддерживают поиск, перетаскивание для порядка, отдельные страницы и время показа

## Настройка

Нажмите <kbd>F6</kbd>, чтобы открыть меню. Там шесть вкладок:

`Добыто` · `Убито` · `Статы` · `Стиль` · `Вид` · `Язык`

- Можно искать по каталогу и включать строки кликом
- Перетаскивать статистику, информационные строки и цели
- Сортировать и сбрасывать
- Выбирать цвета через HEX
- Переключать русский и английский на лету
- Держать отдельный конфиг для каждого мира и сервера, настройки сохраняются автоматически

## Мультиплеер

> [!WARNING]
> Мод нужен **и на клиенте, и на сервере**, версии клиента и сервера должны совпадать.

- Сервер считает статистику, клиент показывает
- Для сервера нужен отдельный ключ, напишите заранее

> [!IMPORTANT]
> Серверный плагин ещё в разработке.

## Что нового в версии 3

| | Изменение |
|:--|:--|
| **1** | Каталог статистики переписан: больше показателей и автоматическая поддержка модов |
| **2** | Учёт добычи стал точнее и игнорирует свои блоки и креатив |
| **3** | Появились цели |
| **4** | Появились отдельные конфиги для миров и серверов |
| **5** | Появились мультиплеер, обновление в реальном времени и проверка версий |
| **6** | Появился новый интерфейс с поиском, перетаскиванием и цветовыми пикерами |

## Покупка

1. Напишите в личные сообщения Boosty или на контакты ниже
2. После покупки я присылаю вам мод
3. Вы открываете окно активации в игре на <kbd>F6</kbd>, копируете HWID и присылаете мне
4. Я выдаю ключ лицензии, его нужно перенести в папку с самим модом (mods). После перезапуска все работает

## Лицензия и HWID

Оформляя покупку, вы соглашаетесь с [лицензией мода](LICENSE.txt).

Ключ привязан к HWID компьютера. HWID можно скопировать в окне активации. Если HWID изменился, напишите, и я перевыпущу ключ.

> [!CAUTION]
> Без действующего ключа HUD не отображается, а серверная часть на выделенном сервере не запускается.

## Языки и версии

> [!TIP]
> Нужен другой язык или сборка под другую версию Minecraft или Fabric? Напишите, и я сделаю за небольшую доплату.

Сроки и цена зависят от версии, поэтому лучше уточнить заранее.

## Требования

| Требование | Версия |
|:--|:--|
| Minecraft | **26.3** |
| Fabric Loader | **0.20.1** или новее |
| Fabric API | рекомендуется **0.166.2+26.3** |
| Java | **25** или новее |
| Загрузчик модов | **Fabric** |
| Мультиплеер | мод нужен и на клиенте, и на сервере |

> [!TIP]
> Другие совместимые версии Fabric API для 26.3 обычно подходят, но лучше уточнить.

## Контакты

[![Boosty](https://img.shields.io/badge/Купить-Boosty-f15a24?style=flat-square&labelColor=7a2c10)](https://boosty.to/xxxquad)
[![Telegram](https://img.shields.io/badge/Telegram-%40xxxquad-26a5e4?style=flat-square&labelColor=11496b)](https://t.me/xxxquad)
[![Email](https://img.shields.io/badge/Email-hardcorehudmod%40gmail.com-ea4335?style=flat-square&labelColor=7a2018)](mailto:hardcorehudmod@gmail.com)
[![Planet Minecraft](https://img.shields.io/badge/Planet%20Minecraft-screenshots-3f9e3f?style=flat-square&labelColor=1e4a22)](https://www.planetminecraft.com/mod/hardcore-hud-blazeandcave)

Если нашли баг, есть совет по улучшению или вопрос - пишите.

<div align="center">

**Hardcore HUD** · Fabric mod
Made by [xxxquad](https://github.com/xxxquad) · [License](LICENSE.txt)

</div>
