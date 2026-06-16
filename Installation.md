# Скачивание и установка

Установка запускается с **управляющей машины** — любой Linux с SSH-доступом (порт 22)
к будущим узлам кластера под `root`.

## Системные требования

1. **ОС на всех узлах**: проверено на Oracle Linux 9; ожидается совместимость с RHEL 9 / AlmaLinux 9 / CentOS 9 Stream.
2. **Права**: доступ под `root` на всех узлах.
3. **Управляющая нода**: сетевой доступ ко всем серверам по SSH (22).
4. **`sshpass`** на управляющей ноде — для первичной раскатки SSH-ключей и проверки пароля `root`. Установщик ставит её сам (`dnf`/`yum`); при неудаче установка прерывается.

## 1. Скачать релиз

Готовые релизы — на странице [**Releases**](https://github.com/Logmen/Buoyant-Cluster-Management-for-bitrix-env/releases).
Каждый — архив `bcm-X.Y.Z.tar.gz` с GPG-подписью (`.asc`) и контрольной суммой (`.sha256`).

```bash
# через GitHub CLI (берёт последний релиз)
gh release download --repo Logmen/Buoyant-Cluster-Management-for-bitrix-env --pattern 'bcm-*'

# …или curl (подставьте нужную версию)
ver=v1.0.1; base=https://github.com/Logmen/Buoyant-Cluster-Management-for-bitrix-env/releases/download/$ver
curl -LO $base/bcm-${ver#v}.tar.gz
curl -LO $base/bcm-${ver#v}.tar.gz.asc
curl -LO $base/bcm-${ver#v}.tar.gz.sha256
```

## 2. Проверить целостность и подпись (рекомендуется)

```bash
sha256sum -c bcm-*.tar.gz.sha256

curl -LO https://raw.githubusercontent.com/Logmen/Buoyant-Cluster-Management-for-bitrix-env/main/bcm/keys/bcm-release-pub.asc
gpg --import bcm-release-pub.asc
gpg --verify bcm-*.tar.gz.asc bcm-*.tar.gz      # ожидаем "Good signature"
```

## 3. Распаковать и установить

```bash
tar -xzf bcm-*.tar.gz
cd bcm-*/                       # каталог bcm-X.Y.Z
```

### Вариант 1 — интерактивно
```bash
sudo bash install.sh
```
Скрипт запросит VIP, списки узлов по слоям (`lb`/`web`/`pxc`/`s3`), писателя PXC,
порты и пароли ProxySQL/БД, ключи MinIO, домен S3-vhost, опц. выделенный диск под
хранилище MinIO, VIP'ы Redis (можно пропустить) и единый пароль `root` для первичной
настройки SSH-ключей.

### Вариант 2 — тихая установка (файл ответов)
```bash
cp install_answers.conf.example install_answers.conf
# отредактируйте пароли/IP
sudo bash install.sh --answers-file install_answers.conf
```
⚠️ `install_answers.conf` содержит пароли — не коммитьте его. Полный шаблон с
комментариями — `install_answers.conf.example`.

### Вариант 3 — тестовый прогон (без изменений на серверах)
```bash
sudo bash install.sh --dry-run
```

## После установки

- BCM развёрнут на всех узлах; запуск TUI на web-ноде — `bcm` (см. [Работа с BCM](Operating-BCM)).
- Обновление до нового релиза — `bcm --update` (см. [Обновление и релизы](Updating-and-Releases)).
