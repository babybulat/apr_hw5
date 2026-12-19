# Отчет по ДЗ 5

Булат Абубакиров, группа 265

Я нарешал на **8**.

## 4. Готовый инструмент на localhost

Из папки `starter` установил зависимости и запустил сервер.

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

### initialize

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
--json '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
```

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### notifications/initialized

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
--json '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```text
HTTP/1.1 202 Accepted
content-type: application/json
content-length: 0
```

### tools/list

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
--json '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

### tools/call

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
--json '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping"}}'
```

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

Сервер подтвердил версию протокола `2025-11-25`. На уведомление пришёл HTTP 202 с пустым телом. В `inputSchema` инструмента `ping` поле `properties` пустое, поэтому аргументы передавать не понадобилось.

## 6. Поиск аудитории на localhost

В `tools.py` добавил поиск по точному совпадению `club_id` в `SCHEDULE`. Если клуб найден, функция возвращает `room`, иначе возвращает строку «Клуб не найден». Зарегистрировал инструмент в `server.py` рядом с `ping`.

### Тесты

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### tools/list после регистрации

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
--json '{"jsonrpc":"2.0","id":4,"method":"tools/list"}'
```

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":4,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### Поиск orbit

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
--json '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

### Поиск ORBIT

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
--json '{"jsonrpc":"2.0","id":6,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":6,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

В `inputSchema` для `lookup_club_room` указано обязательное строковое поле `club_id`. Оба запроса завершились с `isError: false`.

## 8. Контейнер

Запустил сервер через Docker Desktop. Внутри контейнера сервер слушает `0.0.0.0:8000`, а порт на компьютере доступен по `127.0.0.1:8000`.

### Dockerfile

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY server.py tools.py schedule.json ./

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

### Сборка и запуск

```bash
docker build -t hw5-mcp .
docker run -d --name hw5-mcp -p 127.0.0.1:8000:8000 hw5-mcp
docker ps
```

### Вывод сеанса

```text
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                      NAMES
6a9da58935cd   hw5-mcp   "python server.py --…"   8 seconds ago   Up 7 seconds   127.0.0.1:8000->8000/tcp   hw5-mcp
```

### initialize

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
--json '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
```

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### notifications/initialized

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
--json '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```text
HTTP/1.1 202 Accepted
content-type: application/json
content-length: 0
```

### tools/list

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
--json '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### Поиск orbit

```bash
curl -i localhost:8000/mcp \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
--json '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

Поиск внутри контейнера также вернул `Б-204` с `isError: false`.
