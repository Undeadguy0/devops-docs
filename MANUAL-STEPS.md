# ПР 9: ручные шаги после «да» на push

Локально подготовлены `main` (шаги 1.6 и 2.2) и цепочка веток для следующих PR.
Ветки идут друг за другом: каждая основана на предыдущей. Следующую ветку
отправляйте в GitHub и открывайте PR **только после merge предыдущей**, иначе в PR
попадут чужие коммиты. После каждого merge делайте `git switch main && git pull`.

Порядок веток: `fix/status-message` → `ci/publish-docs` → `fix/pages-permissions` →
`docs/add-recovery-link` → `docs/fix-recovery-link` → `ci/validate-docs` →
`test/broken-link-check`.

## 0. Репозиторий (на GitHub)
1. Создать **публичный** репозиторий `devops-docs` (без лицензии и `.gitignore`;
   README не нужен, он уже есть локально). Аккаунт `Undeadguy0`.
2. Локально: `git remote add origin git@github.com:Undeadguy0/devops-docs.git`.
3. Отправить `main`: `git push -u origin main`.
   *Скриншоты:* страница репозитория, `git remote -v`, структура репозитория.

## 1. Первый запуск CI (шаг 2.2)
1. Actions → CI — code quality → последний запуск → `pylint`: убедиться в зелёном.
   *Скриншоты:* событие `push`, версия Python 3.12, установка зафиксированных
   версий, шаг Static analysis без сообщений.

## 2. Обязательная проверка (шаг 2.3)
1. Settings → Rules → Rulesets → New branch ruleset: имя `protect-main`,
   цель — ветка по умолчанию `main`, Require status checks to pass, проверка
   `pylint`. Bypass list не заполнять.
   *Скриншот:* настройка ruleset.
2. (Желательно) попытаться сделать прямой `git push` в `main` и сохранить отказ
   GH013 (для этого нужен новый коммит, например пустой `git commit --allow-empty`
   в локальной **копии** main; затем откатить его не через reset --hard).
   *Скриншот:* сообщение GH013.

## 3. Инцидент 1: W0612 (шаги 2.4–2.6)
1. Сначала отправить только дефектный коммит:
   `git push -u origin fix/status-message~1:refs/heads/fix/status-message`.
2. Создать PR `fix/status-message` → `main`. Дождаться красной проверки.
   *Скриншоты:* красный PR с блокировкой merge; журнал Static analysis с
   сообщением `src/status.py:6:4: W0612` (проверить строку по журналу).
3. Отправить исправление: `git push origin fix/status-message`. Дождаться зелёной
   проверки, merge, удалить ветку. *Скриншоты:* тот же PR после исправления,
   merge, отдельный запуск CI по `push` в `main`.
4. `git switch main && git pull`.

## 4. Pages и инцидент 2 (шаги 3.1–3.7)
1. Settings → Pages → Build and deployment → Source: **GitHub Actions**.
   *Скриншот:* настройка.
2. `git push -u origin ci/publish-docs`, PR в `main` (в PR пройдёт только pylint),
   merge. Открыть запуск Publish documentation: `build` зелёный, `deploy` красный.
   *Скриншоты:* запуск, журнал `deploy` с сообщением про `id-token: write`.
3. **Не нажимать Re-run.** `git switch main && git pull`, затем
   `git push -u origin fix/pages-permissions`, PR, merge. Дождаться успеха
   `build` и `deploy`. *Скриншоты:* успешный запуск, URL окружения, ссылки на оба PR.
4. Открыть `https://Undeadguy0.github.io/devops-docs/`: главная, «Эксплуатация»,
   «Журнал инцидентов», отметка «Версия: 1». *Скриншоты:* три страницы.
5. В журнале `build` найти создание `site/index.html`, в `Upload Pages artifact` —
   загрузку каталога `site`. *Скриншоты:* два фрагмента журнала.

## 5. Инцидент 3 (шаги 4.1–4.4)
1. `git push -u origin docs/add-recovery-link`, PR. Зафиксировать **зелёный**
   pylint, merge. *Скриншот:* зелёный PR.
2. Запуск Publish documentation после merge должен упасть на Build documentation
   (ссылка на `recovery.md`), `deploy` не стартует. Открыть сайт: версия остаётся 1.
   *Скриншоты:* красный запуск, журнал, сайт с версией 1.
3. `git switch main && git pull`, `git push -u origin docs/fix-recovery-link`,
   PR, merge, дождаться `build` + `deploy`. *Скриншоты:* успешный запуск, сайт с
   версией 2 и переход по ссылке в «Журнал типовых инцидентов».

## 6. Самостоятельная часть (шаги 5.1–5.3)
1. `git push -u origin ci/validate-docs`, PR, merge (оба шага зелёные).
   *Скриншот:* зелёный PR.
2. `git switch main && git pull`, затем `git push -u origin test/broken-link-check~1:refs/heads/test/broken-link-check`
   (только коммит с битой ссылкой), PR → красная проверка до merge.
   Затем `git push origin test/broken-link-check` (удаляет ссылку), зелёная проверка,
   merge. *Скриншоты:* красный и зелёный запуск контрольного PR.

## 7. Проверки перед сдачей (таблица 5)
`git ls-files` и `git status` — убедиться, что `site/`, `.env`, ключей и токенов нет.
*Скриншот:* вывод команд.

## 8. Отчёт
В `.typ` отчёта заменить все заглушки `[СКРИНШОТ: …]`, `[ССЫЛКА: …]`,
`[РЕЗУЛЬТАТ: …]` на реальные данные и пересобрать PDF:
`typst compile PR9-ci-pylint-pages.typ`. Методичка требует формат `.docx`;
уточнить у преподавателя, принимается ли PDF из Typst.
