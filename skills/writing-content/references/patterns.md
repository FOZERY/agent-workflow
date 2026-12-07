# Patterns of generic AI text

Read this file in the check step of `writing-content`. Groups go from strongest to weakest. One sign from groups 1–2 is enough to rewrite the sentence. A sign marked *weak alone* needs other signs nearby.

Rewrite the sentence around its point. Swapping a flagged word for a synonym keeps the pattern.

## 1. Staging instead of stating

The sentence signals importance and delays the fact.

| Sign | Example | Fix |
| --- | --- | --- |
| "Not X, but Y" when nobody holds X. Also «не просто X, а Y», «дело не в X, а в Y», «меньше про X, больше про Y» | «Harness — это не просто набор инструментов, а новый подход» | State Y: «Harness задаёт, какие инструменты агент использует и как проверяет результат» |
| Staged run-up: an announcement, a colon or a question before the point | «Начну с цифры.», «И вот главное: …», «Почему это важно? Потому что…», «Спойлер: …» | Write the point |
| One-line closer that repeats the paragraph | «Вот и всё.», «Именно в этом суть.» | Delete it, or end on a new fact |
| A saying that sounds deep | «Код пишется для людей, а не для машин» as a paragraph end | Keep only if the text argues it. Otherwise delete |
| Arguing with no one | «Кто-то скажет, что…» with no real opponent | State the claim |
| Dramatic fragments | «Быстро. Надёжно. Просто.» | One full sentence with the fact |

A rewrite can keep the same contrast in another shape: «не только X: Y», «X? Нет, Y», «важнее не X, а Y», «Y, а не X». Check the rewrite for these shapes too.

Keep a contrast when the reader really holds belief X and the correction is the point. Example: «Я не предлагаю удалить документацию. Документировать нужно то, что из кода сложно понять». The speaker prevents a real misreading.

## 2. Rhythm by rule

| Sign | Example | Fix |
| --- | --- | --- |
| Forced triad | «быстро, удобно и надёжно» | Keep the items that are true and matter. Two or four are fine |
| Same sentence length three times in a row | — | Join two related sentences or split a long one |
| Same opening in a row | «Это позволяет… Это даёт… Это значит…» | Name the subject |
| Dash as the universal joiner | «Агент — это инструмент — и он…» | Use a period, comma or colon by meaning |
| Every paragraph ends with a conclusion | — | End on the fact. Conclude once, if at all |
| The same thought twice in a row, often as the last two sentences | «Инструкция объясняет, а проверка гарантирует. Поэтому нужны обе: инструкции объясняют, проверки гарантируют.» | Say it once |
| «То есть», «иными словами» that repeat the same fact | «в каждой пятой задаче, то есть в одной из пяти» | Keep one form |
| A closing question or appeal to the reader | «А вы что думаете?», «Спросите себя…», «Agree?» | End on the point |

## 3. Inflation

| Sign | Example | Fix |
| --- | --- | --- |
| Inflated significance | «ключевой», «фундаментальный», «комплексный», «играет важную роль», «pivotal», «crucial» | Say what it does, or give a number |
| Sales language | «бесшовный», «мощный», «революционный», «seamless», «robust» | The behavior: «без второго входа» |
| Abstract nouns instead of a mechanism | «повышение эффективности взаимодействия» | Who does what: «агент сам запускает тесты» |
| Borrowed authority | «Эксперты считают», «Исследования показывают» | Name the source, or delete |
| Trailing "-ing" or participle phrase that adds nothing | «…добавили кеш, обеспечивая высокую производительность» | End after the fact, or give the number in its own sentence |
| Avoiding "is" | «выступает в роли», «serves as», «stands as» | «это», «is» |
| Stock AI words (*weak alone*; the list changes with each model) | «delve», «tapestry», «landscape», «в современном мире», «не секрет, что», «стоит отметить» | Delete or use the plain word |

## 4. Formatting by rule

| Sign | Fix |
| --- | --- |
| Bold on every item, or bold in a short message | Bold only a label that the reader scans for. None in a short message |
| Each bullet is «**Keyword:** sentence» | Plain sentences, or a list without labels |
| Headings in a short text | Paragraphs |
| Emoji as decoration, Title Case headings in Russian or English | Remove |

## 5. Leftovers from the chat

| Sign | Fix |
| --- | --- |
| «Отличный вопрос!», «Надеюсь, это поможет», «Если нужно, могу…» inside the text | Delete. The content has no chat wrapper |
| «Ниже я опишу…», «В этом разделе…», a heading repeated in the first sentence | Start with the content |
| Text about how it was written: «составлено на основе…», «было добавлено, чтобы заменить…» | Describe the subject. Keep a source credit that the reader can follow |

## 6. Wrong reader

| Sign | Fix |
| --- | --- |
| A reply restates the background that the recipient wrote or knows | Start with the answer or the decision. Keep one fact they lack |
| Explains terms that this audience uses daily | Keep the term without the explanation |
| Primitive wording for an expert audience: the mechanism is gone, only a slogan stays | Restore the mechanism and the terms |

## When not to act

- A quote, a title, a proper name or a text about the phrase itself.
- A greeting, a sign-off or «дайте знать» in a message. People wrote them before chatbots.
- The author's deliberate choice: their sample uses the device, or they can explain it.
- Details that carry the voice: an unusual specific detail, mixed feelings, an aside, a self-correction.

Patterns adapted from blader/humanizer, bdouble/anti-slop and Wikipedia: Signs of AI writing.
