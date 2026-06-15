# Работа с BCM

После установки BCM развёрнут на всех узлах. Запуск TUI:

```bash
bcm
```

- На **web**-нодах — полное меню («мозг» кластера).
- На `lb`/`pxc`/`s3` — урезанное меню (локальный хост + статус своей службы).

## Полное меню (web)

| № | Пункт | № | Пункт |
|---|---|---|---|
| 1 | Управление узлами кластера | 8 | Веб-серверы |
| 2 | Настройка локального хоста | 9 | Push/RTC сервис |
| 3 | Кластер БД (Percona XtraDB Cluster) | 10 | Фоновые задания (HA Cron) |
| 4 | ProxySQL | 11 | Облачное хранилище /upload (S3) |
| 5 | VIP / Keepalived | 12 | SSL-сертификаты (HTTPS / Let's Encrypt) |
| 6 | Синхронизация файлов (lsyncd) | 13 | Резервное копирование (S3, HA-aware) |
| 7 | Управление сайтами | 14 | Генератор документов (Transformer) |

## CLI-флаги

```bash
bcm --status-only      # статус кластера без TUI (живая таблица узлов)
bcm --check-config     # проверить cluster.conf и выйти
bcm --check-update     # проверить наличие нового релиза
bcm --update           # обновить BCM до последнего релиза на всех нодах
bcm --version          # версия BCM
bcm --help             # справка
```

## Где что лежит на узле

- `/opt/bcm/` — установленный пакет (`bin/`, `menu/`, `templates/`, `keys/`, `VERSION`).
- `/etc/bitrix-cluster/cluster.conf` — топология и параметры (INI).
- `/etc/bitrix-cluster/cluster_id_rsa` — ключ межнодового SSH.
- `/var/log/bcm/` — логи BCM и notify-скриптов.
