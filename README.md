# lynx-lab

Рабочая база знаний по экосистеме **Lynx** (ByteDance/TikTok) и по нативным пакетам,
которые мы для неё пишем.

Это не код. Это то, что должно пережить паузы между заходами: что проверено, где грабли,
что уже сломано в наших же спеках, и в каком порядке всё делать.

## Зачем

Lynx Lab развивает нативные библиотеки для прикладных сценариев на Android и iOS.
Первый проверяемый хост — Sparkling. Перед разработкой сверяем возможности
Sparkling и Lynx и изучаем готовые реализации, в том числе
[Tamer4Lynx](https://github.com/tamer4lynx/tamer4lynx). Для каждого заимствования
проверяем лицензию конкретных файлов и сохраняем авторство и уведомления.
Подключение и поведение подтверждаем на целевом хосте.

[Дорожная карта](#порядок-работ) задаёт приоритеты, [STATE.md](STATE.md) хранит
результаты проверок, [GitHub issues](https://github.com/PopLocker714/lynx-lab/issues)
отслеживают отдельные задачи.

## Статус пакетов

| Пакет | Статус | Оценка | Дефектов открыто | Спека |
|---|---|---|---|---|
| `@lynx-lab/secure-store` | 🔨 проверен на Sparkling, первый npm-релиз впереди | не оценено | — | [спека](docs/packages/lynx-secure-store.md) · [исследование](docs/secure-store-research.md) |
| `lynx-permissions` | 📋 спека готова | 4.5–6 нед | 9 | [docs/packages/lynx-permissions.md](docs/packages/lynx-permissions.md) |
| `lynx-notify` (локальные) | 📋 спека готова | 8–9 нед | 10 | [docs/packages/lynx-notify.md](docs/packages/lynx-notify.md) |
| `lynx-notify` (провайдеры) | 📋 спека готова | +7 нед | — | там же |
| `@lynx-lab/edge-to-edge` | 🔨 проверен на Sparkling, первый npm-релиз впереди | — | — | [docs/packages/lynx-edge-to-edge.md](docs/packages/lynx-edge-to-edge.md) |
| `@lynx-lab/app-lifecycle` | ✅ **выпущен 1.0.0** | — | 0 | [npm](https://www.npmjs.com/package/@lynx-lab/app-lifecycle) · [репозиторий](https://github.com/PopLocker714/lynx-app-lifecycle) |
| `lynx-browser-handoff` | 🗒 набросок | 1.5–2 нед | — | [docs/packages/lynx-browser-handoff.md](docs/packages/lynx-browser-handoff.md) |
| `@lynx-lab/crypto` | ✅ **выпущен 1.1.0** | — | 0 | [npm](https://www.npmjs.com/package/@lynx-lab/crypto) · [репозиторий](https://github.com/PopLocker714/lynx-crypto) |
| `lynx-deeplinks` | 🗒 набросок | 2 нед | — | [docs/packages/lynx-deeplinks.md](docs/packages/lynx-deeplinks.md) |
| `lynx-websocket` | 🗒 набросок | 3–4 нед | — | [docs/packages/lynx-websocket.md](docs/packages/lynx-websocket.md) |
| `lynx-webview-plus` | 🗒 набросок | 3–4 нед | — | [docs/packages/lynx-webview-plus.md](docs/packages/lynx-webview-plus.md) |
| `lynx-ota` | 🗒 набросок | неск. недель | — | [docs/packages/lynx-ota.md](docs/packages/lynx-ota.md) |

Легенда: 🗒 набросок · 📋 спека готова · 🔨 в работе · ✅ выпущен

## С чего начинать любой заход

Общий [стандарт пакетов](docs/package-standard.md),
[политика поддержки версий](docs/compatibility-policy.md) и
[конфиги стиля/strict TS](standards/README.md) задают pipeline разработки.
Текущий статус внедрения и выпуска — в [STATE.md](STATE.md).

**0. [STATE.md](STATE.md) — где мы остановились, что доказано, что дальше.**
Один файл, который возвращает в контекст после паузы. Читать первым, всегда.


1. **[docs/01-platform-traps.md](docs/01-platform-traps.md)** — шесть ловушек, которые
   бьют по каждому пакету одинаково. Каждая выглядит как рабочий код и молча не работает.
   Читать перед любой строкой натива.
2. **[docs/02-modularity.md](docs/02-modularity.md)** — почему один npm-пакет, а не пакет
   на провайдера, и как устроен выбор на этапе сборки.
3. Спека нужного пакета в `docs/packages/`.
4. **[docs/spikes.md](docs/spikes.md)** — что проверить руками до написания кода.

## Порядок работ

Приоритет задаёт порядок разработки. Каждый пакет можно выпустить, как только
он проходит собственные проверки и выпуск согласован.

1. **Закрыть текущие релизы.** Crypto 1.1.0, App Lifecycle 1.0.0 и
   Edge-to-edge 0.1.0 доступны в npm. Ближайшая задача — подготовить первый
   выпуск Secure Store. Открыты чтение Keychain на заблокированном iPhone,
   восстановление из бэкапа и поздний callback после уничтожения
   `LynxView` на физическом iPhone. Для выпуска указать подтверждённые версии ОС и
   хоста и настроить npm Trusted Publishing.
   [Текущая проверка](STATE.md) · [Политика поддержки](docs/compatibility-policy.md).
2. **Crypto и формы — выполнено.** Crypto 1.1.0 поддерживает SHA-256 для PKCE и
   HMAC-SHA-256. В Edge-to-edge 0.1.0 есть `SafeAreaView avoidKeyboard`.
   Реальные ReactLynx `<input>` и `<textarea>`, прокрутку к активному полю и
   возврат отступов после закрытия клавиатуры проверили в Sparkling-пробнике
   на Android и iOS. Прокрутку к полю реализует сама форма.
   [Спека Crypto](docs/packages/lynx-crypto.md) ·
   [Спека Edge-to-edge](docs/packages/lynx-edge-to-edge.md) ·
   [Tamer Crypto](https://github.com/tamer4lynx/tamer4lynx/tree/main/packages/tamer-crypto) ·
   [Tamer Screen](https://github.com/tamer4lynx/tamer-screen) ·
   [Tamer Insets](https://github.com/tamer4lynx/tamer-insets).
3. **Deep Links, OAuth и вход через Google и Apple.** Разрабатываем четыре
   самостоятельных пакета. Имена в плане рабочие.

   - `@lynx-lab/deep-links` принимает входящие Android App Links, iOS Universal
     Links и URL-схемы. Даёт начальный URL при холодном запуске и события для
     открытого приложения. Используется также для навигации и возврата после оплаты.
   - `@lynx-lab/browser-handoff` открывает системную браузерную сессию и возвращает
     результат, включая callback или отмену. В первом сквозном OAuth-сценарии
     приложение использует Crypto для PKCE и Secure Store для хранения токенов.
     Серверное подтверждение входа остаётся ответственностью интеграции.
   - `@lynx-lab/google-sign-in` подключает Google через Credential Manager на
     Android и Google Sign-In SDK на iOS.
   - `@lynx-lab/apple-sign-in` подключает AuthenticationServices на iOS.
     Для Android планируем проверить официальный web-поток Apple через системный браузер.

   Подключение Google и Apple независимо. Сначала проверяем входящие ссылки и
   браузерную сессию, затем сквозной OAuth и адаптеры провайдеров. Пробник должен
   пройти вход, отмену, возврат по callback и восстановление сессии.

   [Deep Links](docs/packages/lynx-deeplinks.md) ·
   [Browser Handoff](docs/packages/lynx-browser-handoff.md) ·
   [Tamer Linking](https://github.com/tamer4lynx/tamer-linking) ·
   [Tamer Auth](https://github.com/tamer4lynx/tamer-auth) ·
   [Tamer Browser](https://github.com/tamer4lynx/tamer-display-browser) ·
   [OAuth для нативных приложений](https://www.rfc-editor.org/rfc/rfc8252) ·
   [Google на Android](https://developer.android.com/identity/sign-in/credential-manager-siwg) ·
   [Google на iOS](https://developers.google.com/identity/sign-in/ios/start-integrating) ·
   [Apple на iOS](https://developer.apple.com/documentation/authenticationservices/implementing-user-authentication-with-sign-in-with-apple) ·
   [Apple на других платформах](https://developer.apple.com/documentation/signinwithapple/incorporating-sign-in-with-apple-into-other-platforms).
4. **WebSocket и WebView.** Оба направления входят в план. Для WebSocket
   проверить двусторонний обмен, включая бинарные сообщения, смену сети и
   переподключение после возврата из фона. Для WebView проверить встраиваемый элемент,
   обмен сообщениями и политику навигации. Сверить возможности Lynx, Sparkling и
   Tamer, затем составить объём адаптации под сценарии, которые ещё не закрыты.
   [Спека WebSocket](docs/packages/lynx-websocket.md) ·
   [Спека WebView](docs/packages/lynx-webview-plus.md) ·
   [Tamer Transports](https://github.com/tamer4lynx/tamer-transports) ·
   [Tamer WebView](https://github.com/tamer4lynx/tamer-webview) ·
   [Схемы Sparkling](https://tiktok.github.io/sparkling/guide/scheme.html).
5. **Stack/Tabs.** Запланировать после базовых модулей. Проверить, можно ли
   построить декларативный интерфейс вкладок и стеков поверх нативных переходов
   Sparkling с сохранением состояния каждой вкладки и системным Back.
   [Навигация Sparkling](https://tiktok.github.io/sparkling/guide/multi-page-navigation.html) ·
   [Tamer Router](https://github.com/tamer4lynx/tamer-router).

### Исследование локальной SQLite

Локальная база нужна для первого запуска приложения и работы с данными
офлайн. Первый кандидат — `@sigx/lynx-sqlite` 0.35.0. Архив содержит
нативные реализации для Android и iOS. Пакет связывает их через
`sigx prebuild` и зависит от пакетов SignalX. Подключение к Sparkling пока
не подтверждено. `tamer-local-storage` предоставляет хранилище
ключ–значение на SharedPreferences и UserDefaults. Встроенный Storage
Sparkling тоже предоставляет операции с парами ключ–значение.
[Архив SignalX](https://registry.npmjs.org/@sigx/lynx-sqlite/-/lynx-sqlite-0.35.0.tgz) ·
[Исходники SignalX](https://github.com/signalxjs/lynx/tree/main/packages/lynx-sqlite) ·
[Tamer Local Storage](https://github.com/tamer4lynx/tamer-local-storage) ·
[Sparkling API](https://tiktok.github.io/sparkling/apis/index.html).

В пробнике для Android и iOS проверить регистрацию моста, запросы с
параметрами, откат транзакции при ошибке, миграцию схемы при обновлении
приложения и сохранность записей после перезапуска. Отдельно проверить
сценарий с готовым `.db` из ресурсов приложения: копирование при первом
запуске и сохранность пользовательских данных после обновления. По результату
выбрать готовый модуль, адаптер к Sparkling или свой мост.
[Пример импорта базы в Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/#import-an-existing-database).

Разрешения, локальные и push-уведомления и OTA сохраняются в бэклоге.
Разрешения поднимаются в очередь, когда их требует конкретная интеграция.

### Распространение и вклад в Tamer

Первая заявка в Awesome Lynx — один PR с Crypto, App Lifecycle, Edge-to-edge
и Secure Store. Подаём её, когда все четыре пакета первой группы опубликованы.
У каждого пакета свой выпуск в npm. В заявку включаем ссылки на npm и
репозиторий, короткие примеры и проверенные профили Sparkling. [Правила Awesome Lynx](https://github.com/funcsio/awesome-lynx/blob/main/contributing.md) ·
[Пример заявки Tamer](https://github.com/funcsio/awesome-lynx/pull/5).

После своей реализации и проверок предложить Tamer точечные issues или PR
для воспроизведённых проблем. Первые кандидаты — проверка типа массива в
`getRandomValues` и явная ошибка Secure Store при записи без нативного моста.
[Tamer Crypto](https://github.com/tamer4lynx/tamer4lynx/tree/main/packages/tamer-crypto) ·
[Tamer Secure Store](https://github.com/tamer4lynx/tamer-secure-store).

## Свежесть

Lynx движется быстро: месячные релизы, 300+ коммитов в месяц. У каждого документа
в шапке стоит `verified` и `lynx_version`. **Факт старше трёх месяцев считается
неподтверждённым**, пока не перепроверен.

Актуальные версии на момент последней проверки:

- Lynx **4.0.1** (2026-07-31)
- Sparkling npm `latest` — **2.0.1**, но живая ветка `2.1.0-rc.36`; шаблон пинит Lynx **3.9.0**
- `@lynx-js/react` **0.124.0**, `@lynx-js/types` **4.1.0**

## Документы

- [docs/00-verdict.md](docs/00-verdict.md) — стоит ли вообще ставить на Lynx
- [docs/01-platform-traps.md](docs/01-platform-traps.md) — общие ловушки
- [docs/02-modularity.md](docs/02-modularity.md) — модульность и обнаружение
- [docs/03-ecosystem.md](docs/03-ecosystem.md) — что в экосистеме есть и чего нет
- [docs/04-risk.md](docs/04-risk.md) — риск ставки и дистрибуция
- [docs/05-shop.md](docs/05-shop.md) — интернет-магазин на Lynx
- [docs/packages/back-and-calls.md](docs/packages/back-and-calls.md) — жест «назад» с предпросмотром и звонки на WebRTC
- [docs/spikes.md](docs/spikes.md) — спайки
- [DECISIONS.md](DECISIONS.md) — лог решений
- [SOURCES.md](SOURCES.md) — все проверенные источники с датами
