<div align="center">

<a href="https://github.com/flint-proxy"><img src="https://raw.githubusercontent.com/flint-proxy/.github/main/brand/banner-utls.jpg" alt="uTLS для Flint: ClientHello свежих Firefox и Chrome" width="100%"></a>

**Временный набор патчей поверх [MetaCubeX/utls](https://github.com/MetaCubeX/utls) и [refraction-networking/utls](https://github.com/refraction-networking/utls): Firefox 158, Chrome 155, фикс классических P-256 key share и исправление CVE в zstd.**

[English](README.md) · **Русский**

<p>
  <a href="https://github.com/flint-proxy/utls/tags"><img src="https://img.shields.io/github/v/tag/flint-proxy/utls?style=flat-square&color=FF6B00&logo=github&label=tag" alt="Последний тег"></a>
  <a href="https://github.com/flint-proxy/utls/actions/workflows/go.yml"><img src="https://img.shields.io/github/actions/workflow/status/flint-proxy/utls/go.yml?branch=oviron&style=flat-square&logo=githubactions&logoColor=white&label=Go%20tests" alt="Тесты Go"></a>
  <a href="https://github.com/MetaCubeX/utls"><img src="https://img.shields.io/badge/upstream%20base-metacubex%2Futls%20v1.9.0--mod--meta-162B3D?style=flat-square" alt="База апстрима"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/flint-proxy/utls?style=flat-square&color=2B6CB0" alt="Лицензия BSD-3-Clause"></a>
</p>

<p>
  <a href="#что-содержит-этот-набор-патчей">Матрица патчей</a> ·
  <a href="#ветки-и-подключение">Ветки и подключение</a> ·
  <a href="#политика-возврата-к-апстриму">Политика возврата</a> ·
  <a href="#экосистема-flint">Экосистема Flint</a>
</p>

</div>

> [!IMPORTANT]
> **Это временный форк-мост, а не постоянная замена uTLS.**
> Путь Go-модуля намеренно оставлен `github.com/metacubex/utls` (подключается через `replace`), чтобы его можно было безболезненно убрать, как только [refraction-networking/utls](https://github.com/refraction-networking/utls) и [MetaCubeX/utls](https://github.com/MetaCubeX/utls) выпустят эти изменения в релизе.

---

## Что содержит этот набор патчей

Полные технические детали — в [FORK.md](FORK.md). Текущая дельта поверх `MetaCubeX/utls` (`v1.9.0-mod-meta`):

| Патч | Зачем нужен сейчас | Статус в апстриме |
| :--- | :--- | :--- |
| **`HelloFirefox_158` + 240 Б GREASE ECH** | Точно повторяет ClientHello актуального Firefox stable (NSS 3.127) с `X25519MLKEM768` (`HelloFirefox_Auto` указывает сюда) | [refraction-networking/utls#427](https://github.com/refraction-networking/utls/pull/427) |
| **`HelloChrome_155`** | Бэкпорт из `master` `refraction-networking/utls` (`6ebdceb`) — дефолтный отпечаток `Xray-core v26.11.9` (`HelloChrome_Auto` остаётся Chrome 133) | Есть в `master` `refraction-networking/utls`, но ещё не дошёл до `MetaCubeX/utls` |
| **Сохранение приватного ключа каждого классического key share** | Убирает срыв рукопожатия, когда сервер выбирает P-256 вместо X25519 у отпечатков с несколькими ключами (`firefox120`, `firefox158`) | [refraction-networking/utls#433](https://github.com/refraction-networking/utls/pull/433) |
| **`klauspost/compress v1.20.4`** | Закрывает панику/падение декодера zstd-сертификатов (`GHSA-fpmh-frq8-7rj8`), что важно для Firefox 158 | `MetaCubeX/utls` пока на `v1.17.9`, `refraction-networking/utls` на `v1.20.1`; исправление в `v1.20.2` (обновление поднимает `go` до `1.25`) |
| **Исправления из открытых pull request** | Транскрипт сертификата TLS 1.3, отказ ECH, удаление ключей key share после рукопожатия, закрытие REALITY fallback и другие; список в [FORK.md](FORK.md) | Открыты в обоих апстримах |

`HelloChrome_Auto` (Chrome 133) и `HelloFirefox_120` не отличаются от базы.

## Ветки и подключение

| Ветка | База апстрима | Потребитель |
| :--- | :--- | :--- |
| **`oviron`** *(по умолчанию)* | `MetaCubeX/utls` (`v1.9.0-mod-meta`) | [flint-proxy/mihomo](https://github.com/flint-proxy/mihomo/blob/compat/README.ru.md) (`compat`) |

Подключение через `replace` в `go.mod`:

```go
replace github.com/metacubex/utls => github.com/flint-proxy/utls v1.9.0-oviron.6
```

## Политика возврата к апстриму

Теги именуются как `v<base>-oviron.<n>` (например `v1.9.0-oviron.6`). При выходе нового тега в `MetaCubeX/utls` ветка `oviron` перебазируется на него, прогоняется `go test ./...`, а все уже принятые в апстриме коммиты удаляются. Когда все правки попадут в апстрим, репозиторий будет заархивирован, а `replace` в `flint-proxy/mihomo` — убран.

## Экосистема Flint

Часть [Flint](https://github.com/flint-proxy): приложения для macOS, Windows, Linux, Android и роутеров на двух ядрах, mihomo и Concord. Все репозитории и их связи — на [странице организации](https://github.com/flint-proxy#how-the-repositories-fit-together).

## Лицензия

BSD-3-Clause, без изменений относительно апстрима uTLS. См. [LICENSE](LICENSE).
