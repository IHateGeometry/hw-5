# Запуск сервера

## Локально

Команды ниже рассчитаны на PowerShell 7 с установленным Python 3.14.

```powershell
git clone https://github.com/IHateGeometry/hw-5.git
cd hw-5/starter
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe server.py
```

Сервер принимает запросы на `http://127.0.0.1:8000/mcp`. Команды `curl.exe` есть в [отчёте](../report.md).

Тесты можно запустить из `starter` даже при выключенном сервере.

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

## В Docker

Если сервер уже запущен, остановите его через `Ctrl+C`, чтобы освободить порт `8000`. Соберите и запустите контейнер из `starter`.

```powershell
docker build -t hw5-mcp .
docker run --rm -d --name hw5-mcp -p 127.0.0.1:8000:8000 hw5-mcp
```

Адрес MCP тот же. Чтобы остановить контейнер, выполните `docker stop hw5-mcp`.
