# 🎯 Roadmap: Junior Flutter Developer

> **Цель:** Закрепиться как Junior Flutter Developer и вырасти до Middle за 6 месяцев
> **Старт:** Уже есть pet-проекты и опыт Flutter
> **Формат:** параллельно с учёбой в BSUIR (3–4 курс)
> **Результат:** оффер Junior/Middle Flutter Developer

---

## 📌 Цель

За 6 месяцев превратить pet-проекты в production-ready портфолио, закрыть пробелы в архитектуре и тестировании, пройти собеседования и получить оффер Junior Flutter Developer (с перспективой Middle).

**Целевые роли:**
- Junior Flutter Developer
- Flutter Developer (Mobile)
- Cross-platform Developer (Flutter)

---

## ✅ Что я уже умею

| Навык | Уровень | Подтверждение |
|---|---|---|
| **Flutter / Dart** | Уверенный | 5+ pet-проектов |
| **Cross-platform (6 платформ)** | Уверенный | WeatherApp — Android, iOS, Web, Windows, Linux, macOS |
| **State Management (BLoC)** | Средний | BlueFin — финансовый трекер |
| **Firebase** | Средний | Pisarick_guessr — multiplayer |
| **Supabase** | Средний | BlueFin — offline-first sync |
| **REST API** | Средний | WeatherApp |
| **Git / GitHub** | Средний | Публичные репозитории |
| **Gradle / Build config** | Базовый | AutoPartsCatalog |
| **Custom Widgets** | Средний | Все проекты |
| **Английский B1** | Средний | Чтение документации |

---

## ❌ Чего мне не хватает

| Пробел | Приоритет | Почему важно |
|---|---|---|
| **Архитектура (Clean Architecture, MVVM)** | 🔴 Критично | Спрашивают на 90% собеседований |
| **Тестирование (Unit / Widget / Integration)** | 🔴 Критично | Без тестов нет production-кода |
| **SOLID, паттерны проектирования** | 🔴 Критично | Фундамент архитектуры |
| **DI (get_it, Riverpod, Injectable)** | 🟡 Важно | Стандарт в командах |
| **Riverpod** | 🟡 Важно | Второй популярный state manager |
| **CI/CD (GitHub Actions, Codemagic)** | 🟡 Важно | Автоматизация сборки |
| **Публикация в App Store / Google Play** | 🟡 Важно | Реальный опыт релиза |
| **Code review культура** | 🟡 Важно | Работа в команде |
| **Интеграция нативных модулей (Platform Channels)** | 🟢 Полезно | Плюс на собеседовании |
| **Isolates / асинхронность** | 🟡 Важно | Производительность |
| **Продвинутый Git (rebase, cherry-pick)** | 🟡 Важно | Командная работа |
| **Flutter DevTools / профилирование** | 🟢 Полезно | Оптимизация |
| **Опыт работы в команде** | 🔴 Критично | Без этого нет оффера |

---

## 📚 Какие темы нужно изучить (с конкретными источниками)

### 🎯 Dart (углубление)

| Этап | Источник | Конкретные темы | Практика | Проект |
|---|---|---|---|---|
| **Продвинутый Dart** | Книга: Dart Apprentice (Kodeco) | Generics, mixins, extension methods, isolates, streams, async/await глубоко | Рефакторинг своих проектов | Пакет на pub.dev |
| **Функциональный Dart** | YouTube: Flutter Mapp | Immutability, Either, Option, чистые функции | Внедрение в проект | Рефакторинг BlueFin |
| **Isolates** | YouTube: Flutter Devs | compute(), Isolate.spawn, передача данных | Тяжёлые вычисления в фоне | Оптимизация парсинга JSON |

### 🏗️ Архитектура

| Этап | Источник | Конкретные темы | Практика | Проект |
|---|---|---|---|---|
| **Clean Architecture** | Статья на Habr + YouTube Reso Coder | Слои: presentation, domain, data; use cases; репозитории | Рефакторинг AutoPartsCatalog | Приложение с 3 слоями |
| **MVVM** | YouTube: Reso Coder | ViewModel, State, binding | Реализация MVVM | Простой CRUD |
| **SOLID** | Книга: Чистая архитектура (Мартин) | 5 принципов SOLID на Dart | Рефакторинг кода | Pull request с рефакторингом |
| **Feature-first структура** | Flutter Architecture Blueprint (YouTube) | Структура папок, модульность | Перестройка проектов | README с описанием структуры |

### 🧠 State Management

| Этап | Источник | Конкретные темы | Практика | Проект |
|---|---|---|---|---|
| **BLoC углублённо** | bloclibrary.dev | Bloc, Cubit, EventTransformer, hydrated_bloc | Рефакторинг всех проектов на BLoC | BlueFin v2 |
| **Riverpod** | riverpod.dev | Providers, Notifier, AsyncNotifier, codegen | Новый проект на Riverpod | WeatherApp v2 |
| **Provider** | YouTube: Flutter Devs | ChangeNotifierProvider, Consumer | Мини-проект | — |

### 🎨 UI/UX и анимации

| Этап | Источник | Конкретные темы | Практика | Проект |
|---|---|---|---|---|
| **Кастомные виджеты** | Книга: Flutter Cookbook (Kodeco) | CustomPaint, CustomPainter, LayoutBuilder | Рисование графиков | Своя библиотека виджетов |
| **Анимации** | Курс: Animations in Flutter (Kodeco) | Implicit, Explicit, Hero, Rive, Lottie | Анимация переходов | Анимированное приложение |
| **Адаптивность** | docs.flutter.dev/ui/layout/responsive | MediaQuery, LayoutBuilder, breakpoints | Поддержка 6 платформ | Адаптивный дизайн |
| **Дизайн-система** | m3.material.io | Токены, темы, color schemes | Своя тема | Дизайн-система для проекта |

### 🧪 Тестирование

| Этап | Источник | Конкретные темы | Практика | Проект |
|---|---|---|---|---|
| **Unit-тесты** | Книга: Flutter Test (Kodeco) | test(), expect(), mockito, bloc_test | 50+ unit-тестов | Покрытие 60%+ |
| **Widget-тесты** | YouTube: Flutter Devs | testWidgets, find, pumpAndSettle | Тесты для UI | Покрытие UI |
| **Integration-тесты** | docs.flutter.dev/testing/integration-tests | integration_test, flutter driver | E2E-сценарии | Тест для BlueFin |
| **Golden-тесты** | Flutter Docs: matchesGoldenFile | Визуальная регрессия | Golden-тесты для UI | — |

### 🔌 Backend & интеграции

| Этап | Источник | Конкретные темы | Практика | Проект |
|---|---|---|---|---|
| **REST API глубоко** | pub.dev/packages/dio | dio, interceptors, retry, кэш | API-слой с ошибками | WeatherApp v2 |
| **GraphQL** | pub.dev/packages/graphql_flutter | Queries, Mutations, Subscriptions | Мини-проект | Клиент для GraphQL API |
| **WebSocket** | pub.dev/packages/web_socket_channel | Realtime-соединения | Чат | Realtime-чат |
| **Firebase глубоко** | firebase.google.com/docs/flutter/setup | Auth, Firestore, Cloud Functions, Analytics, Crashlytics | Production-интеграция | Pisarick v2 |
| **Platform Channels** | docs.flutter.dev/platform-integration/platform-channels | MethodChannel, EventChannel | Нативный код | Кастомный плагин |

### 🚀 DevOps / CI/CD

| Этап | Источник | Конкретные темы | Практика | Проект |
|---|---|---|---|---|
| **Git продвинутый** | Книга: Pro Git (git-scm.com/book/ru) | rebase, cherry-pick, squash, submodules | Чистая история | GitHub-репо |
| **GitHub Actions** | docs.github.com/en/actions | Workflows, matrix builds, secrets | CI для проектов | Автосборка APK |
| **Codemagic / Fastlane** | docs.codemagic.io | Автоматизация сборки и релиза | Публикация в Play Store | Релиз приложения |
| **Публикация в Store** | play.google.com/console | Подпись, AAB, скриншоты, описание | Публикация | 1 приложение в Play Store |

### 📐 System Design (для мобильных приложений)

| Этап | Источник | Конкретные темы | Практика | Проект |
|---|---|---|---|---|
| **Mobile System Design** | Статья на Habr | Offline-first, кэширование, синхронизация | Проектирование BlueFin | Диаграмма архитектуры |
| **Оптимизация производительности** | docs.flutter.dev/perf/best-practices | RepaintBoundary, const, DevTools | Профилирование | Ускорение UI |
| **Безопасность** | docs.flutter.dev/security | Хранение токенов, шифрование, obfuscation | Secure storage | Безопасный проект |

---

## 🗓️ План по месяцам

### Месяц 1: Архитектура + Dart

| Неделя | Тема | Источник | Практика | Дедлайн |
|---|---|---|---|---|
| 1 | Продвинутый Dart | Dart Apprentice | Generics, isolates | ✅ |
| 2 | Clean Architecture | Habr + Reso Coder | Рефакторинг AutoParts | ✅ |
| 3 | SOLID + паттерны | Чистая архитектура | Рефакторинг проектов | ✅ |
| 4 | Feature-first структура | Flutter Blueprint | Перестройка 3 проектов | ✅ |

**Результат месяца:** AutoPartsCatalog переписан на Clean Architecture с feature-first структурой

---

### Месяц 2: State Management + Тестирование

| Неделя | Тема | Источник | Практика | Дедлайн |
|---|---|---|---|---|
| 5 | BLoC углублённо | bloclibrary.dev | Рефакторинг BlueFin | ✅ |
| 6 | Riverpod | riverpod.dev | Новый проект на Riverpod | ✅ |
| 7 | Unit-тесты | Kodeco | 50+ тестов | ✅ |
| 8 | Widget + Integration тесты | Flutter Docs | E2E для BlueFin | ✅ |

**Результат месяца:** Покрытие тестами 60%+ в двух проектах

---

### Месяц 3: UI/UX + Анимации

| Неделя | Тема | Источник | Практика | Дедлайн |
|---|---|---|---|---|
| 9 | Custom Widgets | Flutter Cookbook | Своя библиотека | ✅ |
| 10 | Анимации | Kodeco Animations | Анимированное приложение | ✅ |
| 11 | Адаптивность | Flutter Docs | Поддержка 6 платформ | ✅ |
| 12 | Дизайн-система | Material 3 | Своя тема | ✅ |

**Результат месяца:** Анимированное адаптивное приложение с дизайн-системой

---

### Месяц 4: Backend + DevOps

| Неделя | Тема | Источник | Практика | Дедлайн |
|---|---|---|---|---|
| 13 | Firebase глубоко | Firebase Docs | Pisarick v2 | ✅ |
| 14 | REST + WebSocket | dio + web_socket_channel | Realtime-чат | ✅ |
| 15 | CI/CD | GitHub Actions + Codemagic | Автосборка APK | ✅ |
| 16 | Публикация в Store | Play Console | 1 приложение в Play Store | ✅ |

**Результат месяца:** Приложение опубликовано в Play Store

---

### Месяц 5: Портфолио + Резюме

| Неделя | Тема | Источник | Практика | Дедлайн |
|---|---|---|---|---|
| 17 | Финализация 3 проектов | GitHub | README, скриншоты, demo | ✅ |
| 18 | Резюме (RU + EN) | Habr Career / LinkedIn | Ревью от 3 человек | ✅ |
| 19 | LinkedIn + GitHub оптимизация | LinkedIn | 50+ коннектов | ✅ |
| 20 | Mock-интервью | YouTube + сообщества | 3 mock-интервью | ✅ |

**Результат месяца:** Готовое портфолио и резюме

---

### Месяц 6: Поиск работы

| Неделя | Тема | Источник | Практика | Дедлайн |
|---|---|---|---|---|
| 21 | Массовые отклики | HH.ru, LinkedIn, rabota.by, Telegram | 100+ откликов | ✅ |
| 22 | Технические интервью | Подготовка | 5+ тех. интервью | ✅ |
| 23 | Финальные собеседования | — | 2+ финала | ✅ |
| 24 | Оффер + переговоры | — | Получение оффера | ✅ |

**Результат месяца:** Оффер Junior Flutter Developer

---

## 💼 Проекты для портфолио

### Проект 1: Production-ready приложение (Месяц 1–3)

**Задача:** Переписать AutoPartsCatalog на Clean Architecture
**Стек:** Flutter, BLoC, Clean Architecture, Dio, Freezed
**Что сделать:**
- Разбить на слои: data / domain / presentation
- Внедрить DI (get_it / injectable)
- Покрыть unit-тестами (60%+)
- Настроить CI через GitHub Actions
- README с диаграммой архитектуры

**Ссылка:** GitHub-репозиторий с документацией

---

### Проект 2: Realtime-приложение (Месяц 4)

**Задача:** Realtime-чат или multiplayer-игра
**Стек:** Flutter, Firebase, BLoC, WebSocket
**Что сделать:**
- Realtime-синхронизация
- Push-уведомления (FCM)
- Offline-first кэш
- Анимированный UI
- Интеграционные тесты

**Ссылка:** GitHub + демо-видео

---

### Проект 3: Опубликованное приложение (Месяц 4–5)

**Задача:** Опубликовать приложение в Google Play
**Стек:** Flutter, любой backend
**Что сделать:**
- Подписать приложение (keystore)
- Собрать AAB
- Оформить страницу в Play Console
- Скриншоты, описание, иконка
- Пройти review и опубликовать
- Настроить Crashlytics + Analytics

**Ссылка:** Ссылка на Play Store в резюме

---

### Проект 4 (бонус): Пакет на pub.dev (Месяц 5)

**Задача:** Опубликовать свой пакет
**Что сделать:**
- Вынести переиспользуемый код (custom widget / утилита)
- Написать документацию
- Настроить CI для публикации
- Опубликовать на pub.dev

**Ссылка:** pub.dev/packages/your_package

---

## 🎤 Какие собеседования пройду

### Этап 1: Скрининг (HR)

**Что будет:**
- Рассказ о себе
- Почему Flutter
- Ожидания по зарплате
- Английский (базовый)

**Подготовка:** Elevator pitch, ответ на «Почему Flutter?»

---

### Этап 2: Техническое интервью (Dart + Flutter)

**Что будет:**
- Dart: async/await, isolates, streams, generics
- Flutter: lifecycle, build context, keys, hot reload
- Live coding: написать виджет

**Подготовка:** YouTube: Flutter Interviews, свои проекты

---

### Этап 3: Архитектурное интервью

**Что будет:**
- Clean Architecture: зачем слои
- BLoC vs Riverpod vs Provider
- DI, тестирование
- Разбор pet-проектов

**Подготовка:** Разбор своих проектов, Habr: архитектура Flutter

---

### Этап 4: Live Coding

**Что будет:**
- Написать виджет с нуля
- Решить задачу на Dart
- Работа с API

**Подготовка:** LeetCode Dart, Codewars

---

### Этап 5: Финальное (с тимлидом)

**Что будет:**
- Мотивация, планы
- Fit в команду
- Вопросы о компании

**Подготовка:** 5+ вопросов о компании и команде

---

## 📨 Сколько откликов отправлю

| Платформа | Количество | Период | Ожидание |
|---|---|---|---|
| **HH.ru** | 50+ | Месяц 5–6 | 8+ скринингов |
| **LinkedIn** | 30+ | Месяц 5–6 | 5+ скринингов |
| **rabota.by** | 20+ | Месяц 5–6 | 3+ скрининга |
| **Telegram-каналы** | 15+ | Месяц 5–6 | 3+ отклика |
| **Referrals** | 5+ | Месяц 5–6 | 1+ интервью |
| **Итого** | **120+** | **2 месяца** | **15+ скринингов, 8+ тех. интервью** |

**Стратегия:**
- Первые 20 откликов — тренировочные
- После 10 скринингов — корректировка резюме
- Фокус на вакансии, где совпадение 60–70%
- Параллельно откликаться на стажировки

---

## 🏢 Какие компании интересуют

### Беларусь (Минск)

| Компания | Направление | Почему интересна |
|---|---|---|
| **EPAM** | Flutter, Mobile | Крупные проекты, обучение, стажировки |
| **Innowise Group** | Flutter, Mobile | Разнообразие проектов, менторство |
| **IBA Group** | Mobile, Enterprise | Стабильность, крупные заказчики |
| **AIBY** | Flutter, Mobile AI | 50+ продуктов, 2B+ установок |
| **Godel Technologies** | Flutter, Mobile | Англоязычные проекты |
| **Andersen** | Flutter, Mobile | Крупные международные проекты |
| **iTechArt** | Flutter, Mobile | Стажировки, обучение |
| **Exadel** | Flutter, Mobile | Международные клиенты |
| **Wargaming** | Mobile | Масштабные проекты |

### Удалённо (Россия / Международные)

| Компания | Направление | Почему интересна |
|---|---|---|
| **Яндекс** | Mobile, Flutter | Сильная школа, менторство |
| **Т-Банк** | Mobile | Высокие стандарты |
| **Сбер** | Mobile | Масштабные проекты |
| **VK** | Mobile | Большая Flutter-команда |
| **Wildberries** | Mobile, Flutter | Активно используют Flutter |

---

## 💰 Какой ожидаемый уровень дохода

### Беларусь (Минск), Junior Flutter

| Источник | Диапазон (BYN/мес) | Примечание |
|---|---|---|
| **Devby.io** | 1,500 – 3,000 BYN | Junior Flutter |
| **ERI Research** | 2,000 – 4,000 BYN | Молодые специалисты |
| **Threads (IT-сообщество)** | $800 – 1,500 | Junior Mobile |
| **HH.ru (Минск)** | 1,800 – 3,500 BYN | Junior Flutter |

**Реалистичный диапазон Junior в Минске:**
**2,000 – 4,000 BYN/мес** (≈$650–1,300) на старте.

### Через год (Middle)

| Уровень | Диапазон |
|---|---|
| **Middle (BYN)** | 4,000 – 7,000 BYN |
| **Middle (удалёнка, RUB)** | 200,000 – 350,000 RUB |
| **Middle (удалёнка, USD)** | $2,500 – 4,500 |

**Стратегия:** Начать с белорусского рынка или стажировки, через год — выйти на удалёнку.

---

## 📈 Как пойму через 6 месяцев, что действительно вырос

### Технические критерии

| Критерий | Как проверить | Целевое значение |
|---|---|---|
| **Dart** | Пишу isolates, generics, extension methods | Уверенно |
| **Архитектура** | Проектирую Clean Architecture с нуля | 3+ проекта |
| **State Management** | Владею BLoC + Riverpod | Оба |
| **Тестирование** | Пишу unit + widget + integration тесты | 60%+ покрытие |
| **CI/CD** | Настроен GitHub Actions | 3+ проекта |
| **Публикация** | Приложение в Play Store | 1+ |
| **Code review** | Могу дать и принять ревью | Уверенно |

### Проектные критерии

| Критерий | Как проверить | Целевое значение |
|---|---|---|
| **Портфолио** | 3+ production-ready проекта | 3 репозитория |
| **Play Store** | Опубликованное приложение | 1+ |
| **pub.dev** | Свой пакет | 1 пакет |
| **README** | Документация с диаграммами | Все проекты |

### Карьерные критерии

| Критерий | Как проверить | Целевое значение |
|---|---|---|
| **Резюме** | Прошло ревью от 3+ человек | Готово |
| **LinkedIn** | 100+ просмотров профиля | Оптимизирован |
| **Отклики** | 120+ отправлено | 120+ |
| **Скрининги** | 15+ HR-звонков | 15+ |
| **Тех. интервью** | 8+ технических собеседований | 8+ |
| **Оффер** | Получен оффер | 1+ |

### Личные критерии

- **Могу объяснить** архитектуру своего проекта за 5 минут
- **Могу спроектировать** новое приложение с нуля
- **Могу написать** виджет с анимацией за 30 минут
- **Чувствую уверенность** на техническом интервью
- **Есть нетворк** из 5+ человек во Flutter-сообществе

---

## ⚠️ Риски и как их снизить

| Риск | Вероятность | Митигация |
|---|---|---|
| **Нехватка времени** | Высокая | 3–4 часа/день, выходные — 6 часов |
| **Нет джуновских вакансий** | Высокая | Стажировки, удалёнка, фриланс как переходный этап |
| **Выгорание** | Средняя | 1 день отдыха в неделю, спорт |
| **Конкуренция на джунов** | Высокая | Уникальное портфолио, публикации, менторство |
| **Слабый английский** | Низкая | Читать документацию на английском |

---

## 📋 Чек-лист готовности к офферу

- [ ] Dart: продвинутый уровень (isolates, generics)
- [ ] Clean Architecture: 3+ проекта
- [ ] BLoC + Riverpod: владею обоими
- [ ] Тесты: 60%+ покрытие в 2 проектах
- [ ] CI/CD: GitHub Actions настроен
- [ ] Публикация: 1 приложение в Play Store
- [ ] pub.dev: 1 пакет опубликован
- [ ] 3+ production-ready проекта на GitHub
- [ ] Резюме (RU + EN) прошло ревью
- [ ] LinkedIn оптимизирован
- [ ] 120+ откликов отправлено
- [ ] 8+ технических интервью пройдено
- [ ] 1+ оффер получен

---

**Автор:** Voitko Timofei
**Дата:** 2026
**Версия:** 1.0
**GitHub:** github.com/Wholito
