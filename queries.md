# Сохранённые запросы (аналог Shared Queries в Azure Boards)

В GitHub аналог сохранённых запросов — поисковые запросы Issues; ссылки можно сохранять в закладки или использовать в CLI.

## Веб-задачи (Task + область PUL-Web)

```
repo:temp-2026-1/parts-unlimited is:issue type:Task label:PUL-Web
```

Ссылка: https://github.com/temp-2026-1/parts-unlimited/issues?q=is%3Aissue%20type%3ATask%20label%3APUL-Web

## Все открытые задачи команды PUL-Web

```
repo:temp-2026-1/parts-unlimited is:issue is:open label:PUL-Web
```

## Эпики

```
repo:temp-2026-1/parts-unlimited is:issue type:Epic
```

## Команда внешних интеграций

```
repo:temp-2026-1/parts-unlimited is:issue label:"External integrations"
```

## Фильтры представлений Projects v2

Эти фильтры вставляются в поле Filter представления доски Projects #1 в UI (создать/сохранить представление через API GitHub нельзя):

- **WIP-контроль колонки «Утверждено QA»** (лимит 1 элемент):
  ```
  status:"Утверждено QA"
  ```
  Ссылка на доску: https://github.com/orgs/temp-2026-1/projects/1/views
  Проверка лимита скриптом: `python3 -I scripts/check_wip.py` (код возврата 1, если элементов больше 1).
- **План поставки «Поставка Веб-приложения»** (только незавершённые элементы PUL-Web):
  ```
  label:"PUL-Web" -status:"Done"
  ```
- **Roadmap по дорожке «Ускоренная»**:
  ```
  "Дорожка":"Ускоренная"
  ```
- **Открытые элементы команды External integrations**:
  ```
  label:"External integrations" -status:"Done"
  ```
