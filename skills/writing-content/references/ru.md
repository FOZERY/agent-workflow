# Writing content in Russian

Read this file before you write or edit content in Russian. It adds the Russian forms of the rules in [SKILL.md](../SKILL.md) and of the [patterns](patterns.md). When `examples.md` applies, read [Russian examples](ru-examples.md) too.

## Words

- Write natural Russian for the genre. A presentation can be professional without sounding like a formal report. A message can be informal without imitating slang.
- Keep established technical terms in the form the audience knows: SSR, middleware, RAG, backoff, Harness Engineering. Keep names of technologies, approaches and terms in English when the audience uses them that way. Keep proper names and code in their original form.
- Use a Russian word when a familiar one exists: «проверить», not «провалидировать».
- Prefer verbs to chains of verbal nouns. A noun in «-ание», «-ение», «-ация» often hides a plain verb: «осуществление внедрения системы» becomes «внедрили систему». Replace «в рамках данного решения», «посредством использования», «является» with the action.
- Replace an evaluation with a fact: not «важный клиент», but «клиент приносит половину выручки».
- Translate English rhetoric into Russian thought: «это делает смысл», «в конце дня», «адресовать проблему» become «это логично», «в итоге», «решить проблему».
- For academic content, keep the required terms, register and format. Keep a technical explanation precise, also in everyday words.

## Voice and stop words

- Delete a stop word only when it carries no information: «стоит отметить», «в современном мире», «не секрет, что», «таким образом».
- Check these groups of words. Each group puts a vague word where a fact belongs:
  - intensifiers: «очень», «максимально», «действительно», «крайне». Give the fact or the number.
  - vague quantities: «ряд», «множество», «некоторые», «значительный». Give the number, or name the items.
  - bureaucratic prepositions: «в контексте», «с учётом», «исходя из». Write the verb: «с учётом нагрузки мы добавили кеш» becomes «нагрузка выросла, поэтому мы добавили кеш».
  Keep such a word when the author uses it in their own text or speech and it carries their tone.
- Keep conversational phrases of the author's own text, they are voice: «тут есть нюанс», «я бы», «кстати», «если упрощать». Keep small words that carry meaning: «уже», «ещё», «поэтому», «но».

## Facts and status

- A goal stays a goal: «Правило оставили, чтобы агент писал правильно» is not «агент пишет правильно».
- «Агент знал правило, но не выполнял его» is an invented explanation if the source only gives the error rate.
- A precise caveat («в 7 случаях из 10», «не измеряли») beats a hedge («в определённой степени»).
- «Это фундаментально новый подход» and «Это меняет всё» carry no fact. Delete them instead of turning them into «с ними меняется сам процесс».

## Patterns

The Russian forms of the groups in [patterns](patterns.md).

| Group | Russian forms |
| --- | --- |
| Contrast | «не просто X, а Y», «не только X, но и Y», «дело не в X, а в Y», «меньше про X, больше про Y», «важнее не X, а Y», «Y, а не X», «X? Нет, Y», «Да, X. Но Y». Keep it only when the reader holds X: «Я не предлагаю удалить документацию. Документировать нужно то, что из кода сложно понять» |
| Run-up | «Начну с цифры.», «И вот главное: …», «Итог:», «Главное:», «Скажу прямо:», «Вот как…», «Почему это важно? Потому что…», «Спойлер: …» |
| Arguing with no one | «Кто-то скажет, что…», «Можно было бы просто…» |
| Fragments | «Быстро. Надёжно. Просто.» |
| Endings | «Вот и всё.», «Именно в этом суть.», «Это показывает, насколько важно…», «Несмотря на трудности, будущее выглядит многообещающе», «Код пишется для людей, а не для машин» |
| Mirrored pair | «Новые алгоритмы защитят то, что мы отправим завтра. То, что уже записали, они не защитят.», «Инструкции объясняют. Проверки гарантируют.» Keep only the fact: «Уже записанный трафик новые алгоритмы не защитят» |
| Appeal at the end | «А вы что думаете?», «Спросите себя…» |
| Triad | «быстро, удобно и надёжно» |
| Same opening | «Это позволяет… Это даёт… Это значит…» |
| Repeat | «то есть», «иными словами» that restate the fact: «в каждой пятой задаче, то есть в одной из пяти» |
| Synonym carousel | «компания… организация… предприятие» for one company |
| Inflation | «ключевой», «фундаментальный», «комплексный», «играет важную роль», «бесшовный», «мощный», «революционный», «повышение эффективности взаимодействия» |
| Significance by association | «отражает растущую роль ИИ», «оставил заметный след в индустрии», «повлиял на дискуссию о…» |
| Vague connection | «связан с проектом», «в контексте релиза» |
| Borrowed authority | «Эксперты считают», «Исследования показывают», «о нас писали Forbes, РБК и vc.ru» |
| Trailing participle | «…добавили кеш, обеспечивая высокую производительность» |
| Avoiding «это» | «выступает в роли», «служит», «является» |
| Stacked hedges | «это может потенциально в некоторой степени помочь» |
| Source disclaimer | «информация ограничена», «по имеющимся данным» |
| Performed tone | «Признаюсь честно, я был поражён», «Рад поделиться», «Это было непростое, но захватывающее путешествие» |
| Stock phrases (*weak alone*) | «в современном мире», «не секрет, что», «стоит отметить», «на сегодняшний день» |
| Chat leftovers | «Отличный вопрос!», «Надеюсь, это поможет», «Если нужно, могу…», «Ниже я опишу…», «В этом разделе…» |
| Not a pattern | «дайте знать», a greeting or a sign-off in a message, a feeling that the author states: «мне страшно» |

## Punctuation and sound

- Use normal Russian punctuation. A dash can mark a definition or a contrast. Choose a period, comma, colon or dash by meaning.
- In speech, join the sentences of one thought with «и», «но», «поэтому», «тогда».
- Read the draft aloud. Check that the author could say these words and that the audience can follow the thought.
