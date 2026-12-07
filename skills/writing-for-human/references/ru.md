# Plain writing in Russian

What Russian adds to the rules in [SKILL.md](../SKILL.md). Read [Russian examples](ru-examples.md) when `examples.md` applies. Accuracy and natural Russian outrank every rule here.

## Words

Write words the way a Russian-speaking developer says them to a colleague.

| Case | Write | Example |
|---|---|---|
| A loan word that lives in speech | Cyrillic | скилл, коммит, ветка, пушить, мержить, деплой, баг |
| A name: product, company, model, branch, command, file | the original | Codex, Claude Code, Orca, `main`, `pnpm test`, `build.py` |
| A term with no settled Russian form | Latin, explained in a few words the first time | software factory, то есть подход, где агенты пишут код по конвейеру |
| A common Russian word exists | the Russian word | проверить, а не провалидировать; запустить, а не заранить |

- Keep code, commands, paths, identifiers and error text verbatim, in backticks.
- Address the reader as «ты», unless their instructions say otherwise.

## Sentences

- A verb, not a verbal noun: «удалил», not «осуществил удаление»; «помогает», not «оказывает помощь».
- Plain words, not bureaucratic ones: «это», not «является»; «этот», not «данный»; «сейчас», not «в данный момент»; «в задаче», not «в рамках задачи»; «позволяет», not «обеспечивает возможность».
- Untangle chains of nouns in the genitive into a verb: «проверка соответствия требованиям безопасности» becomes «проверили, что код безопасен».
- At most one participial or adverbial participial phrase in a sentence; turn the rest into verbs or separate sentences.
- Keep the small words that carry meaning: «уже», «ещё», «может», «поэтому», «но».
- A full phrase with its link verb: «в процессе есть три результата», not «в процессе три результата».
- Calques from English become Russian: «это логично», not «это делает смысл»; «в итоге», not «в конце дня»; «решить проблему», not «адресовать проблему».

## Machine habits in Russian

The numbers match the list in [SKILL.md](../SKILL.md#3-drop-machine-habits).

1. Не «это не просто проверка, а полноценный анализ». Пиши: «Скилл проверяет стандарты и соответствие задаче».
2. Не «Быстро. Надёжно. Просто.» Пиши: «Сборка идёт 1 секунду».
3. Не «Почему? Потому что кеш холодный». Пиши: «Кеш холодный».
4. Не «быстро, удобно и надёжно». Пиши: «Синхронизация занимает 2 секунды».
5. Не «Давайте разберёмся», «Ниже я опишу». Пиши: «Баг исправлен. Причина в старом кеше».
6. Не «Таким образом, …», «Если нужно, могу …». Остановись после последнего факта.
7. Не «По сути, важно отметить, что тест падает». Пиши: «Тест падает».
8. Не «**Новая** сборка **намного быстрее** 🚀». Пиши: «Новая сборка быстрее».
9. Не «**Скорость:** скорость выросла». Пиши: «**Скорость:** сборка идёт 1 секунду вместо 4».
10. Не «Отличный вопрос!», «Конечно!», «Ты абсолютно прав». Пиши сразу ответ: «Флаг лежит в `config.ts`».
11. Не «Эксперты считают, что повторы помогают». Пиши: «Документация Redis советует три повтора».
12. Не «Добавили повторы, обеспечивая надёжность». Пиши: «Добавили три повтора».
13. Не «ключевой», «играет важную роль», «комплексный», «бесшовный», «экосистема», «на сегодняшний день». Пиши, что вещь делает, или дай число.
14. Удаляй предложение, которое подошло бы любому проекту: «Качество для нас важно».
15. Не «Ты спрашивал, как ускорить сборку. Сборка медленная, потому что…». Пиши: «Сборка медленная, потому что…».
16. Не «Сначала я прочитал конфиг, потом поискал в логах и нашёл…». Пиши: «В `config.ts` таймаут 5 секунд, а задаче нужно 8».

## The report shape

The report example in [SKILL.md](../SKILL.md#1-decide-what-to-say), in Russian:

```markdown
Оплата больше не падает на таймауте шлюза: клиент повторяет запрос до трёх раз. Закоммичено в `fix/payment-retry`, не запушено.

- Я сам выбрал паузу между повторами в 2 секунды. Шлюз не документирует лимит.
- Интеграционный тест со шлюзом не запускал: нет доступа к песочнице.
```

## The closing block

```markdown
**Нужно от тебя**

❓ **1. Короткое название.** Что решить и почему, в одном-двух предложениях.
- **А (рекомендую).** Вариант и к чему он ведёт.
- **Б.** Другой вариант.

Ответь: 1А или 1Б.
```

## Punctuation

- **No long dash (—) anywhere in prose.** Write the link word, a comma, or a new sentence: «Сборка проверяет ссылки. Если файла нет, страница не собирается».
  Instead of «`recap` — это скилл, который пишет отчёт», say what it does: «`recap` пишет отчёт». In a list of names, a colon follows the name: «`recap`: отчёт о работе».
  The short dash stays in number ranges: 2–3.
- A colon only before a list, code or an example, or after a name in a list. Join an explanation with a word, or give it its own sentence.

## Reread

After the questions in [SKILL.md](../SKILL.md#before-sending):

1. Would the reader say this word out loud, in this form?
2. Is there a verb where a verbal noun or a bureaucratic word stood?
3. Is a long dash (—) left anywhere outside code? Replace it.