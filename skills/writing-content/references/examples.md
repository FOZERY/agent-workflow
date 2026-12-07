# Examples

Each example shows an editorial choice and why it works. Do not copy their facts, numbers or personal claims into new text. Learn the move, not the wording.

## Rewrites

| Context | Before | After | Why |
| --- | --- | --- | --- |
| Talk | Harness Engineering обеспечивает комплексный подход к повышению эффективности взаимодействия с AI-агентами. | Harness Engineering позволяет управлять тем, какой контекст получает агент, какими инструментами пользуется и как проверяет результат своей работы. | Names the mechanism instead of a category. |
| Slide thesis | Повышение управляемости процесса разработки. | Агент не может завершить задачу, пока не пройдут тесты, линтеры и проверка типов. | Moves from an abstract benefit to observable behavior. |
| Talk title | От хаоса промптов к управляемой инженерной экосистеме. | Организация процесса разработки с AI-агентами. | Names the subject instead of a slogan with a manufactured contrast. |
| Slide title | Не ООП и не ФП: структуры, методы, интерфейсы | Структуры, методы и интерфейсы в Go | Names the topic without a disputed classification. |
| Slide title | Путь запроса: создание занятия | Обработка запроса на создание занятия | A direct, descriptive title. |
| Slide thesis | Обеспечение возможности подмены источника времени в рамках тестирования | Интерфейс `Clock` позволяет подменять источник времени в тестах | Names the mechanism and its purpose. |
| Slide thesis | Благодаря использованию атомарных операций обеспечивается эффективная обработка конкурентных запросов | Атомарное обновление ставки предотвращает потерю изменений при одновременных запросах | Names the behavior and the consequence. |
| Talk | Harness — это не просто набор инструментов, а фундаментально новый подход к разработке | Harness задаёт условия, в которых агент работает: какие инструменты он использует, какие правила соблюдает и как проверяет результат | Explains the idea instead of announcing its importance. |
| Article | The framework empowers developers to deliver seamless and robust experiences. | The framework renders the initial page on the server and sends HTML to the browser. | Specific behavior instead of promotion. |
| Email | I would like to express my sincere gratitude for your reaching out regarding this exciting opportunity. | Thanks for reaching out. I'd be interested in learning more about the role. | Courteous without ceremony. |
| Recruiter reply | На текущий момент я не рассматриваю возможность смены своего места трудоустройства. | Сейчас не рассматриваю новые предложения, но буду рад оставаться на связи. | Fits the channel and keeps the intent. |
| Caveat | This approach guarantees better performance. | This approach reduces the number of database queries. We have not measured the latency yet. | Keeps mechanism and evidence apart. |

## Keep good wording

Original slide title: «Горутины и каналы». If the slide introduces those concepts, keep it. Do not expand it into «Механизмы обеспечения конкурентного выполнения посредством горутин и каналов».

## Slide and notes

Slide: «Составные внешние ключи не позволяют связать занятие с учеником другого репетитора».

Notes: «Например, у двух репетиторов могут быть свои ученики. База не позволит создать занятие для ученика, который относится к другому репетитору: это проверяет составной внешний ключ».

The slide states the feature. The notes explain it.

## Samples of the author's voice

These are texts in the voice of the kit's author. Use them as a model of tone and composition when the user has not given their own sample.

### Engineering post (EN)

> Retries can make a failing system even less reliable.
>
> If a consumer processes the same event twice, retrying it won't fix the underlying problem. It may just repeat the side effect.
>
> I'd start with idempotency and clear failure handling, then decide which errors deserve a retry. Backoff helps, but only after the operation itself is safe to repeat.

A concrete claim, the mechanism, then an engineering criterion. Confident, without claiming a universal truth.

### Short post (EN)

> "Just add retries" is not a reliability strategy.
>
> First question: what happens if this operation succeeds, but the acknowledgement gets lost?
>
> If the answer is "we process it twice," I'd fix that before touching the retry policy.

One question that exposes the problem, and a short conclusion. The contrast and the question carry content, not drama.

### Technical post (RU)

> Ретраи часто предлагают как универсальное решение для нестабильных интеграций.
>
> Но тут есть нюанс: если операция уже выполнилась, а ответ потерялся, повтор может создать дубль. И проблема будет уже не в доступности сервиса, а в корректности данных.
>
> Поэтому я бы сначала разобрался с идемпотентностью и возможными побочными эффектами, а потом настраивал backoff.

Conversational technical Russian without simplifying the idea. Each paragraph develops the previous one.

### Project announcement (EN)

> Finally wrapped up the first version of my Agent Workflow harness!
>
> I wanted a more structured approach to AI-assisted development without forcing every task through the same pipeline.

Personal motivation right after the news, then a concrete description of the project and its features without marketing promises.

### Recruiter replies

> Hi, thanks for reaching out! My background is in backend engineering and applied AI rather than machine learning. If you have any roles focused on LLMs, RAG or AI agents, I'd be happy to discuss them.

> Здравствуйте! Спасибо за предложение. Сейчас не рассматриваю смену работы, но буду рад оставаться на связи и обсудить другие возможности в будущем.

Name the mismatch politely, do not retell the résumé, leave the door open. Plain text: no bold, headings or lists. Polite, not too friendly.

### Support email (EN)

> Hi,
>
> I've recently started using 1Password and wanted to ask whether you offer a student discount through the GitHub Student Developer Pack. Could you let me know how to apply it to an existing account?
>
> Thanks for your help!

Short context, one concrete question, plain English.

### Slide talking points (RU)

> - Структуры (`struct`) используются для описания данных, методы — для определения их поведения.
> - Вместо классического наследования используется композиция.
> - Интерфейсы реализуются неявно: типу достаточно иметь необходимый набор методов.
> - Соответствие типа интерфейсу проверяется на этапе компиляции.
> - В проекте интерфейс `Clock` позволяет подменять источник времени при тестировании.

From a general property of the language to its use in the project. Technical terms stay.

### Spoken talk (RU)

> Если упрощать, Prompt Engineering — это работа с тем, что мы говорим модели. Context Engineering — с информацией, которую она получает и использует. Но даже если модель знает все правила проекта, она может их нарушить. Например, мы можем десять раз написать, что нельзя использовать any. Можем показать хорошие примеры типизации. А можем ещё и включить правило ESLint, которое обнаружит нарушение и не даст пройти обязательной проверке. Вот это уже другой уровень работы. Harness Engineering включает контекст, но добавляет среду выполнения, инструменты, ограничения и обратную связь.

Start from what the audience knows, then show the difference through one concrete example. Speech allows connecting phrases and looser syntax. This length belongs in speaker notes, not on a slide.

> Похожая проблема с документацией. Комментарии буквально пересказывают код, а при изменении реализации могут остаться прежними. Для агента это ещё один источник информации, который способен противоречить исходникам. Я не предлагаю удалить документацию. Наоборот, документировать нужно то, что из кода сложно понять: почему мы выбрали Redis для сессий, почему отказались от sticky sessions, какие ограничения у этого решения.

Observation, its consequence, then the useful alternative. The contrast is justified: it prevents a real misreading of the speaker's position.

### Project description (RU)

> Разработать интеллектуальную систему поиска мероприятий для платформы продажи билетов. Вместо традиционного поиска по категориям, тегам и фильтрам пользователь общается с AI-ассистентом на естественном языке.
>
> Система должна понимать намерение пользователя, учитывать его интересы, историю бронирований, геолокацию, время суток, сезон, бюджет и другие ограничения. При недостатке информации ассистент задаёт уточняющие вопросы, после чего рекомендует релевантные мероприятия из реального каталога приложения.

The task and the user scenario first, then the requirements, then examples. Open decisions stay open.

## External references

- Dan Luu, [How (some) good corporate engineering blogs are written](https://danluu.com/corp-eng-blogs/): an article built on one observation, checked by talking to people.
- Ham Vocke, [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html): separates concepts and moves from a general model to practical code.
- Julia Evans, [A few reasons why networking is hard](https://jvns.ca/blog/2013/10/31/day-19-i-might-understand-why-networking-is-hard/): a conversational technical explanation through the author's own experiment.
