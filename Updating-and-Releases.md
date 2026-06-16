# Обновление и релизы

## Обновление кластера (для операторов)

BCM обновляется из релизов GitHub **одной командой** с web-ноды (мозг кластера) —
она тянет последний релиз и раскатывает его на все ноды.

```bash
bcm --check-update     # есть ли новый релиз (ничего не меняет)
bcm --update           # обновить BCM до последнего релиза на ВСЕХ нодах
bcm --version          # текущая версия
```

`bcm --update`: запрашивает последний релиз через GitHub API, сверяет с локальной
`VERSION`, скачивает tarball, **проверяет GPG-подпись**, делает бэкап
`/opt/bcm` → `/opt/bcm.bak-<ts>`, обновляет локальный пакет и раскатывает на каждую ноду.

- приватный репозиторий / лимит API: `BCM_GITHUB_TOKEN=<token> bcm --update`;
- переопределить репозиторий: `BCM_UPDATE_REPO=owner/name` или `[update] repo` в `cluster.conf`.

> Раскатывается инструментарий BCM (TUI, библиотеки, шаблоны). Если релиз менял
> инфраструктурные фазы `install.sh` — примените их с управляющей машины: `sudo bash install.sh`.

## Верификация источника (GPG)

Релизы подписываются GPG-ключом мейнтейнера; `bcm --update` **проверяет подпись
перед раскаткой** и отказывается обновляться, если подпись невалидна или отсутствует
(fail-closed). Доверенный **публичный** ключ — в `bcm/keys/*.asc`, раскатывается на
ноды в `/opt/bcm/keys/`; приватный ключ никогда не попадает в репозиторий.

- проверка: sha256 (целостность) + `gpg --verify` детачнутой `.asc` в изолированном keyring'е;
- аварийный обход (не рекомендуется): `BCM_ALLOW_UNSIGNED=1 bcm --update`.

## Выпуск релиза (для мейнтейнера)

```bash
scripts/release.sh 1.0.2        # X.Y.Z — строго новее текущей bcm/VERSION
```

Скрипт: сначала прогоняет **предрелизные проверки** `tests/release_check.sh` (гейт), затем
бампит `bcm/VERSION`, коммитит, ставит тег `vX.Y.Z`, пушит, локально собирает и
**GPG-подписывает** `bcm-X.Y.Z.tar.gz` (+ `.asc` + `.sha256`) и публикует **GitHub Release**
через `gh`. Приватный ключ остаётся на машине мейнтейнера.

**Предрелизные проверки** (`tests/release_check.sh` — гейт в release.sh и в CI; можно
запускать вручную): semver VERSION, `bash -n`, `shellcheck -S error`, полнота
`bcm_deploy_to_node` (каждый lib раскатывается), целостность `source`-ссылок, функции меню,
подстановка `__PLACEHOLDER__` шаблонов, отсутствие закоммиченных секретов, манифест релиза,
публичный ключ. Без доступа к кластеру — чистая статика.

**Требуется (one-time):**
- `gh` (авторизован: `gh auth login`), `gpg`;
- релизный ключ (`BCM_SIGNING_KEY` или `git config user.signingkey`);
- публичный ключ подписанта закоммичен в `bcm/keys/` (бутстрап — `bcm/keys/README.md`).

Workflow `.github/workflows/release.yml` гоняет `tests/release_check.sh` + сверку `VERSION==тег`
на push в main/PR/тег; сам Release он не создаёт.

### Бутстрап ключа подписи (один раз)
```bash
gpg --full-generate-key                                      # ed25519 или RSA-4096
gpg --armor --export <FPR> > bcm/keys/bcm-release-pub.asc
git add bcm/keys/bcm-release-pub.asc && git commit -m "keys: add release signing public key" && git push
```
