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
│   └── example_patterns.yaml
├── AGENTS.md                        # Правила работы агента (этот файл)
├── HANDOFF.md                       # Журнал состояния и передачи контекста между сессиями
└── README.md                        # Описание шаблона и инструкция по запуску
```

---

## 2. Правила работы с файлами

### 1. `packages/compiled_configuration.yaml` (Логика)
* Вся логика текущей задачи (вспомогательные сущности `input_*`, `timer`, `counter`, шаблонные сенсоры `template:`, скрипты `script:`, автоматизации `automation:`) хранится внутри этого единственного файла.
* **Уникальность доменов:** Каждый корневой ключ Home Assistant (`input_boolean:`, `input_number:`, `input_select:`, `timer:`, `counter:`, `template:`, `script:`, `automation:`) должен встречаться в файле **строго один раз**.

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
* **ЗАПРЕЩЕНО** менять существующие `entity_id` у `input_*`, `timer`, `counter` без подтверждения пользователя (при загрузке на сервер это сбросит их состояния в БД HA).
* **ЗАПРЕЩЕНО** ослаблять защитные условия и аварийные таймауты оборудования.
