# Домашнее задание к занятию «Prometheus. Часть 2»

# Желонкин Дмитрий

### Задание 1
Создайте файл с правилом оповещения, как в лекции, и добавьте его в конфиг Prometheus.

### Требования к результату
- [ ] Погасите node exporter, стоящий на мониторинге, и прикрепите скриншот раздела оповещений Prometheus, где оповещение будет в статусе Pending

![Pending](https://github.com/deadwhitepunk/hw-smon-05/blob/main/img/image_alert_pending_node-exporter.png)


---

### Задание 2
Установите Alertmanager и интегрируйте его с Prometheus.

### Требования к результату
- [ ] Прикрепите скриншот Alerts из Prometheus, где правило оповещения будет в статусе Fireing, и скриншот из Alertmanager, где будет видно действующее правило оповещения

![Firing](https://github.com/deadwhitepunk/hw-smon-05/blob/main/img/image_firing.png)
![Alertmanager](https://github.com/deadwhitepunk/hw-smon-05/blob/main/img/image_alertmanager.png)

---

### Задание 3

Активируйте экспортёр метрик в Docker и подключите его к Prometheus.

### Требования к результату
- [ ] приложите скриншот браузера с открытым эндпоинтом, а также скриншот списка таргетов из интерфейса Prometheus.*

![Endpoint](https://github.com/deadwhitepunk/hw-smon-05/blob/main/img/image_endpoint_metrics_docker.png)
![Prometheus](https://github.com/deadwhitepunk/hw-smon-05/blob/main/img/image_docker_in_prometheus.png)

---

### Задание 4* (со звездочкой)

Создайте свой дашборд Grafana с различными метриками Docker и сервера, на котором он стоит.

![Dashboard](https://github.com/deadwhitepunk/hw-smon-05/blob/main/img/image_docker_grafana.png)