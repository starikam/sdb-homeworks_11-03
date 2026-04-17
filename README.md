# Домашнее задание к занятию «ELK» - Викторов Михаил

### Задание 1. Elasticsearch 

Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный. 

*Приведите скриншот команды 'curl -X GET 'localhost:9200/_cluster/health?pretty', сделанной на сервере с установленным Elasticsearch. Где будет виден нестандартный cluster_name*.

---

### Задание 2. Kibana

Установите и запустите Kibana.

*Приведите скриншот интерфейса Kibana на странице http://<ip вашего сервера>:5601/app/dev_tools#/console, где будет выполнен запрос GET /_cluster/health?pretty*.

---

### Задание 3. Logstash

Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch. 

*Приведите скриншот интерфейса Kibana, на котором видны логи Nginx.*

---

### Задание 4. Filebeat. 

Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat. 

*Приведите скриншот интерфейса Kibana, на котором видны логи Nginx, которые были отправлены через Filebeat.*


## Дополнительные задания (со звёздочкой*)
Эти задания дополнительные, то есть не обязательные к выполнению, и никак не повлияют на получение вами зачёта по этому домашнему заданию. Вы можете их выполнить, если хотите глубже шире разобраться в материале.

### Задание 5*. Доставка данных 

Настройте поставку лога в Elasticsearch через Logstash и Filebeat любого другого сервиса , но не Nginx. 
Для этого лог должен писаться на файловую систему, Logstash должен корректно его распарсить и разложить на поля. 

*Приведите скриншот интерфейса Kibana, на котором будет виден этот лог и напишите лог какого приложения отправляется.*

## Ответы:

### Задание 1. Elasticsearch 

<img width="856" height="382" alt="2026-04-17_21-33-03" src="https://github.com/user-attachments/assets/54111e76-b2d8-4a31-95a9-5ddf5af863ad" />

### Задание 2. Kibana

<img width="2158" height="706" alt="2026-04-17_22-00-41" src="https://github.com/user-attachments/assets/10cd6634-1b72-459b-b25b-4d3365684842" />

### Задание 3. Logstash

<img width="2498" height="1118" alt="image" src="https://github.com/user-attachments/assets/515fef34-6904-4b91-9db5-cdcd7a96c996" />

### Задание 4. Filebeat. 

<img width="2468" height="1128" alt="image" src="https://github.com/user-attachments/assets/a68d494f-011d-4f4c-bb30-7bd523686bfe" />

<img width="410" height="301" alt="2026-04-17_22-24-39" src="https://github.com/user-attachments/assets/ae3fc05c-666b-4fa7-823d-8e856633baa0" />

