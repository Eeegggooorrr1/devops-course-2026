# Мониторинг учебной ВМ

Prometheus опрашивает Node Exporter, cAdvisor и себя каждые 15 секунд. Grafana использует источник `prometheus-lab`, настроенный в `datasources.yml`. Учебный контейнер `monitoring-demo` изолирован от сети и ограничен половиной логического процессора и 128 МиБ памяти.

На учебной ВМ запустите:

```bash
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
```

Интерфейсы слушают только `127.0.0.1` ВМ. Для доступа с управляющего узла используйте SSH-туннель, подставив свои имя пользователя и адрес ВМ:

```bash
VM_HOST=192.168.56.101
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:19090:127.0.0.1:9090 \
  -L 127.0.0.1:13000:127.0.0.1:3000 "devops@$VM_HOST"
```

Prometheus доступен на `http://127.0.0.1:19090`, Grafana на `http://127.0.0.1:13000`. При первом входе в Grafana задайте новый уникальный пароль. Импортируйте `dashboard.json`, выбрав источник Prometheus с UID `prometheus-lab`.

Используйте эту конфигурацию только на учебной ВМ. cAdvisor запускается с правами для чтения метрик хоста и контейнеров. Не публикуйте порты мониторинга. Для остановки выполните `sudo docker compose down`: именованные тома сохранятся. Для повторного запуска используйте `sudo docker compose up -d`.
