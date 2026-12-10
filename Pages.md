# Pages — публикация пользовательской документации

Пользовательская документация проекта **DeadlineBot** ведётся в каталоге [`docs/`](https://github.com/KQ06/project/tree/main/docs) основного репозитория и автоматически собирается и публикуется на **GitHub Pages** с помощью универсального workflow GitHub Actions ([`.github/workflows/pages.yml`](https://github.com/KQ06/project/blob/main/.github/workflows/pages.yml)).

Внутренние проектные артефакты (требования, архитектура HLD, WBS, бэклог, оценки, бюджет) остаются в [Wiki](Home).

---

## Публичные ссылки

- **Публичный сайт документации (GitHub Pages):** https://kq06.github.io/project/
- **Примеры зелёных прогонов в GitHub Actions:**
  - Первый деплой: [Deploy docs to GitHub Pages #48601875512](https://github.com/KQ06/project/actions/runs/48601875512)
  - Повторный деплой после правки `docs/index.md`: [Deploy docs to GitHub Pages #48603197931](https://github.com/KQ06/project/actions/runs/48603197931)
- **Workflow публикации:** [`.github/workflows/pages.yml`](https://github.com/KQ06/project/blob/main/.github/workflows/pages.yml)

---

## Страницы пользовательской документации (`docs/`)

| Файл | Ссылка на сайте | Назначение |
|---|---|---|
| `docs/index.md` | [Главная страница](https://kq06.github.io/project/) | Точка входа: что делает DeadlineBot, для кого предназначен, основные возможности, шпаргалка команд и навигация |
| `docs/quick-start.md` | [Быстрый старт](https://kq06.github.io/project/quick-start.html) | Первый запуск в Telegram (`/start`), настройка часового пояса, добавление и закрытие первого дедлайна |
| `docs/user-guide.md` | [Руководство пользователя](https://kq06.github.io/project/user-guide.html) | Подробное описание команд `/add`, `/list`, `/done`, `/edit`, `/delete`, напоминаний, `/timezone`, `/top`, `/stats`, `/export` |
| `docs/faq.md` | [Частые вопросы (FAQ)](https://kq06.github.io/project/faq.html) | Решения типичных проблем пользователей (формат даты, часовые пояса, пропущенные напоминания, экспорт `.ics`) |
| `docs/assets/workflow-overview.png` | [Иллюстрация](https://kq06.github.io/project/assets/workflow-overview.png) | Схема пользовательского пути задачи от `/add` до `/done` и `/stats` |

---

## Параметры настройки GitHub Actions и Pages

- **Источник публикации (`Settings → Pages`):** `GitHub Actions` (`build_type: workflow`).
- **Триггеры (`on`):** `push` в ветку `main` и ручной запуск `workflow_dispatch`.
- **Права (`permissions`):** `contents: read`, `pages: write`, `id-token: write`.
- **Используемые официальные actions:** `actions/checkout@v4`, `actions/configure-pages@v5`, `actions/jekyll-build-pages@v1` (`source: ./docs`, `destination: ./_site`), `actions/upload-pages-artifact@v3`, `actions/deploy-pages@v4`.

---

[← Home](Home)
