# Backlog — бэклог проекта

Бэклог ведётся в [Issues](https://github.com/KQ06/project/issues). Каждая задача связана с элементом [WBS](WBS) (колонка WBS) и имеет лейблы по трём основаниям декомпозиции плюс приоритет MoSCoW.

## Лейблы

| Основание | Лейблы |
|---|---|
| Архитектура | `backend`, `bot`, `db`, `integration` |
| Фаза | `analysis`, `design`, `implementation`, `testing`, `deployment` |
| Релиз | `MVP`, `Release-1`, `Release-2`, `Release-3` |
| Приоритет (MoSCoW) | `must`, `should`, `could`, `wont` |

## Приоритизация MoSCoW

- **Must** — без этого бот не решает основную задачу (ввод, список, закрытие, напоминания, тесты).
- **Should** — важно, но MVP работает и без этого (диалог кнопками, приоритет, статистика, .ics, деплой).
- **Could** — желательно (группы, админка, мониторинг, дайджест).
- **Won't** — сознательно не делаем в этом семестре (голосовой/AI-ввод, LMS).

## Задачи

| ID | Задача | WBS | Релиз | Приоритет | Лейблы |
|---|---|---|---|---|---|
| B-01 | Структура проекта и запуск aiogram-бота | 1.1.1 | MVP | Must | `backend`, `implementation`, `MVP`, `must` |
| B-02 | Конфигурация через переменные окружения | 1.1.2 | MVP | Must | `backend`, `implementation`, `MVP`, `must` |
| B-03 | Команды /start и /help | 1.1.3 | MVP | Must | `bot`, `implementation`, `MVP`, `must` |
| B-04 | Проектирование схемы БД | 1.2.1 | MVP | Must | `db`, `design`, `MVP`, `must` |
| B-05 | Репозиторий данных (CRUD дедлайнов, SQLite) | 1.2.2 | MVP | Must | `db`, `implementation`, `MVP`, `must` |
| B-06 | Команда /add (формат «название | дата | часы | вес») | 1.3.1 | MVP | Must | `bot`, `implementation`, `MVP`, `must` |
| B-07 | Диалог добавления дедлайна с кнопками (FSM) | 1.3.2 | MVP | Should | `bot`, `implementation`, `MVP`, `should` |
| B-08 | Команда /list | 1.3.3 | MVP | Must | `bot`, `implementation`, `MVP`, `must` |
| B-09 | Команда /done | 1.3.4 | MVP | Must | `bot`, `implementation`, `MVP`, `must` |
| B-10 | Команды /edit и /delete | 1.3.5 | MVP | Should | `bot`, `implementation`, `MVP`, `should` |
| B-11 | Планировщик (APScheduler) | 1.4.1 | MVP | Must | `backend`, `implementation`, `MVP`, `must` |
| B-12 | Рассылка напоминаний за 7/3/1 день с журналом | 1.4.2 | MVP | Must | `backend`, `integration`, `implementation`, `MVP`, `must` |
| B-13 | Настройка часового пояса (/timezone) | 1.4.3 | MVP | Should | `bot`, `implementation`, `MVP`, `should` |
| B-14 | Unit-тесты сервисов и парсинга дат | 1.5.1 | MVP | Must | `testing`, `MVP`, `must` |
| B-15 | CI на GitHub Actions (pytest + ruff) | 1.5.2 | MVP | Should | `testing`, `deployment`, `MVP`, `should` |
| B-16 | PriorityService: формула приоритета | 2.1.1 | Release-1 | Should | `backend`, `implementation`, `Release-1`, `should` |
| B-17 | Команда /top | 2.1.2 | Release-1 | Should | `bot`, `implementation`, `Release-1`, `should` |
| B-18 | StatsService: недельная статистика | 2.2.1 | Release-1 | Should | `backend`, `implementation`, `Release-1`, `should` |
| B-19 | Команда /stats и еженедельный дайджест | 2.2.2 | Release-1 | Could | `bot`, `implementation`, `Release-1`, `could` |
| B-20 | IcsExportService: генерация iCalendar | 2.3.1 | Release-1 | Should | `integration`, `implementation`, `Release-1`, `should` |
| B-21 | Команда /export | 2.3.2 | Release-1 | Should | `bot`, `integration`, `implementation`, `Release-1`, `should` |
| B-22 | Модель групп в БД | 3.1.1 | Release-2 | Could | `db`, `design`, `Release-2`, `could` |
| B-23 | Команды /group_create и /join | 3.1.2 | Release-2 | Could | `bot`, `implementation`, `Release-2`, `could` |
| B-24 | Общие дедлайны группы и права старосты | 3.1.3 | Release-2 | Could | `backend`, `implementation`, `Release-2`, `could` |
| B-25 | Админ-команда /admin_stats и логирование | 3.2 | Release-2 | Could | `backend`, `implementation`, `Release-2`, `could` |
| B-26 | Docker-образ и деплой | 3.3.1 | Release-2 | Should | `deployment`, `Release-2`, `should` |
| B-27 | Ежесуточное резервное копирование БД | 3.3.2 | Release-2 | Should | `db`, `deployment`, `Release-2`, `should` |
| B-28 | Мониторинг доступности | 3.3.3 | Release-2 | Could | `deployment`, `Release-2`, `could` |
| B-29 | Голосовой ввод / AI-разбор текста в дедлайн | 4.1 | Release-3 | Won't | `integration`, `analysis`, `Release-3`, `wont` |
| B-30 | Интеграция с LMS (Moodle и др.) | 4.2 | Release-3 | Won't | `integration`, `analysis`, `Release-3`, `wont` |

Итого: 30 задач — Must 11, Should 11, Could 6, Won't 2.

[← Home](Home) · [WBS](WBS)
