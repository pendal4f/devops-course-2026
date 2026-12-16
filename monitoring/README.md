# Мониторинг devops-vm (ПР № 14)

Стек Prometheus + Grafana + Node Exporter + cAdvisor и учебный контейнер `monitoring-demo`,
запускаемые Docker Compose на VM `devops-vm`.

| Файл | Назначение |
|------|------------|
| `compose.yml` | пять сервисов, `network_mode: host`, тома `prometheus-data` и `grafana-data` |
| `prometheus.yml` | jobs `prometheus`, `node`, `cadvisor`; хранение 7 дней / 1 ГБ |
| `datasources.yml` | provisioning источника Prometheus (uid `prometheus-lab`) |
| `dashboard.json` | экспорт дашборда Grafana (5 панелей) |

## Запуск на VM

```bash
mkdir -p ~/monitoring && cd ~/monitoring   # скопировать сюда compose.yml, prometheus.yml, datasources.yml
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
```

Все службы слушают только `127.0.0.1` VM. Доступ с хоста — через SSH-туннель:

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 devops@<IP VM>
```

Prometheus — http://127.0.0.1:9090, Grafana — http://127.0.0.1:3000 (пароль задаётся при первом входе
и в репозитории не хранится). Дашборд импортируется через Dashboards → New → Import → `dashboard.json`.

Остановка без потери данных: `sudo docker compose down` (тома сохраняются; `down -v` их удалит).
