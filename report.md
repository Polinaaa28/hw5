# Отчет по ДЗ 5

Я нарешал на 8 (надеюсь)

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ

Команда:
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-11-25\",\"capabilities\":{},\"clientInfo\":{\"name\":\"curl\",\"version\":\"1.0\"}}}"

Ответ:
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 19:09:33 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

Версия протокола, которую вернул сервер: 2025-11-25
(совпала с предложенной).

- `notifications/initialized`: моя команда и HTTP-статус

Команда:
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"method\":\"notifications/initialized\",\"params\":{}}"

HTTP-статус:
HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 19:10:49 GMT
server: uvicorn
content-type: application/json
content-length: 0

- `tools/list`: моя команда и ответ

Команда:
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/list\",\"params\":{}}"

Ответ:
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 19:11:24 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}

- `tools/call`: моя команда и ответ

Команда:
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":3,\"method\":\"tools/call\",\"params\":{\"name\":\"ping\",\"arguments\":{}}}"

Ответ:
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 19:11:56 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

В ответе tools/list в "inputSchema": "properties":{}

## 6. Поиск аудитории на localhost

- Вывод тестов:

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.002s

OK

- Список инструментов после регистрации поиска:

Команда:
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/list\",\"params\":{}}"

Ответ:
HTTP/1.1 200 OK
...
{"jsonrpc":"2.0","id":2,"result":{"tools":[
  {"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{...}},
  {"description":"","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{...}}
]}}

Инструменты: ping и lookup_club_room.

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

Вызов orbit:
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":3,\"method\":\"tools/call\",\"params\":{\"name\":\"lookup_club_room\",\"arguments\":{\"club_id\":\"orbit\"}}}"

Ответ:
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

Вызов ORBIT:
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":4,\"method\":\"tools/call\",\"params\":{\"name\":\"lookup_club_room\",\"arguments\":{\"club_id\":\"ORBIT\"}}}"

Ответ:
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}

## 8. Контейнер на ВМ

Dockerfile:

FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

EXPOSE 8000

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]

- Мои команды сборки и запуска:

docker build -t club-mcp .
docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

(docker ps)
CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                      NAMES
ff3a9d5e5e1b   club-mcp   "python server.py --…"   6 minutes ago   Up 6 minutes   127.0.0.1:8000->8000/tcp   club-mcp

(tools/list)
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":2,"result":{"tools":[
  {"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping",...},
  {"description":"","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room",...}
]}}

(tools/call lookup_club_room club_id=orbit)
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
