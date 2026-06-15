# Buoyant Cluster Management for bitrix-env (BCM)

**BCM** — bash/TUI-инструмент для развёртывания и управления отказоустойчивым
6-слойным кластером 1С-Битрикс на базе `bitrix-env` (RHEL/Alma/Oracle 9).
Лицензия Apache-2.0.

## С чего начать

- 📦 [Скачивание и установка](Installation) — скачать релиз, проверить подпись, развернуть кластер.
- 🏗 [Архитектура](Architecture) — слои кластера, ключевые решения.
- ⚙️ [Возможности](Features) — Redis HA, Push, SSL, бэкапы, Transformer и др.
- 🔄 [Обновление и релизы](Updating-and-Releases) — `bcm --update` с проверкой GPG-подписи.
- 🖥 [Работа с BCM](Operating-BCM) — TUI, меню, статус.

## Что это

Кластер из 4 типов узлов:

| Слой | Тип | Минимум | Стек |
|---|---|---|---|
| **LB** | `lb` | 2 | HAProxy + Keepalived (VRRP VIP) |
| **WEB** | `web` | 2 | bitrix-env (Nginx+Apache+PHP) + ProxySQL + lsyncd + push-server + Redis HA (сессии/push/кэш) + HA Cron ← «мозг» |
| **PXC** | `pxc` | 3 (нечёт.) | Percona XtraDB Cluster (Galera) |
| **S3** | `s3` | 2 | MinIO (Site Replication active-active) |

```
Интернет
   ▼
[LB]   Keepalived VRRP + HAProxy          (HTTP :80/443, S3 :9000)
   ▼
[WEB]  Nginx · Apache · PHP · push-server  ← МОЗГ (полное меню BCM)
   │   + Redis HA (сессии · push · кэш)
   ▼
[PXC]  ProxySQL :6033 → Percona XtraDB Cluster (Galera, multi-master)
   ▼
[S3]   MinIO Object Storage (Site Replication active-active)
```

> Полная документация продублирована в [README репозитория](https://github.com/Logmen/Buoyant-Cluster-Management-for-bitrix-env#readme).
