# vendor

Здесь лежат копии чужих скиллов, которые я подключил. Агент читает скилл как промпт и запускает его скрипты с моими
правами. Поэтому чужой скилл попадает на машину только после того, как я его прочитал.

Скилл подключён ссылкой из `~/.agents/skills` на папку здесь, как скиллы `agent-kit`. Программа `npx skills` эти
скиллы не знает и не обновляет.

## Скиллы

| Скилл | Источник | Путь в источнике | Коммит |
|---|---|---|---|
| `writing-for-agents` | mattpocock/skills | `skills/productivity/writing-for-agents` | `32165827` (2026-08-19) |
| `handoff` | mattpocock/skills | `skills/productivity/handoff` | `0f5e033e` (2026-10-06) |
| `abstraction` | EpicenterHQ/epicenter | `.agents/skills/abstraction` | `7be34ca6` (2026-11-01) |
| `google-devdocs-style` | EpicenterHQ/epicenter | `.agents/skills/google-devdocs-style` | `823cdbeb` (2026-08-26) |
| `deslop` | MrZoyo/deslop-GPT | `skills/deslop` | `0cc15c03` (2026-09-04) |
| `redaktura` | N1arko/redaktura-skills | `redaktura` | `d1ebaff4` (2026-08-10) |
| `blast-radius` | Lancetnik/skills | `skills/engineering/blast-radius` | `e7c6c14d` (2026-12-10) |
| `pr-review` | Lancetnik/skills | `skills/engineering/pr-review` | `e7c6c14d` (2026-12-10) |
| `review` | Lancetnik/skills | `skills/engineering/review` | `e7c6c14d` (2026-12-10) |
| `spec-review` | Lancetnik/skills | `skills/engineering/spec-review` | `e7c6c14d` (2026-12-10) |
| `grilling` | Lancetnik/skills | `skills/productivity/grilling` | `e7c6c14d` (2026-12-10) |
| `repo-tidy` | Lancetnik/skills | `skills/productivity/repo-tidy` | `e7c6c14d` (2026-12-10) |
| `show-me` | Lancetnik/skills | `skills/productivity/show-me` | `e7c6c14d` (2026-12-10) |

Коммит — тот, с которым копия совпадает байт в байт.

## Как обновить скилл

1. Склонируй источник во временную папку.
2. Посмотри изменения: `git diff <коммит>..HEAD -- <путь>`.
3. Прочитай каждый изменённый файл, особенно скрипты и `agents/`.
4. Если всё в порядке, скопируй папку сюда поверх старой.
5. Запиши новый коммит в таблицу.

## Как добавить скилл

1. Склонируй источник во временную папку и прочитай папку скилла целиком.
2. Скопируй её в `vendor/<автор>/<скилл>`.
3. Поставь ссылки:

   ```bash
   ln -s ~/dev/agent/vendor/<автор>/<скилл> ~/.agents/skills/<скилл>
   ln -s ../../.agents/skills/<скилл> ~/.claude/skills/<скилл>
   ```

4. Добавь строку в таблицу.
