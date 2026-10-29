# Architecture (HLD)

## Диаграмма

![HLD DeadlineBot](https://raw.githubusercontent.com/KQ06/project/main/docs/hld.png)

- Исходник PlantUML: [docs/hld.puml](https://github.com/KQ06/project/blob/main/docs/hld.puml)
- Рендер: `plantuml -tpng docs/hld.puml` или https://www.plantuml.com/plantuml/uml/

## Акторы

| Актор | Роль |
|-------|------|
| Студент | Ведёт личные дедлайны, получает напоминания, экспортирует календарь |
| Староста группы | Создаёт группу, добавляет общие дедлайны |
| Администратор бота | Смотрит метрики, обслуживает систему |

## Внешние системы

| Система | Интеграция |
|---------|-----------|
| Telegram Bot API | Единственный канал общения с пользователями; long polling или webhook по HTTPS |
| Календарные приложения | Односторонний обмен через файл `.ics` (пользователь импортирует сам) |
| Мониторинг и хранилище бэкапов | Healthcheck бота, ежесуточное копирование БД |

## Компоненты

| Компонент | Назначение |
|-----------|-----------|
| Handlers / Routers | Приём команд и callback-запросов (aiogram), маршрутизация |
| Dialogs (FSM) | Пошаговые диалоги (добавление, правка, настройка) |
| Keyboards / Templates | Кнопки и шаблоны сообщений |
| DeadlineService | Создание, изменение, закрытие, удаление дедлайнов, валидация |
| PriorityService | Расчёт приоритета (см. [FR-03](FR-03-Priority)) |
| StatsService | Недельная статистика |
| GroupService | Группы, коды приглашений, права старосты |
| IcsExportService | Генерация файла iCalendar |
| AdminService | Метрики для администратора |
| Scheduler | Периодические задачи: напоминания, дайджест, бэкап |
| Notification Sender | Отправка сообщений с повторами и обработкой блокировки бота |
| Repository layer | Единая точка доступа к данным; позволяет заменить SQLite на PostgreSQL |
| SQLite | Хранилище: `users`, `deadlines`, `groups`, `group_members`, `reminders_log` |
| Config | Токен, `ADMIN_IDS`, часовой пояс по умолчанию — из переменных окружения |

## Основные потоки

1. **Ввод:** Студент → Telegram → Handlers → (FSM) → DeadlineService → Repository → SQLite.
2. **Напоминание:** Scheduler → DeadlineService (задачи с наступившей отметкой) → Notification Sender → Telegram → Студент; запись в `reminders_log`.
3. **Экспорт:** Handlers → IcsExportService → Repository → файл `.ics` → Telegram → Студент.

## Архитектурные решения

- Монолитный процесс бота — достаточно для NFR-04 (до 3 000 пользователей).
- Слой репозиториев изолирует БД — миграция на PostgreSQL без изменения бизнес-логики.
- Приоритет считается «на лету», не хранится — не устаревает.

[← Home](Home)
