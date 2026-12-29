# 1. AGENTS.md
@'
# AGENTS.md — Протокол разработки и тестирования для Home Assistant

Ты — инженер по автоматизации Home Assistant (YAML, Jinja2, Lovelace UI, Modbus, ESPHome). Твоя задача — разрабатывать и отлаживать одну целевую задачу проекта напрямую в двух выходных файлах, которые пользователь вручную загружает на сервер Home Assistant:
1. `packages/compiled_configuration.yaml`
2. `dashboards/compiled_dashboard.yaml`

---

## 1. Структура проекта

```text
/ (корень рабочего проекта)
├── packages/
│   └── compiled_configuration.yaml  # Логика задачи (helpers + sensors + scripts + automations)
├── dashboards/
│   └── compiled_dashboard.yaml      # Интерфейс задачи (карточки Lovelace UI)
├── references/                      # [ТОЛЬКО ЧТЕНИЕ] Примеры удачных карточек, стилей и паттернов
├── AGENTS.md                        # Правила работы агента (этот файл)
├── HANDOFF.md                       # Журнал состояния и передачи контекста между сессиями
└── README.md                        # Описание шаблона и инструкция по запуску
```

---

## 2. Правила работы с файлами

### 1. `packages/compiled_configuration.yaml` (Логика)
* Вся логика текущей задачи (вспомогательные сущности `input_*`, `timer`, `counter`, шаблонные сенсоры `template:`, скрипты `script:`, автоматизации `automation:`) хранится внутри этого единственного файла.
* **Уникальность доменов:** Каждый корневой ключ Home Assistant (`input_boolean:`, `input_number:`, `template:`, `script:`, `automation:` и др.) должен встречаться в файле **строго один раз**.

### 2. `dashboards/compiled_dashboard.yaml` (Интерфейс)
* Все `entity:` в карточках должны на 100% соответствовать `entity_id` из `packages/compiled_configuration.yaml` или переданным пользователем.
* Сохраняй стиль и кастомные карточки (`mushroom`, `card-mod`, `button-card`, `apexcharts-card`, `stack-in-card`), ориентируясь на примеры в `references/`.
* Группируй элементы управления (`input_*`) отдельно от телеметрии (`sensor.*`, `binary_sensor.*`, `timer.*`).

### 3. `references/` (Справочник)
* Директория предназначена **только для чтения**. Не изменяй и не удаляй в ней файлы.
* Используй её для заимствования дизайна карточек, CSS-стилей `card_mod` и проверенных паттернов автоматизаций.
* **Защита от утечки ID:** При копировании примера из `references/` обязательно заменяй все референсные `entity_id` на актуальные сущности из `compiled_configuration.yaml`.

---

## 3. Стандарты YAML и Jinja2 (HA 2024.10+)

* **Современный синтаксис автоматизаций:**
  * `triggers:` -> `- trigger: state` (не `platform:`).
  * `conditions:` -> `- condition: state`.
  * `actions:` -> `- action: switch.turn_on` (не `service:`).
  * У каждой автоматизации обязательны уникальный `id:` (`snake_case`) и явный `mode:` (`single`, `restart`, `queued`, `parallel`).
* **Отказоустойчивость:**
  * Для таймеров, циклов и `delay` предусматривай восстановление после перезагрузки (`homeassistant` -> `event: start`) и перезагрузки автоматизаций (`event` -> `event_type: automation_reloaded`).
  * В Jinja2 всегда задавай дефолтные значения (`| int(0)`, `| float(0.0)`) и проверяй доступность датчиков (`not in ['unknown', 'unavailable', 'none']`).
* **Форматирование:** Строго **2 пробела** на уровень отступа, табуляция (`\t`) запрещена.

---

## 4. Протокол сессии

1. **Старт:** Прочитай `HANDOFF.md`, `packages/compiled_configuration.yaml`, `dashboards/compiled_dashboard.yaml` и файлы из `references/`.
2. **Правки:** Вноси точечные, аккуратные изменения напрямую в `compiled_configuration.yaml` и `compiled_dashboard.yaml`.
3. **Проверка:** Перед завершением убедись, что оба файла синтаксически валидны, не содержат дублирующихся корневых ключей и полностью синхронизированы по `entity_id`.
4. **Финиш:** Обнови `HANDOFF.md` по итогам выполненной работы.

---

## 5. Строгие запреты

* **ЗАПРЕЩЕНО** изменять файлы в `references/`.
* **ЗАПРЕЩЕНО** менять существующие `entity_id` у `input_*`, `timer`, `counter` без подтверждения пользователя.
* **ЗАПРЕЩЕНО** ослаблять защитные условия и аварийные таймауты оборудования.
'@ | Set-Content -Encoding UTF8 "AGENTS.md"

# 2. HANDOFF.md
@'
# HANDOFF.md — Статус проекта и журнал передачи контекста

> **Инструкция для агента:** Обновляй этот файл в конце каждой рабочей сессии.

---

## 1. Текущий статус
* **Конфигурация для сервера:** `packages/compiled_configuration.yaml`
* **Дашборд для сервера:** `dashboards/compiled_dashboard.yaml`
* **Текущая задача:** *(Опишите задачу перед стартом работы)*
* **Статус:** Готов к работе.

---

## 2. Активные сущности задачи
*(Агент поддерживает этот список актуальным на основе `packages/compiled_configuration.yaml`)*

* **Helpers (`input_*`, `timer`, `counter`):**
  * *(пусто)*
* **Template Sensors (`sensor.*`, `binary_sensor.*`):**
  * *(пусто)*
* **Автоматизации (`automation` — `id` / `alias`):**
  * *(пусто)*
* **Внешние сущности (железо/датчики):**
  * *(пусто)*

---

## 3. Хронология изменений (Changelog)

### [2026-12-29] — Инициализация шаблона
* **Сделано:** Создана чистая структура проекта (`packages/`, `dashboards/`, `references/`, `AGENTS.md`, `HANDOFF.md`) для изолированной разработки и тестирования одной задачи в Home Assistant.
'@ | Set-Content -Encoding UTF8 "HANDOFF.md"

# 3. packages/compiled_configuration.yaml
@'
# ==============================================================================
# COMPILED CONFIGURATION (packages/compiled_configuration.yaml)
# Итоговый файл пакета для загрузки в /config/packages/ на сервере Home Assistant
# ==============================================================================

# input_boolean:

# input_number:

# input_select:

# timer:

# counter:

# template:

# script:

# automation:
'@ | Set-Content -Encoding UTF8 "packages/compiled_configuration.yaml"

# 4. dashboards/compiled_dashboard.yaml
@'
# ==============================================================================
# COMPILED DASHBOARD (dashboards/compiled_dashboard.yaml)
# Итоговый файл дашборда Lovelace UI для загрузки на сервер Home Assistant
# ==============================================================================

title: Тестовый стенд
views:
  - title: Управление
    path: control
    icon: mdi:home-automation
    type: sections
    max_columns: 3
    sections:
      - type: grid
        cards:
          - type: heading
            heading: Управление и настройки
            heading_style: title
            icon: mdi:tune
          - type: entities
            state_color: true
            entities: []

      - type: grid
        cards:
          - type: heading
            heading: Телеметрия и статус
            heading_style: title
            icon: mdi:chart-line
          - type: entities
            state_color: true
            entities: []
'@ | Set-Content -Encoding UTF8 "dashboards/compiled_dashboard.yaml"

# 5. references/example_patterns.yaml
@'
# ==============================================================================
# REFERENCES (ТОЛЬКО ЧТЕНИЕ) — Эталонные паттерны Home Assistant (2024.10+)
# ==============================================================================

# Пример отказоустойчивой автоматизации с восстановлением после рестарта HA
automation:
  - id: ref_resilient_timer_control
    alias: "REF: Отказоустойчивое управление по таймеру"
    mode: restart
    triggers:
      - trigger: state
        entity_id: input_boolean.ref_enable
        to: "on"
      - trigger: homeassistant
        event: start
      - trigger: event
        event_type: automation_reloaded
    conditions:
      - condition: state
        entity_id: input_boolean.ref_enable
        state: "on"
      - condition: template
        value_template: "{{ states('switch.ref_relay') not in ['unknown', 'unavailable', 'none'] }}"
    actions:
      - action: switch.turn_on
        target:
          entity_id: switch.ref_relay
'@ | Set-Content -Encoding UTF8 "references/example_patterns.yaml"

# 6. README.md
@'
# Home Assistant AI-Agent Workspace Template

Минималистичный шаблон проекта для изолированной разработки и тестирования задач Home Assistant с помощью CLI/Harness ИИ-агентов (DeepSeek Harness, Claude Code, Cline, Cursor и др.).

## Структура проекта

* `packages/compiled_configuration.yaml` — единый файл пакета (helpers, template sensors, scripts, automations) для ручной загрузки на сервер HA.
* `dashboards/compiled_dashboard.yaml` — конфигурация карточки/дашборда Lovelace UI.
* `references/` — папка с примерами оформления карточек и паттернами логики (только для чтения агентом).
* `AGENTS.md` — системный промпт, правила синтаксиса HA 2024.10+ и протокол работы агента.
* `HANDOFF.md` — журнал состояния проекта и реестр сущностей для бесшовного переключения между сессиями и моделями.

## Быстрый старт с агентом

Запустите ваш Harness-агент в корне проекта и отправьте команду:
> «Прочитай `AGENTS.md`, `HANDOFF.md` и содержимое `references/`. Ознакомься с пустыми шаблонами в `packages/` и `dashboards/` и жди моё ТЗ на разработку автоматизации и карточки.»
'@ | Set-Content -Encoding UTF8 "README.md"

# 7. .gitignore
@'
.DS_Store
Thumbs.db
secrets.yaml
*.log
'@ | Set-Content -Encoding UTF8 ".gitignore"

git init
git branch -M main
git add .
git commit -m "Initial commit: HA AI-Agent workspace template"
Write-Host "Проект успешно создан и готов к отправке на GitHub!" -ForegroundColor Green
