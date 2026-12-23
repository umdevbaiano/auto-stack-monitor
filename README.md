# Auto-Stack Monitor

<p align="center">
  <img src="https://img.shields.io/badge/Zabbix-7.0_LTS-CC0000?style=for-the-badge&logo=zabbix&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-Provisioned-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram-Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

**A ready-to-run monitoring stack (Zabbix 7.0 + Grafana + PostgreSQL) with Telegram alerts, an interactive setup wizard and a built-in load simulator. One command takes you from an empty machine to a working NOC-style dashboard.**

---

## The problem it solves

Standing up Zabbix and Grafana by hand means wiring a database, the server, the web frontend, an agent, the Grafana plugin, a datasource, dashboards and an alert channel, usually across several tutorials. Auto-Stack Monitor packages all of that as code:

- **Infrastructure as code:** every service, network, volume and health check lives in `docker-compose.yml`.
- **Configuration by wizard, not by editing files:** `onboarding.py` asks for the Telegram bot, the deployment profile and the passwords, and writes them to `.env`.
- **API-driven setup:** `setup.sh` talks to the Zabbix JSON-RPC API to log in, create the Telegram media type and register your first host with the *Linux by Zabbix agent* template.
- **A way to prove it works:** a simulated host generates CPU, disk I/O, memory and network load so you can watch the dashboard and alerts react.

## Highlights

- **Five services, one network:** PostgreSQL 15, Zabbix Server, Zabbix Web (Nginx), Zabbix Agent 2 (monitors the Docker host) and Grafana, on a dedicated bridge network with fixed IPs and health checks.
- **Grafana provisioned on first boot:** the Zabbix datasource and the *Cluster Overview & Network* dashboard load automatically. The dashboard has four sections: at a glance (hosts online/with problems, CPU, memory), deep performance (load 1/5/15 min, paging), storage I/O (disk latency and rate, volume usage) and network (RX/TX throughput, interface errors and drops).
- **Telegram alerts in HTML:** `zabbix/alertscripts/telegram_alert.py` formats Zabbix events (problem or recovery) with emojis and HTML, and retries the Telegram API up to 3 times.
- **Interactive TUI:** the onboarding wizard (built with `rich`) offers four profiles: ISP, Enterprise, Home Lab and Custom.
- **Strong passwords by default:** `setup.sh` replaces default database and Grafana passwords with generated ones.
- **Cross-platform entry points:** `make` targets on Linux/macOS, `start.bat` on Windows.
- **Chaos testing:** `make simulate` starts `simulated_host_01` and runs `simulate_noc.sh` inside it; `make simulate-stop` tears it down.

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

> 📌 **GIF placeholder:** a short recording of `make simulate` with the Grafana panels reacting goes here.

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

## 🇧🇷 Resumo em português

**Auto-Stack Monitor** sobe, com um comando (`make up` ou `start.bat`), um stack de monitoramento completo: Zabbix 7.0, PostgreSQL e Grafana já configurado com dashboard, mais alertas no Telegram. Um assistente interativo pede o bot do Telegram e o perfil (ISP, Empresa, Home Lab ou Personalizado), o `setup.sh` configura o Zabbix pela API e um host simulado gera carga para testar painéis e alertas. Licença MIT.