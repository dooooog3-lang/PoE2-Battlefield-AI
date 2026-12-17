<div align="center">

# PoE2 Battlefield AI

**Помощник по армиям в Path of Exile 2**  
Army planning and battle advice for Path of Exile 2

**[Скачать для Windows · Download for Windows](https://github.com/dooooog3-lang/PoE2-Battlefield-AI/releases/download/v0.5.7.3/PoE2_Battlefield_AI_V0.5.7.3_Portable_Win64.rar)**  
v0.5.7.3 · Windows 10 / 11 x64 · RAR · 24 MB · RU / EN

[Русский](#русский) · [English](#english) · [Все версии / All releases](https://github.com/dooooog3-lang/PoE2-Battlefield-AI/releases)

</div>

| Кого взять против врага · Counter picks | Где найти отряд · Commander lookup |
| :---: | :---: |
| ![Отряды в армии и доступные улучшения](counter-picks.png) | ![Шесть щитоносцев у Кастриана](commander.png) |

## Русский

Стоит ли нанимать бойцов перед сражением? Иногда нужный отряд уже есть у другого командира. Помощник сравнивает снимки твоих армий и карточки врага, показывает полезные способности и подсказывает, где искать подкрепление.

### Первый бой

1. **Распакуй архив целиком** в папку с правом записи и открой `BattlefieldAI.exe`. Установка не нужна. Клавиша **F1** открывает пример.
2. **Сними армию.** Открой в игре **Your Army**, покажи резерв и армии командиров. Нажми **Ctrl + F8**. Клавишу можно сменить рядом с кнопкой «Снимок».
3. **Проверь противника.** Открой событие на карте и снова нажми **Ctrl + F8**. Увидишь порог входа, оценку преимущества и подсказки по составу. В «Анализе противника» можно посмотреть, против кого полезен каждый отряд.
4. **Проверь расстановку.** На экране Battlefield нажми ту же комбинацию до начала боя. Помощник предложит позиции и отметит участок, где пригодится твоя помощь. Звёздочка у метки означает, что видна только часть вражеской армии.

**Отряды командиров.** Программа отдельно запоминает составы Альтеи, Вандроса и Кастриана. Например, если у Кастриана есть Gemling Shieldbearer, голубая подсказка покажет их количество и способность снижать дальний урон. В расчёт твоей армии они попадут после перевода в игре. После перевода обнови оба снимка.

**Походы командиров.** Открой «Походы командиров» в левом меню. В памятке по T15 есть ориентиры по мощи одной армии и советы, когда лучше пополнить войска. Снимок карты не нужен.

**Развитие города.** Выбери фракцию для плана строительства с нуля. Сними дерево построек в River Keep, чтобы увидеть следующий шаг. Для сравнения защитников сначала сними Your Army, затем Defend the Castle.

**Как читать прогноз.** Оценка преимущества учитывает составы, численность и способности. Шанс победы показывается отдельно, когда накоплено достаточно подтверждённых результатов. Модель может ошибаться. Если отряд или число распознаны неверно, проверь их в «Диагностике».

<details>
<summary><b>Города, наём и история боёв</b></summary>

На «Обзоре» выбери город, чтобы сравнить фракции и посмотреть, в каких зданиях нанимают бойцов. Помощник найма оценивает конкретную партию для твоего состава. В истории можно подтвердить результат сражения, а в разделе «Анализ противника» сохранить разбор в HTML.

![Выбор города и примеры найма у эзомитов](strongholds-ru.png)

</details>

**Для запуска** нужны .NET Framework 4.8 и распознавание текста Windows для языка игры. При обновлении закрой помощник и сделай резервную копию `battlefield.sqlite`. Эта база создаётся рядом с программой. Делись исходным архивом, чтобы сохранить свои настройки и историю при себе.

## English

Before spending gold on recruits, check whether another commander already has the troops you need. The assistant compares snapshots of your armies and the enemy card, explains useful abilities and points you to the right stack.

### First battle

1. **Extract the entire archive** to a writable folder and run `BattlefieldAI.exe`. No installer is required. Press **F1** for a demo.
2. **Capture your roster.** Open **Your Army** in the game with the reserve and commanders visible. Press **Ctrl + F8**. Change the shortcut next to **Capture** if needed.
3. **Inspect the enemy.** Open an event on the map and press the shortcut again. Check the power requirement, estimated advantage and counter picks. **Enemy analysis** lists the targets of each useful ability.
4. **Plan deployment.** On the Battlefield screen, press the shortcut before starting the fight. The assistant suggests positions and marks the front where you could help. An asterisk means only part of the enemy lineup was visible.

**Commanders.** Althea, Vandros and Castrian have separate rosters. A blue panel shows the owner, stack size and useful ability from your last scan. To include that stack in your army forecast, move it in the game and scan both screens again.

**Commander maps.** Open **Commander maps** in the sidebar for suggested army strength per commander on T15 maps and advice on when to replenish troops. No map capture is needed.

**Stronghold.** Choose a faction for a building plan from scratch. Capture the building tree in River Keep for the next step. To compare defenders, capture Your Army followed by Defend the Castle.

**Reading the forecast.** Estimated advantage reflects the lineups, troop counts and abilities. Win probability is a separate estimate that needs enough confirmed battle results. Predictions can be wrong. If a portrait or count looks off, review it in **Diagnostics**.

<details>
<summary><b>Strongholds, hiring and battle history</b></summary>

Open a stronghold on **Overview** to compare factions and recruitment buildings. The hiring advisor evaluates an offer for your current lineup. Confirm outcomes in **Battle history** or export an HTML report from **Enemy analysis**.

![Ezomyte stronghold overview with recruitment examples](strongholds-en.png)

</details>

**Requirements** include .NET Framework 4.8 and Windows OCR for the game language. Before updating, close the app and back up `battlefield.sqlite`. This local database is created next to the app. Share the original archive to keep your history and settings private.

---

Неофициальный помощник сообщества. Проект не связан с Grinding Gear Games.  
Unofficial community tool. This project is independent of Grinding Gear Games.
