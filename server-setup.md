# Настройка сервера с нуля: Ollama + Hermes Agent + n8n + поиск и скрейпинг

Инструкция описывает сервер в том состоянии, в котором он работает сейчас: локальная модель на
iGPU, агент Hermes с веб-поиском и чтением страниц, память в Qdrant, n8n с песочницей и MCP-доступом,
дашборд с авторизацией и фоновый gateway.

Все секреты заменены заглушками вида `<...>` — при развёртывании подставьте свои значения.

---

## 0. Итоговая схема

| Компонент | Порт | Как запущен | Автозапуск |
|---|---|---|---|
| Ollama | 11434 (0.0.0.0) | systemd, `ollama.service` | да |
| Прогрев модели | — | oneshot `ollama-warmup.service` | да |
| Qdrant | 6333/6334 (127.0.0.1) | systemd, `qdrant.service` | да |
| n8n | 5678 (host network) | docker, `n8n` | да (`unless-stopped`) |
| n8n sandbox | 127.0.0.1:3200 | docker compose, `/opt/n8n-sandbox` | да |
| SearXNG | 127.0.0.1:8088 | docker compose, `/opt/searxng` | да |
| Firecrawl API | 127.0.0.1:3002 | docker compose, `/opt/firecrawl` | **нет** (см. §9) |
| Hermes dashboard | 0.0.0.0:9119 | systemd, `hermes-dashboard.service` | да |
| Hermes gateway | — | user systemd, `hermes-gateway.service` | да (linger) |

Аппаратная база, на которой всё проверялось: AMD Ryzen 7 PRO 8845HS, 30 ГБ RAM, NVMe 1 ТБ,
встроенная графика Radeon 780M (`gfx1103`), Ubuntu 26.04.1 LTS, ядро 7.0.0-44.

---

## 1. Базовая подготовка

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y curl git jq python3-venv unzip ca-certificates \
                    build-essential libssl-dev docker.io docker-compose-v2

sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"      # перелогиниться после этого
sudo timedatectl set-timezone Europe/Moscow
```

Диагностика железа:

```bash
lscpu | head -20
free -h
nvidia-smi 2>/dev/null || true      # GPU нет, используется iGPU AMD
```

Проверка, что iGPU виден:

```bash
sudo dmesg | grep -i amdgpu | head
ls /dev/dri
```

---

## 2. Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### 2.1. Настройка под iGPU

Создать drop-in (не редактировать `/etc/systemd/system/ollama.service` напрямую):

```bash
sudo mkdir -p /etc/systemd/system/ollama.service.d
sudo tee /etc/systemd/system/ollama.service.d/override.conf >/dev/null <<'EOF'
[Service]
Environment="HSA_OVERRIDE_GFX_VERSION=11.0.0"
Environment="OLLAMA_IGPU_ENABLE=1"
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_KEEP_ALIVE=-1"
EOF

sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Пояснения:

- `HSA_OVERRIDE_GFX_VERSION=11.0.0` — заставляет ROCm принять 780M как `gfx1100`;
  без этого модель уходит на CPU.
- `OLLAMA_KEEP_ALIVE=-1` — модель не выгружается из памяти между запросами.
- `OLLAMA_HOST=0.0.0.0:11434` — доступ из LAN (n8n и Hermes ходят на 127.0.0.1).

### 2.2. Модели

```bash
ollama pull qwen3.8:latest          # ~17 ГБ, основная чат-модель
ollama pull qwen3-embedding:4b      # ~2.5 ГБ, эмбеддинги для памяти
ollama ps                           # проверить, что модель на GPU (100% GPU)
```

Если провайдер отдаёт поддельные DNS-ответы (`198.18.0.5`) и `pull` зависает — скачивайте
блоб вручную и импортируйте манифест в `/usr/share/ollama/.ollama/models`. Проверка
загрузки вручную:

```bash
curl -s http://127.0.0.1:11434/api/version
curl -s http://127.0.0.1:11434/v1/models | jq
```

### 2.3. Прогрев при загрузке

`/usr/local/bin/ollama-warmup.sh`:

```bash
#!/bin/bash
# Прогревает чат-модель (keep_alive=-1). Эмбеддинги намеренно не грузим — экономим RAM.
set -u
BASE="http://127.0.0.1:11434"
for i in $(seq 1 60); do
  curl -sf --max-time 3 "$BASE/api/version" >/dev/null 2>&1 && break
  sleep 2
done
curl -s --max-time 300 -o /dev/null -X POST "$BASE/api/generate" \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen3.8:latest","prompt":"","keep_alive":-1,"stream":false}'
curl -s --max-time 10 "$BASE/api/ps" | head -c 300
echo
```

```bash
sudo chmod +x /usr/local/bin/ollama-warmup.sh

sudo tee /etc/systemd/system/ollama-warmup.service >/dev/null <<'EOF'
[Unit]
Description=Preload Ollama models (keep_alive=-1)
After=network-online.target ollama.service
Wants=network-online.target
Requires=ollama.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/ollama-warmup.sh
TimeoutStartSec=900

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now ollama-warmup.service
```

---

## 3. Qdrant

```bash
VER=1.20.2
curl -fsSL -o /tmp/qdrant.tgz \
  "https://github.com/qdrant/qdrant/releases/download/v${VER}/qdrant-x86_64-unknown-linux-gnu.tar.gz"
sudo mkdir -p /opt/qdrant /etc/qdrant /var/lib/qdrant
sudo tar -xzf /tmp/qdrant.tgz -C /opt/qdrant
sudo chmod +x /opt/qdrant/qdrant

sudo useradd --system --home /var/lib/qdrant --shell /usr/sbin/nologin qdrant
sudo chown -R qdrant:qdrant /var/lib/qdrant
```

`/etc/qdrant/config.yaml`:

```yaml
log_level: INFO
telemetry_disabled: true

storage:
  storage_path: /var/lib/qdrant/storage
  snapshots_path: /var/lib/qdrant/snapshots
  on_disk_payload: true

service:
  host: 127.0.0.1
  http_port: 6333
  grpc_port: 6334
  enable_cors: true
```

`/etc/systemd/system/qdrant.service`:

```ini
[Unit]
Description=Qdrant Vector Search Engine
Documentation=https://qdrant.tech/documentation/
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=qdrant
Group=qdrant
WorkingDirectory=/var/lib/qdrant
ExecStart=/opt/qdrant/qdrant --config-path /etc/qdrant/config.yaml
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now qdrant
curl -s http://127.0.0.1:6333/collections | jq
```

---

## 4. Hermes Agent

Установка — официальным инсталлятором Hermes (версия на сервере: **v0.23.5**). Проверка:

```bash
hermes --version
ls ~/.hermes            # hermes-agent/, config.yaml, .env, state.db
```

### 4.1. Модель

`~/.hermes/config.yaml`:

```yaml
model:
  provider: ollama
  default: qwen3.8:latest
  base_url: http://127.0.0.1:11434/v1
  api_key: ollama
  ollama_num_ctx: 65536
```

`65536` — компромисс: контекст влезает в 30 ГБ вместе с KV-кэшем, модель остаётся на GPU.

### 4.2. Переменные окружения

`~/.hermes/.env`:

```ini
SEARXNG_URL=http://127.0.0.1:8088
FIRECRAWL_API_URL=http://127.0.0.1:3002
```

### 4.3. Веб-инструменты

```yaml
web:
  extract_backend: firecrawl
```

`web_search` идёт через SearXNG, `web_extract` — через Firecrawl (§8–9).

---

## 5. n8n

Запуск в `--network host`: так n8n видит `127.0.0.1:11434` (модель), `127.0.0.1:6333`
(Qdrant) и `127.0.0.1:3200` (песочница).

```bash
docker run -d \
  --name n8n \
  --network host \
  --restart unless-stopped \
  -v n8n_data:/home/node/.n8n \
  -e N8N_PORT=5678 \
  -e N8N_SECURE_COOKIE=false \
  -e N8N_RELEASE_TYPE=stable \
  -e N8N_MCP_ACCESS_ENABLED=true \
  -e N8N_SSRF_PROTECTION_ENABLED=false \
  -e N8N_ENABLED_MODULES=instance-ai \
  -e N8N_INSTANCE_AI_MODEL_URL=http://127.0.0.1:11434/v1 \
  -e N8N_INSTANCE_AI_MODEL_API_KEY=ollama \
  -e N8N_INSTANCE_AI_MODEL=qwen3.8:latest \
  -e N8N_INSTANCE_AI_SANDBOX_ENABLED=true \
  -e N8N_INSTANCE_AI_SANDBOX_PROVIDER=n8n-sandbox \
  -e N8N_SANDBOX_SERVICE_URL=http://127.0.0.1:3200 \
  -e N8N_SANDBOX_SERVICE_API_KEY=<SANDBOX_API_KEY> \
  -e N8N_INSTANCE_AI_SEARXNG_URL=http://127.0.0.1:8088 \
  -e GENERIC_TIMEZONE=Europe/Moscow \
  -e TZ=Europe/Moscow \
  docker.n8n.io/n8nio/n8n
```

Пояснения:

- `N8N_SECURE_COOKIE=false` — n8n работает по HTTP, иначе вход не удержится.
- `N8N_SSRF_PROTECTION_ENABLED=false` — иначе assistant-узел не сможет обратиться к localhost.
- `N8N_MCP_ACCESS_ENABLED=true` — включает MCP-сервер (`/mcp-server/http`).

Дальше: открыть `http://<ip>:5678`, создать owner-аккаунт (`<N8N_OWNER_EMAIL>` / `<N8N_PASSWORD>`),
в Settings → Instance AI проверить модель, песочницу и поиск.

---

## 6. Песочница n8n

`/opt/n8n-sandbox` — официальный compose песочницы n8n. Версия образов фиксируется
в `.env` (`N8N_SANDBOX_VERSION=1.16.0`), там же ключи:

```ini
N8N_SANDBOX_VERSION=1.16.0
SANDBOX_API_KEYS=<SANDBOX_API_KEY>
SANDBOX_RUNNER_REGISTRATION_TOKEN=<RUNNER_TOKEN>
SANDBOX_API_RUNNER_REGISTRATION_TOKEN=<API_RUNNER_TOKEN>
SANDBOX_RUNNER_API_KEYS=<RUNNER_API_KEY>
SANDBOX_API_RUNNER_API_KEY=<API_RUNNER_API_KEY>
```

Важные правки относительно исходного compose:

- сервисам `sandbox-api` и `sandbox-runner-1` добавлен `restart: unless-stopped`;
- переменная `SANDBOX_API_RUNNER_API_KEY` обязательна — без неё runner получает
  `missing x-api-key` и песочница не поднимается;
- порт публикуется только на localhost: `'3200:8080'`.

```bash
cd /opt/n8n-sandbox
sudo docker compose up -d
sudo docker compose ps
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3200/
```

`sbx_...` ключ из `SANDBOX_API_KEYS` должен совпадать с `N8N_SANDBOX_SERVICE_API_KEY` в n8n.

---

## 7. SearXNG

`/opt/searxng/compose.yaml`:

```yaml
name: searxng

services:
  searxng:
    image: ghcr.io/searxng/searxng:latest
    restart: unless-stopped
    env_file: .env
    environment:
      SEARXNG_BASE_URL: http://127.0.0.1:8088/
    ports:
      - '127.0.0.1:8088:8080'
    volumes:
      - ./settings.yml:/etc/searxng/settings.yml:ro
```

`.env`: `SEARXNG_SECRET=<RANDOM_HEX>` (сгенерировать: `openssl rand -hex 32`).

`settings.yml` — ключевое:

```yaml
use_default_settings: true

server:
  limiter: false
  image_proxy: false

search:
  safe_search: 0
  formats:
    - html
    - json
```

Без `formats: json` Hermes не сможет использовать SearXNG как поисковый бэкенд.

```bash
cd /opt/searxng && sudo docker compose up -d
curl -s "http://127.0.0.1:8088/search?q=test&format=json" | jq '.results | length'
```

---

## 8. Firecrawl (self-hosted, без ключей)

`/opt/firecrawl` — официальный compose Firecrawl: `playwright-service`, `api`, `redis`,
`rabbitmq`, `nuq-postgres`, `backend`. Ограничения памяти: playwright 3 ГБ, api 4 ГБ.

```bash
cd /opt/firecrawl
sudo docker compose up -d
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3002/
```

Проверка скрейпа:

```bash
curl -s -X POST http://127.0.0.1:3002/v2/scrape \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","formats":["markdown"]}' | jq '.success'
```

### 8.1. Патч провайдера Hermes

Self-hosted Firecrawl не требует ключа, а штатный провайдер Hermes требует `FIRECRAWL_API_KEY`
и отправляет поля (`storeInCache`, `maxAge`), которых self-hosted не знает (400).

В `~/.hermes/hermes-agent/plugins/web/firecrawl/provider.py`:

- при заданном `FIRECRAWL_API_URL` без ключа используется `_KeylessFirecrawlClient`;
- запросы идут на `/v2/scrape` без cloud-специфичных полей.

После правок проверить:

```bash
hermes -z "Прочитай https://example.com через web_extract и верни первые 100 символов"
```

Обновление Hermes может перезаписать этот файл — держите копию патча рядом
(`provider.py.bak-before-rest-patch`).

---

## 9. Память Hermes в Qdrant

Плагин: `qdrant-memory`. В `~/.hermes/config.yaml` включается блоком:

```yaml
memory:
  provider: qdrant-memory
  memory_enabled: true
  user_profile_enabled: true
  prefetch_spill_enabled: false
  memory_char_limit: 2200
  user_char_limit: 1375
  nudge_interval: 10
```

Конфиг плагина `~/.hermes/qdrant-memory.json` (ключевые поля):

```json
{
  "schema_version": 1,
  "scope": { "user_id": "hermes-user", "agent_id": "hermes" },
  "qdrant": {
    "mode": "server",
    "collection": "hermes_qdrant_memory",
    "url": "http://127.0.0.1:6333",
    "api_key": null,
    "timeout_seconds": 5,
    "prefer_grpc": false
  },
  "llm": {
    "mode": "inherit",
    "task": "qdrant_memory_extraction",
    "max_output_tokens": 800
  },
  "embedding": {
    "mode": "plugin",
    "provider": "ollama",
    "model": "qwen3-embedding:4b",
    "base_url": "http://127.0.0.1:11434",
    "dimensions": 2560,
    "distance": "Cosine",
    "batch_size": 32,
    "timeout_seconds": 30
  },
  "search": { "mode": "dense", "top_k": 8, "candidate_k": 24, "hnsw_ef": 128 },
  "write": { "batch_size": 64, "max_attempts": 5, "shutdown_timeout_seconds": 5 }
}
```

Размерность `2560` должна совпадать с моделью эмбеддингов — иначе коллекция не создастся.

Коллекция создаётся при первом запуске. Проверка:

```bash
curl -s http://127.0.0.1:6333/collections/hermes_qdrant_memory | jq '.result | {status, points_count}'
```

### 9.1. Ограничение «один писатель»

Плагин берёт эксклюзивную блокировку `~/.hermes/qdrant-memory/<digest>.writer.lock`.
Если Hermes запущен в нескольких процессах (дашборд, gateway, CLI), писатель памяти
только один; остальные получают `writer_busy` и памяти не пишут — это дизайн плагина.

Чтобы такие процессы не сыпали traceback при остановке, в
`~/.hermes/plugins/qdrant-memory/qdrant_memory/provider.py` в `on_session_end`
добавлена терпимость к кодам `provider_stopped / writer_busy / not_initialized`
(логируется на уровне debug, исключение не бросается).

Кто держит блокировку:

```bash
sudo fuser -v ~/.hermes/qdrant-memory/*.writer.lock
```

---

## 10. MCP-доступ к n8n

### 10.1. Получение токена (OAuth + PKCE)

`~/.hermes/mcp_n8n_refresh.py` проходит полный флоу и записывает токен в
`mcp_servers.n8n.headers.Authorization` в `config.yaml`:

1. `POST /rest/login` — сессия по email/паролю;
2. `POST /mcp-oauth/register` — клиент с redirect `http://127.0.0.1:8765/callback`;
3. `GET /mcp-oauth/authorize?...code_challenge=...` → `flow`;
4. `GET /rest/consent/details?flow=...` — список скоупов;
5. `POST /rest/consent/approve` `{flow, approved:true, scopes}` → `redirectUrl` с `code`;
6. `POST /mcp-oauth/token` — обмен кода на `access_token`;
7. проверка: `tools/list` через `/mcp-server/http` (должно вернуть ~19 инструментов).

Скоупы: `workflow:list workflow:read workflow:execute execution:list`.

### 10.2. Обновление по таймеру

Токен живёт 60 минут, обновление — каждые 25 минут:

```ini
# /etc/systemd/system/hermes-mcp-token.timer
[Unit]
Description=Refresh n8n MCP OAuth token for Hermes Agent

[Timer]
OnBootSec=2min
OnUnitActiveSec=25min
Persistent=true
Unit=hermes-mcp-token.service

[Install]
WantedBy=timers.target
```

```ini
# /etc/systemd/system/hermes-mcp-token.service
[Unit]
Description=Refresh n8n MCP OAuth token for Hermes Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
User=kkutuzov
Group=kkutuzov
Environment=HOME=/home/kkutuzov
Environment=XDG_RUNTIME_DIR=/run/user/1000
WorkingDirectory=/home/kkutuzov
ExecStart=/usr/bin/python3 /home/kkutuzov/.hermes/mcp_n8n_refresh.py
```

После записи токена скрипт делает `systemctl --user reload hermes-gateway.service`.
`reload` = `SIGUSR1` = «restart when idle»: gateway дообслуживает текущий turn и
перезапускается в первый момент простоя. Жёсткий `restart` тут недопустим — он рвёт
активные сессии (ровно это и ломало раньше чтение страниц).

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hermes-mcp-token.timer
systemctl list-timers hermes-mcp-token.timer
tail -3 ~/.hermes/logs/mcp_n8n_refresh.log
```

---

## 11. Дашборд Hermes

```ini
# /etc/systemd/system/hermes-dashboard.service
[Unit]
Description=Hermes Agent Dashboard
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=kkutuzov
Group=kkutuzov
Environment=HOME=/home/kkutuzov
Environment=PATH=/home/kkutuzov/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
WorkingDirectory=/home/kkutuzov
ExecStart=/home/kkutuzov/.local/bin/hermes dashboard --host 0.0.0.0 --port 9119 --no-open
Restart=always
RestartSec=5
KillMode=mixed
TimeoutStopSec=20

[Install]
WantedBy=multi-user.target
```

Конфиг `~/.hermes/config.yaml`:

```yaml
dashboard:
  public_url: https://<ваш-домен>
  basic_auth:
    username: admin
    password_hash: "<bcrypt-hash>"
    secret: "<random-secret>"
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hermes-dashboard
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:9119/
```

Наружу дашборд публикуется только через reverse-proxy с HTTPS; basic auth обязателен,
иначе `--host 0.0.0.0` открывает чат всем в сети.

---

## 12. Gateway (мессенджеры)

```bash
hermes gateway install          # создаёт ~/.config/systemd/user/hermes-gateway.service
loginctl enable-linger "$USER" # переживает logout
systemctl --user enable --now hermes-gateway.service
hermes gateway status
```

Особенности:

- `reload` (`systemctl --user reload`) — мягкий перезапуск «когда простой»;
- `restart` — немедленный, рвёт активные сессии;
- gateway и дашборд — разные процессы, но память (`qdrant-memory`) может писать только один (§9.1).

---

## 13. Проверка после установки

```bash
# Ollama
curl -s http://127.0.0.1:11434/api/version
ollama ps

# Qdrant
curl -s http://127.0.0.1:6333/collections | jq '.result.collections[].name'

# n8n
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5678/

# песочница и поиск
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3200/
curl -s "http://127.0.0.1:8088/search?q=test&format=json" | jq '.results | length'

# Firecrawl
curl -s -X POST http://127.0.0.1:3002/v2/scrape -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","formats":["markdown"]}' | jq '.success'

# Hermes целиком
hermes -z "Прочитай https://example.com через web_extract и верни первые 100 символов"
systemctl --user is-active hermes-gateway.service
systemctl is-active hermes-dashboard.service qdrant ollama
systemctl list-timers 'hermes-*'
```

Ожидаемо: все эндпоинты отвечают, `web_extract` возвращает текст страницы (на reddit —
десятки тысяч символов), gateway и дашборд активны.

---

## 14. Известные ограничения

1. **Firecrawl не поднимается после перезагрузки** — в `/opt/firecrawl/docker-compose.yml`
   нет `restart`-политики. Исправление: добавить сервисам `restart: unless-stopped`.
2. **`hermes update` перезаписывает патч Firecrawl-провайдера** — после обновления
   повторить §8.1.
3. **Память пишет только один процесс** (см. §9.1). Если память нужна и gateway,
   и дашборду — это изменение схемы, одним патчем не решается.
4. **Токен MCP живёт 60 минут**; при обновлении важно использовать `reload`, а не
   `restart`, иначе рвутся сессии.
5. **RAM**: модель (~16 ГБ) + Firecrawl (до 7 ГБ) + docker-стек. При 30 ГБ запас есть,
   но вторая крупная модель вызовет OOM.
6. **Порты 5678 (HTTP без TLS) и 9119** слушают LAN. Наружу — только через
   reverse-proxy с HTTPS и авторизацией.

---

## 15. Что чем проверять при сбоях

| Симптом | Куда смотреть |
|---|---|
| модель не отвечает | `systemctl status ollama`, `journalctl -u ollama -n 50` |
| модель на CPU, а не GPU | `/etc/systemd/system/ollama.service.d/override.conf`, `ollama ps` |
| память не пишется | `sudo fuser -v ~/.hermes/qdrant-memory/*.writer.lock`, журнал Hermes |
| «страницы не читаются» | `curl` на `127.0.0.1:3002/v2/scrape`, патч провайдера (§8.1) |
| turn обрывается на середине | не делайте `restart` gateway — только `reload` |
| n8n-инструменты деградировали | `~/.hermes/logs/mcp_n8n_refresh.log`, `systemctl list-timers hermes-mcp-token.timer` |
| песочница не стартует | `docker compose logs sandbox-api`, ключ `SANDBOX_API_RUNNER_API_KEY` |
