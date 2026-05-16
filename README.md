# Система мониторинга Zabbix. Часть 2

Домашнее задание по теме «Система мониторинга Zabbix. Часть 2».

В рамках работы выполнены:
- создание собственного шаблона мониторинга Linux-хостов;
- установка Zabbix Agent на двух хостах и подключение их к Zabbix Server;
- привязка шаблона к двум хостам;
- создание кастомного дашборда с графиками CPU и RAM;
- создание карты с двумя хостами (задание со звёздочкой).

## Используемый стенд

| Роль | Хост в Zabbix | Адрес сервера |
|---|---|---|
| Zabbix Server + Frontend (Apache, PostgreSQL) + Zabbix Agent | `smagaa-1` | `89.125.91.119` |
| Второй Zabbix Agent | `smagaa-2` | `212.8.228.228` |

- Версия Zabbix: **7.4.10**
- Веб-интерфейс: `http://89.125.91.119/zabbix/`
- Имена хостов сформированы по правилу `<фамилия><инициалы>-N`: Смага А. → `smagaa-1`, `smagaa-2`.

---

## Задание 1. Создание шаблона

Создайте свой шаблон, в котором будут элементы данных, мониторящие загрузку CPU и RAM хоста. В качестве основы можно использовать шаблон `Linux by Zabbix agent`.

### Процесс выполнения

1. В веб-интерфейсе Zabbix Server в разделе `Data collection → Templates` создан новый шаблон с именем `Zadanie_1` и привязан к группе `Templates`.
2. В шаблон добавлен Item для CPU (`Zabbix agent (active)`):
   - имя — `CPU load, %`;
   - ключ — `system.cpu.util[,idle]` (процент простоя CPU);
   - тип значения — Numeric (float);
   - preprocessing — `JavaScript: return 100 - value;` (переводим простой в загрузку).
3. В шаблон добавлен Item для RAM (`Zabbix agent (active)`):
   - имя — `RAM load, %`;
   - ключ — `vm.memory.size[pavailable]` (процент доступной памяти);
   - тип значения — Numeric (float);
   - preprocessing — `JavaScript: return 100 - value;` (переводим доступное в занятое).
4. Для проверки доступности агента в шаблон добавлен Item `Agent availability` (`Zabbix agent`) с ключом `agent.ping`.

### Требования к результату

- [x] В файле README.md прикреплён скриншот страницы шаблона с названием **«Задание 1»** (`Zadanie_1`).

![Шаблон Zadanie_1 с items CPU load, RAM load и Agent availability](zabbix-task-template-zadanie-1.png)

---

## Задание 2. Добавление двух хостов

Добавьте в Zabbix два хоста и задайте им имена `<фамилия и инициалы>-1` и `<фамилия и инициалы>-2`.

### Процесс выполнения

1. На двух виртуальных машинах установлен Zabbix Agent (одной из них является сам Zabbix Server):
   ```bash
   # Подключение официального репозитория Zabbix 7.4
   wget https://repo.zabbix.com/zabbix/7.4/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.4+ubuntu22.04_all.deb
   dpkg -i zabbix-release_latest_7.4+ubuntu22.04_all.deb
   apt update
   apt install -y zabbix-agent
   systemctl enable --now zabbix-agent
   ```
2. В конфиге `/etc/zabbix/zabbix_agentd.conf` на каждом хосте указан адрес Zabbix Server и заданы соответствующие имена:
   ```bash
   # На хосте smagaa-1 (он же Zabbix Server, 89.125.91.119)
   sed -i 's/^Hostname=.*/Hostname=smagaa-1/' /etc/zabbix/zabbix_agentd.conf
   sed -i 's/^Server=.*/Server=127.0.0.1,89.125.91.119/' /etc/zabbix/zabbix_agentd.conf
   sed -i 's/^ServerActive=.*/ServerActive=127.0.0.1/' /etc/zabbix/zabbix_agentd.conf
   systemctl restart zabbix-agent

   # На хосте smagaa-2 (212.8.228.228)
   sed -i 's/^Hostname=.*/Hostname=smagaa-2/' /etc/zabbix/zabbix_agentd.conf
   sed -i 's/^Server=.*/Server=89.125.91.119/' /etc/zabbix/zabbix_agentd.conf
   sed -i 's/^ServerActive=.*/ServerActive=89.125.91.119/' /etc/zabbix/zabbix_agentd.conf
   systemctl restart zabbix-agent
   ```
3. В список разрешённых серверов (директива `Server=`) добавлен IP Zabbix Server, на втором хосте дополнительно открыт TCP-порт 10050 только с IP Zabbix Server:
   ```bash
   ufw allow from 89.125.91.119 to any port 10050 proto tcp
   ufw status
   ```
4. Через веб-интерфейс Zabbix в разделе `Data collection → Hosts` оба агента добавлены как хосты `smagaa-1` и `smagaa-2`. Для каждого указан интерфейс Zabbix agent и привязана группа `Linux servers`.

### Требования к результату

- [x] Результат данного задания сдаётся вместе с Заданием 3 — общий скриншот страницы Hosts со списком обоих хостов, привязкой шаблона и зелёным статусом подключения приведён в Задании 3.

---

## Задание 3. Привязка шаблона к хостам

Привяжите созданный ранее шаблон к двум хостам.

### Процесс выполнения

1. В разделе `Data collection → Hosts` открыты настройки каждого хоста (`smagaa-1` и `smagaa-2`).
2. На вкладке `Templates` к каждому хосту прикреплён шаблон `Zadanie_1` (поле `Link new templates`), изменения сохранены кнопкой `Update`.
3. Дождались, пока Zabbix Server установит соединение с агентом и подтянет данные:
   - в колонке `Templates` отображается `Zadanie_1`;
   - в колонке `Availability` появился зелёный значок `ZBX`;
   - статус хостов — `Enabled`.
4. Поступление данных проверено в `Monitoring → Latest data` для обоих хостов: значения `CPU load, %` и `RAM load, %` обновляются каждые 30 секунд.

### Требования к результату

- [x] В файле README.md прикреплён скриншот страницы хостов, где видна привязка шаблона **«Задание 1»** (`Zadanie_1`) к обоим хостам, и оба хоста имеют **зелёный статус подключения** `ZBX`.

![Список хостов smagaa-1 и smagaa-2 с шаблоном Zadanie_1 и зелёным ZBX](zabbix-task-hosts-template-linked.png)

---

## Задание 4. Создание дашборда

Создайте свой кастомный дашборд для метрик вашего шаблона.

### Процесс выполнения

1. В разделе `Dashboards` создан новый дашборд с именем `Zadanie_4` и страницей `CPU and RAM`.
2. На дашборд добавлены два виджета типа **Graph (classic / svggraph)**:
   - виджет `CPU load, %` — два data set:
     - host `smagaa-1`, item `CPU load, %`;
     - host `smagaa-2`, item `CPU load, %`;
   - виджет `RAM load, %` — два data set:
     - host `smagaa-1`, item `RAM load, %`;
     - host `smagaa-2`, item `RAM load, %`.
3. Для каждого виджета настроены подписи и легенда, дашборд сохранён.

### Требования к результату

- [x] В файле README.md прикреплён скриншот дашборда с названием **«Задание 4»** (`Zadanie_4`), где отображаются графики **загрузки CPU и RAM в процентах**.

![Дашборд Zadanie_4 с графиками CPU load, % и RAM load, % по двум хостам](zabbix-task-dashboard-zadanie-4.png)

---

## Задание 5\* со звёздочкой. Создание карты

Создайте карту и расположите на ней два своих хоста.

### Процесс выполнения

1. В разделе `Monitoring → Maps` создана новая карта с именем `Zadanie_5` размером 800×400.
2. На карту добавлены два элемента типа `Host`:
   - `smagaa-1`;
   - `smagaa-2`.
3. Для каждого элемента выбрана иконка `Server`, подпись по умолчанию (имя хоста + статус), карта сохранена.
4. В режиме просмотра карты оба узла отображаются со статусом `OK` (агенты доступны).

### Требования к результату

- [x] В файле README.md прикреплён скриншот карты с двумя хостами.

![Карта Zadanie_5 с хостами smagaa-1 и smagaa-2 в статусе OK](zabbix-task-map-zadanie-5.png)

---

## Проверка результата

```bash
# Службы на Zabbix Server
systemctl is-active zabbix-server apache2 postgresql zabbix-agent

# Список хостов и привязанных шаблонов через API
curl -sS -H 'Content-Type: application/json-rpc' \
     -H "Authorization: Bearer $TOKEN" \
     -d '{"jsonrpc":"2.0","method":"host.get",
          "params":{"output":["host","name"],
                    "selectParentTemplates":["host"],
                    "selectInterfaces":["available"]},
          "id":1}' \
     http://127.0.0.1/zabbix/api_jsonrpc.php
```

Результат API:

- `smagaa-1` — шаблон `Zadanie_1`, `available = 1` (зелёный ZBX);
- `smagaa-2` — шаблон `Zadanie_1`, `available = 1` (зелёный ZBX);
- по обоим хостам в `Latest data` приходят значения `CPU load, %` и `RAM load, %`;
- дашборд `Zadanie_4` отображает оба графика с данными по обоим хостам;
- карта `Zadanie_5` показывает оба узла в статусе `OK`.

Все требования к результату по каждому из заданий выполнены.
