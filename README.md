# Experienced Pixel Dungeon (Russian Localization) На момент 12.04.2026

**Это неофициальная русская локализация** мода Experienced Pixel Dungeon (Redone). 
Оригинальный проект был заброшен автором и переведен в архив, поэтому данный форк создан для доступности игры для русскоязычного сообщества.
Просьба - Если хотите сделать собственный fork/mod, обратитесь к оригиналу этого форка [Experienced-Pixel-Dungeon-Redone](https://github.com/TrashboxBobylev/Experienced-Pixel-Dungeon-Redone) Там находится информация которая понадобится если вы хотите превнести что-то новое.

## 📥 Загрузка (Download)
**Последнюю готовую сборку (APK) можно найти в разделе Releases.**

---

## Об игре / About
Experienced Pixel Dungeon (Redone) — это традиционный рогалик-песочница с открытым исходным кодом. Игра отличается высокой степенью "гринда", рандомизированными уровнями, множеством врагов и сотнями предметов для сбора. Присутствуют некоторые оригинальные мобы и предметы от [TrashboxBobylev](https://github.com/TrashboxBobylev).
Мод/Форк разработан [TrashboxBobylev](https://github.com/TrashboxBobylev).
Основано на исходном коде [Shattered Pixel Dungeon](https://github.com/00-Evan/shattered-pixel-dungeon) от разработчика [00-Evan](https://shatteredpixel.com).

### Изменения в этом форке:
* **Полный перевод:** Все `.properties` файлы переведены на русский язык.
* **Исправленная сборка:** Исправлены одна проблемы с зависимостями (gdx-controllers), которые мешали компиляции проекта в 2026 году. (Не используйте снэпшоты(их порой удаляют))
* **Поддержка:** Возможность сборки актуальных APK и Desktop-версий.

---

Если вы хотите собрать игру самостоятельно, используйте следующие команды:
* **Android:** `./gradlew assembleDebug`
* **Desktop:** `./gradlew desktop:debug`
* Не забудьте указать свой local.properties.

Инструкции по настройке окружения (на английском) находятся в папке `/docs`.

## Благодарности / Credits
* **TrashboxBobylev** — автор оригинального мода Experienced PD.
* **00-Evan** — создатель Shattered PD, на котором основаны все моды. 

---
*Примечание: Оригинальный репозиторий находится в архиве и не принимает Pull Request-ы. Данный проект создан по моей прихоти.*
*[Оригинальный ReadMe.md](https://github.com/TrashboxBobylev/Experienced-Pixel-Dungeon-Redone/blob/master/README.md).*
*Если хотите работать с кодо то перейдите к оригинальным проектам и прочитайте ReadMe.md там. Я не включил ту часть записи, так как это всего лишь форк форка с переводом*
Или вот оригинал:
# Experienced Pixel Dungeon

Experienced Pixel Dungeon (Redone) is an open-source pretty grindy traditional roguelike dungeon sandbox with randomized levels, enemies and opportunities to abuse the game, and hundreds of items to collect and grind for. Its based on the [source code of Shattered Pixel Dungeon](https://github.com/00-Evan/shattered-pixel-dungeon), by [00-Evan](https://shatteredpixel.com).

Experienced Pixel Dungeon currently compiles for Android and Desktop platforms. You can find official releases of the game on:

[![Get it on Google Play](https://shatteredpixel.com/assets/images/badges/gplay.png)](https://play.google.com/store/apps/details?id=com.trashboxbobylev.experiencedpixeldungeon.redone)
[![Github Releases](https://shatteredpixel.com/assets/images/badges/github.png)](https://github.com/TrashboxBobylev/Experienced-Pixel-Dungeon-Redone/releases)

If you like this game, you can't! [Support Evan Debenham](https://www.patreon.com/ShatteredPixel), who made Shattered, instead.

The game also has *no* translation project hosted on Transifex.

Note that **this repository does not accept pull requests!** The code here is provided in hopes that others may find it useful for their own projects, not to allow community contribution. Issue reports of all kinds (bug reports, feature requests, etc.) are welcome. Or not. I don't actually know.

If you'd like to work with the code, you can find the following guides in `/docs`:
- [Compiling for Android.](docs/getting-started-android.md)
    - **[If you plan to distribute on Google Play please read the end of this guide.](docs/getting-started-android.md#distributing-your-apk)**
- [Compiling for desktop platforms.](docs/getting-started-desktop.md)
- [Compiling for iOS, for people dancing mad enough to try it.](docs/getting-started-ios.md)
- [Recommended changes for making your own version.](docs/recommended-changes.md)
