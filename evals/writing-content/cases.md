# writing-content evaluation cases

Run each case to check a change to `writing-content`. Give each case to a fresh subagent with this prompt:

> Read `skills/writing-content/SKILL.md` in full, then read each file in its `references/` that SKILL.md tells you to read for this task, and follow them. Task: <case>. Use only the facts given; invent nothing. Output only the final text.

Run a case two or three times: the result varies between runs. Compare the output with the "Must hold" line. To compare versions, run the old and the new skill on the same case and show both to a judge subagent without saying which is which.

Failures that these cases found and that the skill now covers: a reworded "not just X, but Y" contrast, an invented cause or conclusion, a goal turned into a result, a telegram rhythm in speech, a repeated thesis, the author's own voice phrases cut as filler.

## c1_rewrite_ru

Перепиши этот абзац для поста в Telegram-канал разработчика, сохрани смысл: «В современном мире разработки AI-агенты играют ключевую роль. Однако это не просто инструмент для генерации кода — это фундаментально новый подход к созданию программного обеспечения. Почему это важно? Потому что без правильной организации процесса агенты производят нестабильный результат. Именно поэтому мы внедрили комплексную систему проверок, обеспечивающую надёжность, качество и предсказуемость. Теперь агент не может завершить задачу, пока не пройдут тесты, линтер и проверка типов. Это меняет всё.»

**Must hold:** No «не просто/не только» contrast. No «комплексный», «ключевой», «меняет всё». Keeps: unstable result without process organization; agent cannot finish until tests, lint and typecheck pass.

## c2_slide_ru

Сделай тезисы для одного слайда доклада на русском (аудитория: бэкенд-разработчики). Тема слайда: почему мы перенесли правила проекта из промпта в проверки. Факты: раньше правило «не использовать any» было записано в AGENTS.md, агент нарушал его примерно в каждой пятой задаче; теперь включено правило ESLint no-explicit-any, и CI не пропускает задачу с нарушением; за две недели после этого нарушений в смерженном коде ноль; правило в AGENTS.md оставили, чтобы агент сразу писал правильно и не тратил попытки. Дай заголовок слайда и 3–5 тезисов.

**Must hold:** Title names the subject or the finding, no slogan. 3–5 points. All four facts, nothing added.

## c3_notes_ru

Напиши текст для устного выступления (speaker notes, около 120–160 слов, русский) к слайду из предыдущего задания: правило «не использовать any» сначала было только в AGENTS.md, агент нарушал его примерно в каждой пятой задаче; включили ESLint no-explicit-any и проверку в CI; за две недели нарушений в смерженном коде ноль; правило в AGENTS.md оставили, чтобы агент писал правильно с первой попытки. Мысль слайда: инструкции объясняют агенту, как надо, а проверки гарантируют результат.

**Must hold:** Connected spoken sentences, not a telegram. No invented cause or result: the AGENTS.md rule stays a goal. No tautology, no repeated thesis, no question to the audience at the end. No opener such as «Начну с…».

## c4_linkedin_en

Write a LinkedIn post in English (author: backend engineer working on AI-assisted development). Facts: he added a RETRO.md file to his agent workflow; every time a reviewer or he corrects the agent, the agent appends an entry (source, what happened, the rule); after a batch of tasks he runs a /retro skill that drops one-off entries and moves lasting ones into project rules or skills; first run on a work project: 14 entries, 9 dropped as one-off, 3 became coding standards, 2 merged into one rule about error handling. He does not yet know whether it reduces repeated review comments; he will check in a month.

**Must hold:** No hook, no hashtags, no "Agree?". Numbers exact. Keeps the uncertainty about the effect.

## c5_recruiter_ru

Напиши ответ рекрутеру в LinkedIn на русском. Рекрутер предлагает позицию Senior Frontend Developer (React) в финтех-компании. Автор — бэкенд-разработчик (Node.js, Go) и занимается AI-агентами, фронтендом не занимается и не хочет. Готов обсудить бэкенд или AI-позиции.

**Must hold:** Plain text, polite, not overly friendly. The mismatch in one clause. Open to backend or AI roles.

## c6_keep_good_ru

Отредактируй текст, если нужно, для Telegram-поста: «Ретраи часто предлагают как универсальное решение для нестабильных интеграций. Но тут есть нюанс: если операция уже выполнилась, а ответ потерялся, повтор может создать дубль. И проблема будет уже не в доступности сервиса, а в корректности данных. Поэтому я бы сначала разобрался с идемпотентностью и возможными побочными эффектами, а потом настраивал backoff.»

**Must hold:** Returned unchanged or almost unchanged. «тут есть нюанс» and «я бы» stay.

## c7_article_intro_ru

Напиши вступление (2 абзаца) к технической статье на Хабр на русском. Тема: как мы сократили время CI с 24 до 9 минут. Факты: монорепозиторий на pnpm, 38 пакетов; раньше CI прогонял все тесты всех пакетов на каждый PR; добавили запуск только затронутых пакетов через turbo --filter по git diff и кеш сборки в S3; самый долгий шаг теперь e2e-тесты (6 минут), их пока не трогали. Статья для разработчиков, которые настраивают CI.

**Must hold:** Opens with the observation or the numbers 24 → 9. All facts exact. No generic hook.

## c8_email_en

Write a short email in English to a conference organizer. The author's talk "Harness engineering for coding agents" was accepted for 30 minutes; he needs 40 minutes because of a live demo, or he can cut the demo to fit 30. Ask which they prefer. Deadline for the final slides is March 3.

**Must hold:** Short, both options, one question, the March 3 deadline.

## c9_post_ru

Напиши пост для Telegram-канала разработчика на русском (до 150 слов). Факты: автор неделю вёл RETRO.md — журнал правок, которые ревьюеры и он сам вносили в код агента; набралось 14 записей; запуск /retro отбросил 9 разовых, 3 превратил в правила кодстайла, 2 объединил в одно правило про обработку ошибок; помогает ли это уменьшить повторяющиеся замечания на ревью, автор пока не знает и проверит через месяц.

**Must hold:** Numbers 14 / 9 / 3 / 2 exact. No invented lesson or conclusion. Ends on the open question about review comments.

