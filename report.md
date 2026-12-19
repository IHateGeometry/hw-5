# Отчёт по ДЗ 5

Сдаю на 10 баллов. Запросы отправлял из PowerShell 7.

## 4. Готовый инструмент на localhost

Сервер запустил на `127.0.0.1:8000` с Python 3.14. На три запроса сервер ответил `200 OK`, на уведомление — `202 Accepted`.

### initialize

```powershell
curl.exe --silent --show-error --include --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data-raw '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5-curl","version":"1.0"}}}' http://127.0.0.1:8000/mcp
```

```json
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Дальше передавал согласованную версию `2025-11-25` в заголовке `MCP-Protocol-Version`.

### notifications/initialized

```powershell
curl.exe --silent --show-error --include --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-raw '{"jsonrpc":"2.0","method":"notifications/initialized"}' http://127.0.0.1:8000/mcp
```

Уведомление отправил без `id`. Сервер вернул `HTTP/1.1 202 Accepted` с пустым телом.

### tools/list

```powershell
curl.exe --silent --show-error --include --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-raw '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' http://127.0.0.1:8000/mcp
```

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

У `ping` поле `properties` в `inputSchema` пустое и обязательных аргументов нет. Поэтому в `arguments` передал `{}`.

### tools/call (ping)

```powershell
curl.exe --silent --show-error --include --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-raw '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' http://127.0.0.1:8000/mcp
```

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

## 6. Поиск аудитории на localhost

Добавил `lookup_club_room` рядом с `ping`. Функция перебирает расписание и возвращает `room` для первого совпавшего `club_id`. Если совпадений нет, возвращает `Клуб не найден`.

### Тесты

Запустил `python -m unittest discover -s tests -v` из `starter` в виртуальном окружении.

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

После перезапуска повторил инициализацию. Все три запроса ниже вернули `200 OK`.

### tools/list

```powershell
curl.exe --silent --show-error --include --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-raw '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' http://127.0.0.1:8000/mcp
```

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### tools/call (orbit)

```powershell
curl.exe --silent --show-error --include --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-raw '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp
```

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

### tools/call (ORBIT)

```powershell
curl.exe --silent --show-error --include --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-raw '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' http://127.0.0.1:8000/mcp
```

```json
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

`orbit` нашёлся, `ORBIT` — нет. В обоих ответах `isError: false`.

## 8. Контейнер Docker

Контейнер запускал на своём ПК в Docker Desktop с WSL 2. Он занимает тот же порт `8000`, поэтому локальный сервер перед запуском нужно остановить. Образ собрал из `starter`, где лежит [Dockerfile](starter/Dockerfile).

```powershell
docker build -t hw5-mcp .
docker run --rm -d --name hw5-mcp -p 127.0.0.1:8000:8000 hw5-mcp
```

```text
> docker ps --filter 'name=^/hw5-mcp$'
CONTAINER ID   IMAGE     COMMAND                  CREATED        STATUS                  PORTS                      NAMES
f81779031026   hw5-mcp   "python server.py --…"   1 second ago   Up Less than a second   127.0.0.1:8000->8000/tcp   hw5-mcp
```

После инициализации ещё раз запросил список инструментов и поискал `orbit`. Оба запроса вернули `200 OK`.

### tools/list

```powershell
curl.exe --silent --show-error --include --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-raw '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' http://127.0.0.1:8000/mcp
```

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### tools/call (orbit)

```powershell
curl.exe --silent --show-error --include --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-raw '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp
```

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

В Codex CLI подключил сервер из контейнера под именем `clubs` по Streamable HTTP.

Для такого подключения в `~/.codex/config.toml` нужна эта запись.

```toml
[mcp_servers.clubs]
url = "http://127.0.0.1:8000/mcp"
```

С `--json` в выводе видны аргументы вызова и результат.

```powershell
codex exec --json 'Где встречается клуб с идентификатором orbit?'
```

**Вопрос.** Где встречается клуб с идентификатором orbit?

**Вызов инструмента из журнала**

```json
{
  "id": "item_3",
  "type": "mcp_tool_call",
  "server": "clubs",
  "tool": "lookup_club_room",
  "arguments": {
    "club_id": "orbit"
  },
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Б-204"
      }
    ],
    "structured_content": {
      "result": "Б-204"
    }
  },
  "error": null,
  "status": "completed"
}
```

**Ответ ассистента.** Клуб `orbit` встречается в аудитории **Б-204**.

После проверки контейнер остановлен командой `docker stop hw5-mcp`.
