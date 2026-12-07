# Работа с проектом и доставка

## Рабочие среды

Рабочая папка Windows - `E:/OBLOV PROJECTS/SKILLS/aitek-kcod-brandbook`. Запрос Codex App Server `skills/list` 07.12.2026 обнаружил включённый проектный навык в [пакете](.agents/skills/aitek-landing-brandbook/SKILL.md). Для проверки в новом чате выбери эту папку в Codex, затем вызови `$aitek-landing-brandbook` или опиши обычную задачу создания брендбука страницы АйТек.

Команда `codex app "E:/OBLOV PROJECTS/SKILLS/aitek-kcod-brandbook"` открывает папку в приложении на поддерживаемой установке. После запуска запись создали через `project/create`. Повторный запуск App Server вернул тот же корень и ID `01a24fc8-f4e1-7a50-9b0d-cd534b0a9b09`. Список проектов текущего окна эту запись ещё не показал. Для работы в Claude Code, Hermes или других проектах нужен выпуск всего пакета в их действующий каталог навыков и отдельная проверка в новой сессии.

## Проверки

- `python <путь-к-sozdat-skill>/scripts/sozdat.py check .agents/skills/aitek-landing-brandbook` из корня проекта.
- Открой [пробный результат](artifacts/07-progon/setevaya-infrastruktura/DESIGN.md) и сопоставь с [входом](sources/inputs/setevaya-infrastruktura.md) и [критериями](.agents/skills/aitek-landing-brandbook/references/priemka.md).
- [index.html](index.html) открывается локально с вложенными ресурсами. Для рабочего результата переходи по ссылкам относительного пути в корне проекта.

## Публикация

[Существующая витрина КЦОД](https://alexeygoblov.github.io/aitek-kcod-brandbook/) обслуживается GitHub Pages из корня публичной ветки `main`. 07.12.2026 API GitHub Pages показал сборку `83fcd5296e6590f1951dadb2d6cf07fc89fc0047` со статусом `built`. Страница проверена в браузере.

Перед отправкой проверяй, что предназначено для открытого доступа. Выдержки из внутренних документов, рабочие журналы, закрытые исходники и лицензионные материалы требуют отдельно согласованного места выпуска. Git и установка навыка проверяются отдельно от витрины.
