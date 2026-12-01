---
verified: 2026-08-21
lynx_version: 4.0.1
status: draft
---

# lynx-crypto

Выпущенный API включает `getRandomValues` и `randomUUID`.
Актуальный объём расширения указан в разделе [Следующая версия](#следующая-версия).

## Почему нужен

`getRandomValues` и `crypto.subtle`: **0 результатов** и в `lynx-family/primjs`,
и в `lynx-family/lynx`. Всё дерево PrimJS (660 путей) не содержит ни одного файла
по `random|crypto|entropy`. Нет глобала `crypto`, нет `randomUUID`.

noble-curves, tweetnacl, libsignal отказываются работать без CSPRNG.
`Math.random` на QuickJS не считается.

## Что разблокирует

| Кому | Зачем |
|---|---|
| Магазин | ключи идемпотентности для платежей, идентификаторы установки, дедупликация |
| OAuth | PKCE требует SHA-256 |
| Мессенджер | вообще любое шифрование |

## Ключевое проектное решение

Обычный Native Module или N-API через `@lynx-js/weak-node-api`?

Аргументы за N-API: `getRandomValues` ожидается **синхронным** и часто зовётся
в тесных циклах крипто-библиотеками, а каждый вызов обычного модуля конвертирует
аргументы через `JSValueToPubValue` / `PubValueToJSValue`.

Ограничение: **одна NAPI-декларация на библиотеку**.

## Спецификация, которую надо соблюсти

- `crypto.getRandomValues(typedArray)` **заполняет и возвращает тот же самый**
  TypedArray, а не копию
- бросает `QuotaExceededError` свыше 65536 байт
- отвергает не-целочисленные типизированные массивы
- `crypto.randomUUID`: v4 из того же источника энтропии, корректные биты версии и варианта

Нативные API: `java.security.SecureRandom` и `SecRandomCopyBytes`.

## Следующая версия

План от 2026-12-02. Добавить подмножество Web Crypto на существующем
Android/iOS-мосте. Сохранить контракты RNG, UUID и явной установки глобала.

- `crypto.subtle.digest('SHA-256', data)` возвращает `Promise<ArrayBuffer>`.
  Первый сценарий — формирование PKCE challenge для авторизации.
- HMAC-SHA-256 поддерживает импорт raw ключа с `keyUsages`, `sign` и `verify`.
  Проверить соответствие алгоритма и разрешённых операций ключа, корректность
  проверки изменённого сообщения и подписи. Использовать платформенные примитивы
  и сравнение MAC с постоянным временем относительно содержимого.
- Сверить стандартные векторы SHA-256 и HMAC на Android и iOS и проверить срезы
  `BufferSource` с ненулевым смещением. До реализации проверить доступность
  выбранных платформенных API на объявленных минимальных ОС. Тестировать архив
  на проверяемом Sparkling-хосте.

Референс — [Tamer Crypto](https://github.com/tamer4lynx/tamer4lynx/blob/main/packages/tamer-crypto/README.md).
Его [podspec](https://github.com/tamer4lynx/tamer4lynx/blob/main/packages/tamer-crypto/ios/tamercrypto/tamercrypto.podspec)
объявляет iOS 14. Выбор реализации для нашего минимума остаётся частью проектирования.
Следующие алгоритмы рассматриваем по сценариям потребителей.
[Web Crypto](https://www.w3.org/TR/webcrypto/) ·
[PKCE](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.2) ·
[Общий приоритет](../../README.md#порядок-работ).

---

## Реализация начата: 2026-08-21

Репозиторий: **https://github.com/PopLocker714/lynx-crypto**
Пакет на npm: **`@lynx-lab/crypto`** (скоуп `@lynx-lab` выбран как общий для всех
пакетов; решение принято до первой публикации, потому что переезд между
unscoped и scoped после релиза стоит депрекейта).

### Решения, принятые при написании

**Форма моста: base64 `String`, а не `byte[]`.** `byte[]` действительно легальный
возврат (`LynxMethodWrapper.returnTypeToChar` даёт `'a'`) и прилетает в JS настоящим
`ArrayBuffer`. Но `String` это `'T'` из `commonTypeToChar`, ветки, общей для параметров
и возвратов, а на iOS он едет по `_C_ID` → `NSString`, самому исхоженному пути
в `PerformMethodInvocation`. При 16–32 байтах на вызов кодирование бесплатно.
`byte[]` это патч на 1.1, когда конвейер доказан.

**Спека WebCrypto соблюдена, хотя мутация на месте невозможна.** TypedArray через
мост не проходит вообще: `LynxJSIModule::invokeMethod` принимает аргумент только
если `o.isArrayBuffer()`, а `Uint8Array` этой проверки не проходит. И даже настоящий
`ArrayBuffer` копируется memcpy на границе JSI (`ValueUtils::ConvertPiperToArrayBuffer`)
и ещё раз на платформенном слое. Поэтому заполняет массив JS-обёртка, а не натив,
и тот же объект возвращается.

**iOS-половина на Objective-C, не на Swift.** Маркер `@LynxNativeModule("...")` это
препроцессорный макрос под `#if defined(__OBJC__)`, раскрывающийся в
`@class LynxNativeModuleMarker;`. В Swift он существовать не может, а регулярка гема
`cocoapods-lynx-library` требует ровно это написание.

### Новые находки, поднятые в T-пространство

Ни одна из них не была известна до написания кода:

Все семь подняты в общий реестр: [docs/01-platform-traps.md](../01-platform-traps.md),
записи **T7–T13**. Здесь оставлена только ссылка, чтобы реестр был один.

