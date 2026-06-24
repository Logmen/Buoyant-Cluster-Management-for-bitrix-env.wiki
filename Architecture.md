# Архитектура

```
Интернет
   │
   ▼
[Слой 1-2] Балансировщики — Keepalived VRRP + HAProxy
           (HTTP :80/443 TLS-терминация, web_backend roundrobin+sticky;
            S3 :9000 TCP-passthrough к MinIO-TLS, active-backup)
   ▼
[Слой 3]   Веб-ноды — Nginx · Apache · PHP · push-server (NodeJS RTC) ← МОЗГ
   │         + Redis (сессии · push · кэш — HA, master-replica + плавающие VIP)
   ▼
[Слой 4]   ProxySQL :6033 (embedded в web-ноды) — HA-прокси: все запросы → writer (HG10)
   ▼
[Слой 5]   Percona XtraDB Cluster — Galera WSREP (multi-master)
   ▼
[Слой 6]   MinIO S3 Object Storage — Site Replication active-active
```

## Состав кластера

| Слой | Тип | Минимум | Компоненты |
|---|---|---|---|
| **LB** | `lb` | 2 | HAProxy + Keepalived (VRRP VIP) |
| **WEB** | `web` | 2 | bitrix-env (Nginx+Apache+PHP) + ProxySQL + lsyncd + push-server + Redis HA (сессии/push/кэш) + Keepalived (HA Cron + VIP'ы Redis) + (опц.) Transformer |
| **PXC** | `pxc` | 3 (нечётное) | Percona XtraDB Cluster (Galera WSREP) |
| **S3** | `s3` | 2 | MinIO (Site Replication active-active) |

WEB — «мозг» кластера: на нём доступно полное меню BCM. На `lb`/`pxc`/`s3` — урезанное.

## Ключевые решения

### Файлы web-нод: код vs пользовательские данные
- **Код/ядро** (`bitrix/`, компоненты, модули) синхронизируется односторонним
  `lsyncd` (источник → реплики). Это мастер-слейв: запись кода должна идти только на источник.
- **`/upload`** (файлы пользователей, пишутся на любой ноде) вынесен в общий
  **MinIO S3** (модуль «Облачные хранилища»), т.к. lsyncd для active-active-данных не подходит.
  MinIO отдаёт **по HTTPS** (TLS терминирует сам MinIO, `USE_HTTPS=Y`); S3-фронт HAProxy —
  `mode tcp` passthrough в режиме **active-backup** (multipart-загрузка обязана идти целиком
  в один сайт MinIO — сайты независимы, round-robin рвал бы её).
- **Статика `/upload`** (хелп, смайлы/иконки, демо-картинки модулей — не `CFile`, в облако
  не уходят) раздаётся **вторым блоком `lsyncd` с `delete=false`** на все web (иначе
  round-robin → 404); пользовательский контент при этом в S3, односторонняя раздача без
  `--delete` ничего не затирает.
- **Кэш/tmp** (`managed_cache`, `cache`, `html_pages`, …) — локальные на каждой ноде, из синка исключены.
- **CSS/JS-кэш** (`/bitrix/cache/css|js`, контент-хэш в имени) генерится поноводно и не
  синкается → отдельный `web_cache_backend` с **`retry-on 404`**: при 404 HAProxy ретраит
  ассет на другую ноду, где файл есть (этот backend — без sticky, аффинность не нужна).

### Запись кода только на источник
HAProxy закрепляет `/bitrix/admin/` на ноде-источнике lsyncd (`web_admin_backend`),
публичный трафик балансируется round-robin (`web_backend`). Так обновления модулей и
правки в админке всегда пишутся на одну ноду и расходятся синхронизацией.
**Инвариант:** активная нода = источник lsyncd = admin-primary.

`web_backend` использует **sticky-cookie** (`cookie BXSRV insert indirect nocache`):
многошаговый загрузчик Bitrix (Диск/CRM) держит состояние догрузки node-local, без
аффинности round-robin рвал бы загрузку файлов («Could not resume file transfer»). HA
сохраняется: при отказе ноды cookie протухает → redispatch на живую (сессии — в общем
Redis). Бэкенды ассетов (`web_cache_backend`) и админки (`web_admin_backend`) cookie не используют.

### Хранилище MinIO (опц. выделенный диск)
Данные MinIO по умолчанию на корневой ФС; опционально выносятся на **выделенный диск**
(`S3_DATA_DISK` при установке либо меню s3-ноды → «Перенести хранилище на выделенный диск»
для уже развёрнутого кластера). Монтирование в `/var/lib/minio` по UUID (fstab, reboot-safe).

### БД через ProxySQL
ProxySQL встроен в каждую web-ноду (`:6033`), Galera-aware. Работает как **HA-прокси,
а не read-splitter**: все запросы (включая `^SELECT`) идут на активного writer'а
(`HG_WRITE=10`). Read/write split (`^SELECT` → читатели) несовместим с тем, как Bitrix
держит именованные блокировки `GET_LOCK` и под ними гоняет SELECT'ы на одном
соединении — ProxySQL пиннит коннект к writer'у и кидает ошибку 9006. Все PXC-ноды
сидят в `HG_WRITE`; `HG_READ=20` (reader_hostgroup) наполняет сам galera-checker.
ProxySQL остаётся ради автоматического failover writer'а, не ради масштабирования чтений.

### Высокая доступность
Плавающие VIP на Keepalived: LB-VIP, VIP'ы Redis (сессии/push/кэш), HA Cron,
Transformer. Подробности по подсистемам — на странице [Возможности](Features).
