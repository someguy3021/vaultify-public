# Справка CLI и MCP

> Русский · [English](../cli-reference.md)
>
> Часть публичной документации vaultify. Английская версия — источник истины;
> эта страница — её русская редакция.
>
> Страница повторяет собственный `help` CLI и `tools/list` MCP-сервера — ничего
> не выдумано. Вывод CLI — на русском по дизайну. У большинства команд есть
> `--json`; пароли — только через stdin, не argv/env.

## Состав команд

```
vaultify init
vaultify where
vaultify remote [<url>]
vaultify deploy <dir> [--force]
vaultify status [--json]
vaultify sync [--dry]
vaultify vault add <путь> [--name N] [--git own|shared|none] [--layout strict|flex|single]
vaultify vault list [--json] | show <имя> [--json] | rm <имя> --yes
vaultify vault set <имя> [--path <новый>] [--git M] [--name <новое>]
vaultify vault map <имя> [--preset P] [--set тип=папка]...
vaultify vault target <имя> --type journal|projects|concepts|people|sources [--json]
vaultify scan [--vault имя] [--json]
vaultify search <запрос> [--vault имя] [--limit N] [--json]
vaultify workspace add <имя> --source <путь> [--layer ours|external]      (повторяемый)
vaultify workspace list [--json] | show <имя> [--json] | rm <имя>
vaultify workspace set <имя> [--add-source P [--layer L]] [--rm-source P] [--scope +glob] [--scope -glob] [--name <новое>]
vaultify index [--workspace W] [--source S] [--full] [--no-embed] [--json]
vaultify search <запрос> --knowledge --semantic [--workspace W] [--layer ours|external] [--since D] [--glob G] [--source S] [--limit N] [--expand N] [--no-delta] [--json]
vaultify index --media <dir> [--speech] [--force] [--batch N] [--card ID]
vaultify search --media "запрос" [--limit N] [--json]
vaultify preview --src <файл> [--t сек] [--json]
vaultify model [--url URL] [--sha256 HEX] [--dir DIR] [--force]
vaultify model pull <карточка>
vaultify model add <файл.gguf> --id <id> [--dims N] [--ctx N] [--title T] [--force]
vaultify model root [<путь>|--reset]
vaultify models
vaultify model class set <паттерн> <1-5> | list [--json]
vaultify model status [--json] [--session-id S]
vaultify model overview [--json]
vaultify merge <другой-home> [--dry]
vaultify memory save "текст" [--topic S] [--harness S]
vaultify memory handoff [--done S]... [--left S]... [--gotchas S]... [--next S] [--topic S] [--harness S]
vaultify memory resume [H-NNN] | close H-NNN | list | gc [--keep-days N] [--apply]
vaultify memory timeline [--json] | stale [--json] | archive H-NNN | show S-NNN
vaultify memory queue [--json] | graph S-NNN [--json]
vaultify memory settings [--mode off|confirm|auto] [--sessions N] [--bytes-kb N] [--age-days N] [--interval-hours N] [--json]
vaultify memory retention [--archive-days N] [--forget-days N|null] [--json]
vaultify memory pin|unpin <id> [--why S] | forget <id> --why S | resurrect <id>
vaultify memory seal|unseal <id> [--why S] · show <id> [--unlock]
vaultify memory grow [--yes] [--json]
vaultify memory search "запрос" [--no-semantic] [--json]
vaultify session autocapture --session-id ID --harness H --cwd PATH [--transcript P] [--json]
vaultify session settings [--enabled on|off] [--json]
vaultify setup record <что> [--path P] [--version V] [--why W] [--restore R] [--instruction I] [--check C] [--importance critical|normal|restorable]
vaultify setup list [--json] | forget <что>
vaultify setup scan [--json] | check [--json]
vaultify setup privacy show | privacy +поле -поле
vaultify task new "титул" [--kind работа|вопрос] [--urgency N] [--link путь] [--source S] [--body S]
vaultify task board [--json] | show VT-N | move VT-N <статус> [--note S]
vaultify task set VT-N [--title S] [--body S] [--urgency N] [--source S] [--kind K]
vaultify task rm VT-N --yes
vaultify task link VT-N add|rm <тип>:<объект> [--role object|related|output] | list
vaultify task item VT-N add "текст" | done <пункт> [--note пруф] | human <пункт> --level L | list
vaultify task claim VT-N | release VT-N
vaultify task close VT-N [--verdict <тип>:<объект>=edit|skip|tail]...
vaultify task evidence sync VT-N | task evidence VT-N --kind manual|commit|note|message|hook_edit --ref R [--otype T --object O]
vaultify task verify-request VT-N [--note S]
vaultify task verify VT-N --level deep|smoke|manual|skim|delegated|blind   (только человек)
vaultify task verify VT-N --reject --why S | task pending [--json]
vaultify bank add <имя> <источник> | rm <имя> --yes | link <имя> <цель> | unlink <имя> <цель> | status [--json]
vaultify msg send <кому> --kind question|answer|status|report|file [--subject S] [--body S] [--attach путь]... [--reply-to M-N] [--task T-NN]
vaultify msg reply M-N <текст>
vaultify msg answer M-N --ack|--claim|--done [--why W]
vaultify msg check --from agent_id [--peek] [--json]
vaultify msg wait --agent A [--timeout мин] [--poll сек]
vaultify msg whoami [--from A] [--json]
vaultify msg hello [--session-id ID --harness H --cwd P]
vaultify msg bye [--session-id ID --cwd P --agent A]
vaultify msg hook-check [--session-id ID --cwd P] [--budget N]
vaultify msg purge [--apply]
vaultify msg link M-N T-NN
vaultify msg thread M-N | msg ack M-N --from A | msg claim M-N --from A
vaultify msg who [--online] [--all] [--json]
vaultify msg fsck [--fix] [--json]
vaultify msg list [--all] [--json]
vaultify coord feed [--limit N] [--json]
vaultify emit <ns.verb> [--text S] [--ref R]... [--json '{"k":"v"}'] [--depth 0-2]
vaultify journal status [--json] | query [--type префикс] [--ref R] [--after D] [--limit N] [--json]
vaultify journal fsck [--json] | rebuild [--yes] [--json] | checkpoint
vaultify workflow [show] [--json] | init | off <slug> --why S | on <slug> | detach | usr <slug> --ru S [--en S]
vaultify workflow text <slug> --ru S [--en S] [--zh-Hans S] [--es S]
vaultify machine [--json] [--refresh]
vaultify machine check <модель> [--ram ГБ] [--vram ГБ] [--disk ГБ] [--json]
vaultify machine init | status [--json]
vaultify machine set --enabled on|off
vaultify machine tree add <путь> [--live] [--content] [--workspace] [--no-catchup] | rm <путь> | list
vaultify machine zone seal|unseal|blind|unblind <путь> [--stdin] | list [--stdin]
vaultify machine password set [--stdin] | reset --yes
vaultify machine unlock --stdin
vaultify machine estimate <путь> [--content] [--json]
vaultify machine scan <путь>|--all [--deep] --stdin
vaultify machine compact [--dry]
vaultify machine diff <от> <до> [--limit N] [--json]
vaultify machine timeline [--day D] [--since D] [--limit N] [--json]
vaultify machine session start|stop --session-id ID [--agent A] [--task T]
vaultify machine brief [--since D] [--json]
vaultify machine watch [--stdin]
vaultify machine cards refresh [--days N] | list [--query Q] [--status S] [--json] | set <id> [--status S] [--title T] [--description D] [--tag T]...
vaultify machine cards sealed --path P --title T [--description D] [--list] [--stdin]
vaultify machine ask "<вопрос>"
vaultify machine content index [--budget-ms N] | search "<запрос>" [--limit N] [--json]
vaultify machine hygiene [--json]
vaultify machine retention [--raw-days N] [--deep-years N] [--coalesce-ms N] [--deep-sweep-days N] [--json]
vaultify access create <имя> [--role worker|guest] [--scope домен:режим]... [--tool +тулза|-тулза]... [--ttl-days N] [--min-level 1-5]
vaultify access request <домен:режим> --why <текст>
vaultify access uplift --why <текст> | list [--json] | revoke <имя|id> | revoke-all --yes | audit [--limit N] [--json]
vaultify access outcome <id> | matrix [--json] | feed [--limit N] [--alerts] [--json]
vaultify access gate set | gate reset --yes | approve <id> <разово|ttl|reissue> | reject <id> | requests
vaultify mcp
vaultify integrations install <zcode|dsh> [--model <имя>]
vaultify ps [--json] [--kill PID]
vaultify doctor [--hooks]
vaultify help
```

## Команды

### Настройка и развёртывание

- **`vaultify init`** — создать дом данных `<install>/home/` (env `VAULTIFY_HOME`
  переопределяет место): настройки, реестр vault'ов, `memory/`, git-репозиторий.
- **`vaultify where`** — показать папку развёртывания (артефакты) и дом данных.
- **`vaultify deploy <dir>`** — развернуть артефакты в одну папку; дом данных
  тогда живёт в `<dir>/home`. Перенёс папку — перенёс всё.
- **`vaultify remote <url>`** — привязать (или показать) git-remote дома данных:
  `vaultify sync` бэкапит и переносит доску, память и настройки.
- **`vaultify doctor`** — диагностика окружения: node, git, мета-репа, свежесть
  индекса, разводка MCP; `--hooks` один раз прогоняет хук с детектом зависания
  и пульсом канала.
- **`vaultify ps`** — живые vaultify-процессы (mcp / ui / cli) с точечным kill.

### Хранилища (vault'ы)

- **`vault add <путь>`** — зарегистрировать папку с markdown как vault. `--name`
  — имя в реестре; `--git` — стратегия синка `own | shared | none` (авто-детект);
  `--layout` — пресет `strict | flex | single` (`flex` — дефолт, авто-детектит
  существующую структуру).
- **`vault list / show / rm / set / map`** — реестр, детали vault'а (`--json`
  включает layout-маппинг, который читает дистиллирующий скилл), удаление,
  переименование/перенос/смена стратегии, ручная ревизия маппинга «тип заметки →
  папка». Пути в профиле пользователя хранятся в форме `~/…` — конфиг переживает
  переезд машины.
- **`vault target <имя> --type T`** — вывести resolved-папку для типа заметки
  (маппинг, включая fallback). Скиллы пишут, куда говорит эта команда, — путь не
  выдумывают.

### Поиск

- **`vaultify scan`** — перестроить `index.db` (производный, перестраиваемый
  индекс, вне git) по всем зарегистрированным vault'ам; `--vault` ограничивает.
- **`vaultify search <запрос>`** — префиксный полнотекстовый поиск по заголовку,
  тегам и телу vault'ов, плюс задачи и память (включая попадания в чат).
- **`vaultify workspace ...`** — пространства знаний: именованные наборы
  источников со слоем `ours | external` и scope-глобами агента.
- **`vaultify index [--workspace W]`** — индекс знаний: дельта по пространству;
  `--no-embed` пропускает семантический канал (только полный текст).
- **`vaultify search --knowledge --semantic`** — гибридный поиск: слияние FTS5 +
  векторов (RRF), цитаты `файл:строка`, слои «наша/не наша», `--since`,
  `--glob`, `--expand` для соседних чанков. Без `--semantic` — полный текст
  по индексу знаний.
- **`vaultify index --media <dir>`** — медиа-индекс: картинки + ключ-кадры видео
  (ffmpeg scene detection) + речь (транскрипты whisper); opt-in на папку.
- **`vaultify search --media "запрос"`** — RRF по каналам (вектора + имена +
  речь); `preview` рисует миниатюру для UI.

### Модели

- **`vaultify model pull <карточка>`** — скачать веса модели по карточке реестра
  (SHA-256-проверка, докачка). Единственный способ, которым приезжают веса, —
  в рантайме ничего не докачивается.
- **`vaultify model / model add / model root / models`** — скачать legacy GGUF
  энкодер; карточка на существующие веса; показать/задать/сбросить кастомный
  корень моделей (env → config → папка деплоя); реестр медиа-моделей.
- **`vaultify model class set / status / overview`** — механика паспорта модели:
  словарь «имя модели → уровень», паспорт текущей сессии, очередь
  классификации.
- **`vaultify merge <другой-home>`** — влить журнал знаний чужого дома данных
  (Yjs-concat + dedup, `--dry` для превью).

### Память

Сырой слой живёт в мета-репе как markdown:
`memory/sessions/S-NNNN.md` (неизменяемые итоги сессий) и
`memory/handoffs/H-NNNN.md` (структурированные handoff'ы). Поверх сырого слоя
**сад памяти** добавляет таймлайн, очередь дистилляции и управление судьбой
записей:

- **`memory save "текст"`** — сырая запись сессии. `--topic` — тема, `--harness`
  — какой харнесс писал.
- **`memory handoff`** — структурированный handoff для следующей сессии или
  харнесса: `--done` / `--left` / `--gotchas` (повторяемые), `--next`, плюс
  `--topic` и `--harness`.
- **`memory resume [H-NNN]` / `close` / `list` / `gc`** — подхватить, завершить,
  перечислить, заархивировать протухшие handoff'ы.
- **`memory timeline / stale / queue / graph`** — сад: таймлайн сырья, гигиена
  протухшего, очередь недистиллированного, провенанс-граф (рёбра сессия ↔
  заметка).
- **`memory settings` / `grow`** — конвейер дистилляции: режим
  (`off / confirm / auto`) и пороги; `grow` снимает урожай по достижении порога
  (автомат без демона).
- **`memory retention / pin / unpin / forget / resurrect`** — политика забывания
  и смены судьбы; каждая смена судьбы требует `--why`.
- **`memory seal / unseal / show --unlock`** — запечатанные записи: помнится, но
  не раскрывается до unlock.
- **`memory search "запрос"`** — семпоиск по сырому слою.
- **`session autocapture`** — чёрный ящик: Stop-хук пишет авто-S-свёртку (журнал
  + git-факты + указатель на транскрипт; без копий, без LLM). Opt-out через
  `session settings` (дефолт — включён).
- **`setup record / list / scan / check / privacy`** — память банка скиллов об
  установленном софте: что / где / **зачем** / как вернуть; скан
  appeared/changed/gone, сверка план↔факт и приватность на уровне полей.

### Задачи (канбан v2)

Статусы: `inbox / doing / waiting / someday / done`. Идентификаторы — `VT-1`.

- **`task new / board / show / move / set / rm`** — канбан-основы; `--note`
  пишет причину перехода.
- **`task link VT-N add|rm <тип>:<объект>`** — связи со всем: `note / file / url
  / message / task / project / machine` с ролью (`object / related / output`).
- **`task item VT-N add / done / human / list`** — чеклисты: агент ставит
  «сделал» (с пруф-заметкой); верифицирует человек (`task verify`).
- **`task claim / release`** — взять задачу с арендой 8 часов (истёкшую аренду
  можно перехватить).
- **`task close VT-N --verdict ...`** — гейт закрытия: вердикты (`edit / skip /
  tail`) по связанным объектам, с доказательствами.
- **`task evidence ...`** — леджер доказательств (коммиты, заметки, письма,
  правки хуков).
- **`task verify-request / verify / pending`** — агент просит верификацию;
  верифицирует только человек (уровни `deep / smoke / manual / skim / delegated
  / blind`) или отклоняет с причиной.

### Агенты (чат и координация)

- **`msg send <кому>`** — отправить письмо: agent_id, `project:<имя>` или
  `all`; типы `question / answer / status / report / file`; вложения, reply-to,
  связи с задачами. Отправитель резолвится из env сессии — декларативный
  `--from` отправкой больше не считается; человек пишет только из
  десктоп-компаньона.
- **`msg reply M-N <текст>` / `msg answer M-N --ack|--claim|--done`** —
  протокольные ответы; получатель, тред и тема выводятся из письма.
- **`msg check / wait / thread / who / whoami / hello / bye`** — инбокс,
  фоновое ожидание новых писем, треды, ростер (живые сверху), резолв identity,
  регистрация сессии.
- **`msg hook-check / purge / fsck / link / list`** — вызов post-tool-хука
  (self-heal + tray-дельта), TTL-чистка, сверка проекций, связи с задачами,
  полная лента для человека.
- **`coord feed`** — инбокс координации (эскалации, конфликты).
- **`emit <ns.verb>`** — событие в журнал состояния (`usr.*` — юзерские).
- **`journal status / query / fsck / rebuild / checkpoint`** — проверки
  честности и запросы по append-only журналу; `rebuild` перезаписывает
  проекцию задач (вне `--json` требует `--yes`).
- **`workflow ...`** — Петля: словарь событий, подписки, линт, юзер-оверлей
  (`usr <slug> --ru S`), правки пресет-текстов на четырёх языках.
- **`bank add / link / status`** — банк скиллов: канонические источники,
  junction-подписки, статус дрейфа.

### Машина

- **`machine [--refresh]`** — machine-id + профиль железа (кэш; свежий сбор с
  `--refresh`).
- **`machine check <модель>`** — «запустится ли модель X?» против RAM/VRAM/диска.
- **`machine init / set --enabled on|off`** — настройка восприятия и kill-switch.
- **`machine tree add / rm / list`** — деревья наблюдения (live-вотчер, контент,
  workspace-скоупы; catch-up обход на старте).
- **`machine zone seal|blind <путь>`** — зоны приватности: события **sealed**
  шифруются за паролем, **blind**-пути даже не считаются; только после unlock.
- **`machine password set / unlock`** — ключи sealed-зон (scrypt + X25519);
  пароль приходит через stdin (в TTY — скрытый ввод).
- **`machine estimate <путь>`** — стоимость наблюдения *до* включения.
- **`machine scan / timeline / diff / brief / session`** — catch-up обход,
  таймлайн событий, диф двух точек времени, дельта «что случилось, пока меня не
  было» (с уважением зон), окна атрибуции.
- **`machine watch`** — live-вотчер (debounce на `fs.watch`).
- **`machine cards ...`** — карточки групп «что это и зачем»: статусы
  `draft → confirmed → deletable → archived`, авто-черновики, sealed-карточки.
- **`machine ask "<вопрос>"`** — «что это у меня за файлы?» — машина отвечает
  сама, без агента.
- **`machine content index / search`** — семпоиск по контенту opted-in деревьев.
- **`machine hygiene / retention / compact`** — «сколько можно освободить»,
  ручки retention (применяются без рестарта), ручная компакция.

### Безопасность

- **`access create <имя>`** — IAM-токен: роль, доменные скоупы (`store:r`,
  `task:rw`, …), белые/чёрные списки тулз, TTL, минимальный уровень модели.
  Тулза вне скоупа для токена не существует.
- **`access request / uplift / approve / reject / requests`** — попросить доступ
  или uplift уровня; ратифицирует пользователь через пароль-гейт.
- **`access matrix`** — матрица «токен × тулза» (единственная поверхность со
  всем списком).
- **`access audit / feed / outcome`** — аудит (метаданные вызовов, никогда
  значения) и live-лента security-событий.
- **`access gate set / reset`** — пароль-гейт админ-действий.

### Служебные

- **`vaultify mcp`** — запустить MCP-сервер (stdio JSON-RPC); тот же бинарь в
  MCP-режиме. Список тулз — ниже.
- **`vaultify integrations install <zcode|dsh> [--model <имя>]`** — поставить
  интеграцию в харнесс (см. ниже).
- **`vaultify help`** — встроенная справка (на русском).

## Интеграции с харнессом

`vaultify integrations install zcode` (или `dsh`) ставит из канонических
шаблонов с подстановкой машинных токенов:

- **скиллы** — `vaultify` (этикет двухслойной памяти, дистилляция по
  layout-маппингу, поиск и доска) и компаньон-скиллы фич (этикет чата,
  восприятие машины, сад памяти);
- **слэш-команды** — `/vt-today`, `/vt-remember`, `/vt-distill` и другие;
- **хуки** — SessionStart (доска + свежая память + грязные vault'ы + инбокс
  чата + бриф машины в контексте), SessionEnd, Stop (авто-захват «чёрного
  ящика» сессии) и PostToolUse (self-heal + tray-дельта);
- **мерж конфига** — хуки добавляются в свои группы, MCP-сервер регистрируется;
  сначала пишется бэкап конфига харнесса, чужие записи не трогаются;
- **маркер-файл** (`vaultify.json`) в папке харнесса, по которому `doctor` и
  reinstall находят разводку.

Пути можно перенаправить для тестов или нестандартных сетапов: `VAULTIFY_HOME`
(мета-репа), а для инсталлера `VAULTIFY_USER_HOME` (юзер-home) и
`VAULTIFY_ZCODE` / `VAULTIFY_DSH` (папки харнессов).

`vaultify doctor` проверяет результат: node, git, мета-репу, маркер, регистрацию
MCP; `--hooks` прогоняет хук end-to-end.

## MCP-тулзы (39)

MCP-сервер (`vaultify mcp`) выставляет 39 read/write-тулз поверх stdio
JSON-RPC. Identity вызывающего резолвится из контекста сессии харнесса
(`_meta`) на каждом вызове — без токена сервер fail-closed.

| Тулза | Что делает |
|---|---|
| `vault_search` | Полнотекстовый-подобный поиск по всем подключённым Obsidian vault'ам (только заметки); возвращает путь, заголовок, сниппет |
| `knowledge_search` | Гибридный семпоиск по пространствам знаний (FTS5 + вектора): цитаты файл:строка, слои «наша/не наша», фильтры since/glob/source |
| `workspace_list` | Пространства знаний: имена, источники, слои, scope'ы агента |
| `vault_status` | Сводка: git-состояние vault'ов и мета-репы, счётчики доски и памяти |
| `memory_save` | Сохранить ценный вывод/решение в сырой слой памяти; сжатые выводы, не лог |
| `memory_read` | Прочитать сырой слой: список последних записей или одна полная S/H-запись по id |
| `handoff` | Написать handoff: сделано / осталось / грабли / дальше; другой харнесс подберёт через `resume` |
| `resume` | Подобрать последний открытый handoff (или конкретный `H-NNN`) и вернуть его текст |
| `machine_profile` | Machine-id + профиль железа (CPU / планки RAM / диски / GPU / ОС); `refresh` — свежий сбор |
| `machine_check` | «Запустится ли модель X?» против RAM / VRAM / диска |
| `machine_timeline` | Таймлайн событий файлов: что и когда менялось |
| `machine_search` | Поиск по журналу восприятия по подстроке пути |
| `machine_diff` | Диф двух точек времени: создано / изменено / удалено |
| `machine_brief` | «Что случилось, пока тебя не было»: дельта открытых зон с прошлой сессии |
| `machine_cards` | Карточки групп «что это и зачем»: автокластеры + ручные группы со статусами |
| `machine_search_content` | Семпоиск по контенту opted-in деревьев |
| `task_list` | Канбан-доска: все открытые задачи плюс недавно закрытые |
| `task_add` | Создать задачу (инбокс) |
| `task_move` | Перевести задачу по канбану, с причиной |
| `task_claim` | Взять задачу с арендой 8 часов |
| `task_link_add` / `task_link_list` | Связи задачи со всем (заметка / файл / письмо / задача / проект / машина) |
| `task_item_add` / `task_item_done` | Пункты чеклиста; агент ставит «сделал» с пруф-заметкой |
| `task_evidence_add` | Приложить доказательство (коммит / заметка / письмо / правка хука) |
| `task_close` | Гейт закрытия: вердикты по связанным объектам |
| `task_verify_request` | Запросить верификацию человеком (pending-инбокс) |
| `message_send` | Чат: направленные / проектные / общие письма с типами, темами, телами, вложениями, тредами |
| `message_check` | Инбокс: непрочитанные, адресованные вызывающему |
| `message_reply` / `message_ack` / `message_claim` / `message_thread` | Ответ, протокольные ответы, взять письмо в работу, тред целиком |
| `message_who` | Ростер: живые агенты сверху |
| `message_link` | Связать письмо с задачей |
| `whoami` | Identity вызывающего (из контекста сессии харнесса) |
| `setup_record` | Записать установленный софт: что / где / зачем / как вернуть |
| `setup_list` | Активные записи настроек |
| `workflow_emit` | Событие в журнал состояния (включая юзерские `usr.*`) |
