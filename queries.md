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
