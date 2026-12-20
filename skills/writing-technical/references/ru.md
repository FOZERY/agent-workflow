# Russian artifacts

Read this file before you write or edit an artifact in Russian. It adapts the principles of [SKILL.md](../SKILL.md) to Russian. The rules of `SKILL.md` still apply. Where Russian grammar differs, this file wins.

## Words

- **Loan words.** Write a loan word that developers say aloud in Cyrillic: коммит, ветка, деплой, ревью. Keep a name in its original form: Codex, `main`, `pnpm test`, `AGENTS.md`.
- **Plain words.** Use the common Russian word, not the bureaucratic one: «это», not «является»; «этот», not «данный»; «сейчас», not «в данный момент»; «в задаче», not «в рамках задачи»; «позволяет», not «обеспечивает возможность».
- **Verbs, not verbal nouns.** «Удалить ветку», not «осуществить удаление ветки». «Проверка выполняется» becomes «агент проверяет».
- **One term.** Pick one Russian word for one concept and keep it: if you wrote «воркер», do not switch to «исполнитель» or «агент-исполнитель».
- **No calques from English.** «Это логично», not «это делает смысл»; «решить проблему», not «адресовать проблему»; «в итоге», not «в конце дня».

## Sentences

- **Address.** Keep one form in the whole artifact. Unless the project sets «ты» or «вы», write neutral steps in the infinitive: «Открыть страницу», «Запустить тесты».
- **Instructions.** Put one action in each step. Write steps in the infinitive («Запустить тесты») by default. Use the imperative only when the document addresses an agent, or when the project sets «ты» or «вы». Rewrite passive steps («Тесты запускаются») with an infinitive or an active verb.
- **Length.** Keep the limits of `SKILL.md` as an upper bound: 20 words for a step, 25 for a description. A Russian sentence near the limit is usually too long. Split it.
- **Actor.** Name who acts: «оркестратор отправляет бриф», not «бриф отправляется». Use «-ся» passive only when the actor is unknown.
- **Participles.** Use at most one participial or adverbial participial phrase per sentence. Turn the rest into verbs or separate sentences.
- **Genitive chains.** Break a chain of more than three nouns: «проверка соответствия кода требованиям безопасности» becomes «проверка того, что код выполняет требования безопасности».
- **Small words.** Keep «уже», «ещё», «может», «поэтому», «но». They carry meaning.
- **«Только» and «не».** Put them next to the word that they change: «воркер запускает тесты только после ревью», not «только воркер запускает тесты после ревью» when you mean the time.
- **«Это» and «который».** Each must point to one obvious noun. If «это» points to a whole sentence, name the thing instead.
- **«И» and «или».** If both are in one sentence, show what each joins, or split the sentence.

## Punctuation

- **No long dash (—).** Use a verb, a comma or a new sentence: «`recap` пишет отчёт», not «`recap` — это скилл для отчёта». Keep the short dash in number ranges: 2–3.
- **Colon.** Use it only before a list, code or an example, or after a name in a list. Join an explanation with a word, or give it its own sentence.
- **No semicolons in prose, no slashes, no «(-и)».** Write two sentences, «и» or «или», and the plural.
- **Quotes.** Use «ёлочки» in prose. Keep code, commands and paths in backticks.

## Machine text to cut

These patterns make Russian text read as machine output. Delete them or replace them with the fact from the source. The facts in the right column are examples. If the source has no fact, delete the sentence.

| Instead of | Write |
| --- | --- |
| Давайте разберёмся, как работает ревью. | Ревью запускает два субагента. |
| Важно отметить, что тесты нужно запускать после каждой правки. | Тесты нужно запускать после каждой правки. |
| Скилл играет ключевую роль в обеспечении качества. | Скилл проверяет код по правилам проекта. |
| Это не просто проверка, а полноценный анализ. | Скилл проверяет стандарты и соответствие задаче. |
| Быстро, надёжно и удобно. | Сборка идёт 1 секунду. |
| Таким образом, мы получаем стабильный процесс. | (Delete. Stop after the last fact.) |
| Данный скилл позволяет осуществлять упрощение кода. | Скилл упрощает код. |
| В рамках задачи была выполнена проверка кода. | В задаче проверили код. |

## Examples

| Instead of | Write | What changed |
| --- | --- | --- |
| Необходимо запустить тестовую команду. | Запустить `pnpm test`. | Infinitive and the real command. |
| После проверки конфигурации перезапустить сервис и проверить ответ. | 1. Проверить конфигурацию.<br>2. Перезапустить сервис.<br>3. Проверить ответ. | Three actions become three steps. |
| Удалить бэкап, если проверка восстановления прошла. | Если проверка восстановления прошла, удалить бэкап. | The condition comes first. |
| Воркер только запускает тесты после ревью. | Воркер запускает тесты только после ревью. | «Только» limits the time. |
| Оркестратор отправляет бриф воркеру. Это может не сработать. | Оркестратор отправляет бриф воркеру. Отправка может не сработать. | The subject names the thing that fails. |
| Закоммитить/запушить файл(ы). | Закоммитить файлы. Потом запушить их. | Two actions, two sentences, the plural. |
| Обработка ошибок валидации конфигурации осуществляется сервисом. | Если конфигурация неверна, сервис показывает ошибку. | Condition and verb replace the noun chain. |
| Миграция была выполнена на `abc123`, хотя проверка числа строк не проводилась. | Миграция прошла на `abc123`. Число строк не проверяли. | Event and gap get separate sentences. |

## Reread

After the checks of `SKILL.md`:

1. Is there a verbal noun or a bureaucratic word where a verb fits?
2. Is there a long dash anywhere outside code?
3. Does each step use one consistent verb form (infinitive by default, or the agreed form of address)?
4. Would a Russian-speaking developer say this word aloud?
