# FreeMusic — пакет для PWA и сборки Android APK

## Что уже подготовлено
- Главная страница переименована в `index.html`.
- Исправлена смена темы: палитра меняет фон, панели, текст, кнопки и акценты; выбор сохраняется.
- Поиск объединяет доступные результаты Яндекс Музыки, Deezer, Apple/iTunes, Audius, MusicBrainz и Internet Archive; карточки дедуплицируются и сортируются по совпадению.
- Добавлено получение обложек для части записей MusicBrainz через Cover Art Archive.
- Российская подборка использует доступные публичные чарты Apple Music RU, Deezer и поиск Яндекс Музыки.
- Добавлены PWA manifest, иконки и Service Worker (кэширует оболочку, но не аудио/API).
- Добавлена конфигурация Capacitor для Android.

## Важное ограничение каталога
Нельзя легально встроить «почти весь каталог VK Музыки» простым поиском в открытом API: внутренний API VK Music не является публичным интерфейсом; сторонние описания прямо отмечают, что это закрытый API. Яндекс Music также часто интегрируют через неофициальные клиентские библиотеки/эндпоинты, поэтому такой доступ может меняться и не гарантируется. Apple Music предоставляет официальный большой каталог и поиск, но для полноценного API нужны Developer Token, а для личной библиотеки — авторизация пользователя; это требует отдельной серверной настройки. Поэтому текущая версия использует доступные открытые/публичные источники, а для части треков показывает переход на исходную платформу. Результаты, доступность обложек и воспроизведение зависят от страны, CORS и условий сервиса. Это не гарантирует полный каталог VK/Яндекс.

Полезные документы:
- Apple Music API: https://developer.apple.com/documentation/applemusicapi
- Apple Music API Search: https://developer.apple.com/documentation/applemusicapi/search
- Yandex Music API (сторонняя библиотека, не официальный публичный API): https://yandexmusicapicsharp.readthedocs.io/ru/latest/api/branches/search.html
- Описание внутреннего API VK Music как закрытого (сторонняя документация): https://github.com/MuXolotl/MusiMuX/blob/main/docs/API.md

## Запуск как сайт / установка PWA
1. Разместите содержимое `www/` на HTTPS-хостинге (например, GitHub Pages).
2. Откройте сайт в Chrome на Android.
3. Меню браузера → «Установить приложение» / «Добавить на главный экран».
4. Service Worker работает только через HTTPS или localhost.

## Сборка APK через Capacitor
Нужны Node.js LTS, Android Studio и Android SDK.
1. Распакуйте ZIP.
2. В корне проекта выполните:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. В Android Studio дождитесь Gradle Sync.
4. Для тестовой сборки: Build → Build Bundle(s) / APK(s) → Build APK(s).
5. Для публикации создайте подписанный APK/AAB через Build → Generate Signed Bundle / APK.

## Фоновое воспроизведение
- В обычном браузере/установленной PWA аудио-элемент и Media Session поддерживают управление с экрана блокировки и могут продолжать играть при сворачивании вкладки. Сам браузер и Android могут остановить страницу из-за энергосбережения.
- В Android APK на базе WebView гарантировать полноценный режим фонового музыкального приложения нельзя только HTML/JS: для надёжной работы при закрытом экране нужен нативный Android Foreground Service + MediaSession (постоянное уведомление, управление аудио и обработка аудиофокуса). В этой версии добавлены web Media Session handlers, но нативный foreground service ещё не реализован.
- Чтобы проверить фоновый режим: запустите поток, сверните приложение, проверьте шторку уведомлений и настройки энергосбережения. Для Android отключите оптимизацию батареи для приложения, если система его выгружает.

## Настройка Supabase
В HTML сохранены исходные Supabase URL и publishable key из загруженного проекта. Убедитесь, что таблицы и RLS-политики `profiles`, `favorites`, `friendships` уже настроены в вашем проекте Supabase. Публичный publishable key допустим только при корректных RLS-политиках; секретный service-role key нельзя помещать в HTML.


## Новые функции: музыкальные базы и ИИ-чат

В интерфейсе добавлены вкладки **ИИ-чат** и **Базы**. Основной поиск также пытается получить дополнительные результаты из подключённого серверного каталога.

### Что реально подключается через API
- **Jamendo** — поиск треков через официальный API. Нужен `client_id`; учитывайте лицензию каждого трека и поле `audiodownload_allowed`.
- **Freesound** — поиск звуков/сэмплов и MP3-превью через API. Бесплатное использование API разрешено для некоммерческих целей; коммерческое использование требует отдельного согласования. Это в основном звуковые эффекты, а не каталог полноценных песен.
- **ИИ-чат** — работает через OpenAI Responses API из Supabase Edge Function. Нужен собственный OpenAI API key; он хранится только в Supabase Secrets, не в HTML.

### Сервисы, которые добавлены как ссылки, но не как автоматические API-каталоги
SoundCloud, Free Music Archive, Mixkit, FreePD, Musopen, Fugue/Icons8, Mubert, Zvukogram и Recmuse отображаются как источники с переходом на сайт. Их нельзя честно объявить интегрированными API без соответствующего ключа, разрешения/договора или публичного API.
- У Free Music Archive публичный API отключён; хотлинкинг аудио и скрейпинг без одобрения не разрешены.
- SoundCloud предусматривает embed/Widget API и требует соблюдения правил атрибуции.
- Mixkit разрешает использование музыки в рамках своей Stock Music Free License, но это не означает право перепродавать или раздавать её как самостоятельный каталог.
- Fugue/Icons8 имеет API и условия доступа; запросите подходящий план/разрешение на интеграцию в приложение.

### 1. Создать таблицу истории ИИ-чата
В Supabase → SQL Editor → New query вставьте и выполните `supabase_setup_ai.sql`.

### 2. Задать секреты в Supabase
Откройте Project Settings → Edge Functions → Secrets и добавьте:
- `OPENAI_API_KEY` — ваш ключ OpenAI API (обязателен для ИИ-чата).
- `JAMENDO_CLIENT_ID` — ключ приложения Jamendo (для поиска Jamendo).
- `FREESOUND_API_KEY` — ключ Freesound API (для поиска звуковых эффектов).

Не вставляйте эти секреты в `index.html`, GitHub Pages или APK. Не передавайте OpenAI key в браузер.

### 3. Опубликовать Edge Functions
Установите Supabase CLI и войдите в аккаунт, затем из корня проекта выполните:
```bash
supabase login
supabase link --project-ref booipieixatsgzolbqzy
supabase functions deploy freemusic-ai-chat
supabase functions deploy freemusic-catalog
```
Если CLI попросит настройки проекта, выберите тот же Supabase-проект, который уже указан в `index.html`.

### 4. Получить API-доступы
- Jamendo: https://developer.jamendo.com/ — зарегистрируйте приложение и получите `client_id`.
- Freesound: https://freesound.org/apiv2/apply — запросите API key.
- OpenAI: https://platform.openai.com/api-keys — создайте API key и добавьте его только в Supabase Secrets.

После настройки обновите сайт. Для APK выполните `npx cap sync android` и пересоберите приложение.

### Ограничения
ИИ-чат не включится, пока не задан `OPENAI_API_KEY` и не опубликована функция. API-каталоги Jamendo/Freesound не включатся без своих ключей. FreeMusic не скачивает и не копирует защищённые аудиофайлы. Условия сервисов и доступность API могут меняться.

### Официальные документы
- Jamendo API: https://developer.jamendo.com/v3.0/docs
- Jamendo tracks / download permission: https://developer.jamendo.com/v3.0/tracks
- Freesound API: https://freesound.org/docs/api/overview.html
- Freesound API terms: https://freesound.org/docs/api/terms_of_use.html
- SoundCloud API / playback: https://developers.soundcloud.com/docs/api/guide
- Free Music Archive developer notice: https://freemusicarchive.org/app-developers
- Mixkit Stock Music Free License: https://mixkit.co/license/modal/musicFree/
- Fugue API: https://developers.icons8.com/docs/music
- Supabase Edge Function secrets: https://supabase.com/docs/guides/functions/secrets
- OpenAI Responses API: https://platform.openai.com/docs/api-reference/responses
