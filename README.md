# Auto-Stack Monitor

<p align="center">
  <img src="https://img.shields.io/badge/Zabbix-7.0_LTS-CC0000?style=for-the-badge&logo=zabbix&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-Provisioned-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram-Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

Zabbix 7.0, Grafana and PostgreSQL with Telegram alerts, brought up by one command. It ships with a setup wizard and a load simulator, so you go from an empty machine to a NOC-style dashboard and can watch it react.

---

## Why I built it

Setting up Zabbix and Grafana by hand means wiring a database, the server, the web frontend, an agent, the Grafana plugin, a datasource, dashboards and an alert channel. Usually that takes several tutorials. So I put all of it in code.

Every service, network, volume and health check lives in `docker-compose.yml`. You don't edit config files: `onboarding.py` asks for the Telegram bot, the deployment profile and the passwords, then writes them to `.env`. `setup.sh` handles the Zabbix side through its JSON-RPC API. It logs in, creates the Telegram media type and registers your first host with the *Linux by Zabbix agent* template.

To check that it works, a simulated host generates CPU, disk I/O, memory and network load while you watch the dashboard and the alerts.

## What's inside

Five services share a dedicated bridge network with fixed IPs and health checks: PostgreSQL 15, Zabbix Server, Zabbix Web (Nginx), Zabbix Agent 2 (it monitors the Docker host) and Grafana.

Grafana is provisioned on first boot, so the Zabbix datasource and the *Cluster Overview & Network* dashboard are already there when you log in. The dashboard has four sections:

| Section | What it shows |
|---|---|
| At a glance | hosts online and hosts with problems, CPU, memory |
| Deep performance | load 1/5/15 min, paging |
| Storage I/O | disk latency and rate, volume usage |
| Network | RX/TX throughput, interface errors and drops |

Alerts go to Telegram in HTML. `zabbix/alertscripts/telegram_alert.py` formats each Zabbix event (problem or recovery) with emojis and HTML, and retries the Telegram API up to 3 times if a call fails.

A few more details:

- The wizard is a TUI built with `rich`. It offers four profiles: ISP, Enterprise, Home Lab and Custom.
- `setup.sh` replaces the default database and Grafana passwords with generated ones.
- Linux and macOS use the `make` targets. Windows uses `start.bat`.
- `make simulate` starts `simulated_host_01` and runs `simulate_noc.sh` inside it, and `make simulate-stop` tears it down.

## Architecture

```mermaid
flowchart LR
    subgraph net["Docker network zbx_net (172.20.0.0/24)"]
        PG[(PostgreSQL 15)]
        ZS[Zabbix Server 7.0]
        ZW[Zabbix Web / Nginx :8080]
        ZA[Zabbix Agent 2]
        GF[Grafana :3000]
        SIM[simulated_host_01 - optional]
    end
    ZS --> PG
    ZW --> PG
    ZW --> ZS
    ZA -->|metrics| ZS
    SIM -->|metrics| ZS
    GF -->|Zabbix JSON-RPC API| ZW
    ZS -->|telegram_alert.py| TG[[Telegram Bot API]]
    TG --> CHAT((Team chat))
    WIZ[onboarding.py / setup.sh] -->|.env + JSON-RPC| ZW
```

## Run it in one command

Requirements: Docker with Docker Compose v2, Python 3.8+ and (for alerts) a Telegram bot token and chat ID.

```bash
# Linux / macOS
make up
```

```bat
:: Windows (Docker Desktop running)
start.bat
```

Both run the onboarding wizard and then `docker compose up -d`. For the fully automated path on Linux (generated passwords, Zabbix API configuration, Telegram test message), run `./setup.sh` instead.

| Service | URL | User | Password |
|---|---|---|---|
| Zabbix UI | http://localhost:8080 | `Admin` | `zabbix` (change it after the first login) |
| Grafana | http://localhost:3000 | `admin` | value of `GF_ADMIN_PASSWORD` in `.env` |

### Useful commands

```bash
make start         # start without the wizard
make status        # container status
make logs-zbx      # Zabbix server logs
make test-tg       # send a test message to Telegram
make simulate      # start the load simulator
make simulate-stop
make clean         # remove containers and images, keep volumes
make hard-reset    # remove everything, volumes included (asks first)
```

### Telegram setup

1. Talk to `@BotFather`, run `/newbot` and keep the token.
2. Add the bot to your team group (or a private chat), send a message and get the `chat_id`.
3. Enter both values when the wizard asks, or set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in `.env`.

## Screenshots

### Cluster Overview & Network
![Cluster Overview](https://github.com/user-attachments/assets/bfcc4cce-0435-4638-b976-b22ba243f5c1)

### Real-time Telegram alerts
![Telegram Alerts](https://github.com/user-attachments/assets/010d1c96-a70a-456a-918d-22073f2767ff)

### Interactive onboarding
![Interactive onboarding](https://github.com/user-attachments/assets/101bc804-3252-43c9-90f3-7d3a74e083a4)

### Ready to run
![Ready to run](https://github.com/user-attachments/assets/7f006dd3-a055-456b-aa7b-168d05743799)

> Still to add: a short recording of `make simulate` with the Grafana panels reacting.

## Project structure

```text
auto-stack-monitor/
├── docker-compose.yml          # PostgreSQL, Zabbix server/web/agent, Grafana
├── onboarding.py               # interactive setup wizard (rich TUI)
├── setup.sh                    # idempotent setup + Zabbix JSON-RPC configuration
├── start.bat                   # Windows entry point
├── Makefile                    # day-to-day commands
├── .env.example                # environment template (copy to .env)
├── zabbix/alertscripts/        # telegram_alert.py
├── grafana/provisioning/       # datasource + dashboard, loaded on first boot
└── simulator/                  # simulated host + load script
```

## Tech stack

Zabbix 7.0 (server, web, agent 2) · PostgreSQL 15 · Grafana with the `alexanderzobnin-zabbix-app` plugin · Docker Compose · Python (`rich`, `requests`) · Bash · Make · Telegram Bot API

## Known limits

- One Grafana dashboard ships today; more views (network topology, executive summary) are on the roadmap.
- The simulator joins the network `auto-stack-monitor_zbx_net`, so keep the project folder named `auto-stack-monitor`.

## License

[MIT](LICENSE) © Samuel Miranda

---

## Resumo em português

Com um comando (`make up` ou `start.bat`), o Auto-Stack Monitor sobe Zabbix 7.0, PostgreSQL e um Grafana já configurado com dashboard, e manda os alertas para o Telegram. Um assistente interativo pergunta o bot do Telegram e o perfil (ISP, Empresa, Home Lab ou Personalizado). Depois, o `setup.sh` configura o Zabbix pela API, e um host simulado gera carga para você testar os painéis e os alertas. Licença MIT.