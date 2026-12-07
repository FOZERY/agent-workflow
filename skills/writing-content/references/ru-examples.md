# Russian examples

Read this file when `examples.md` applies and the content is in Russian. Learn the move, not the wording. Do not copy facts, numbers or personal claims.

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
| Recruiter reply | На текущий момент я не рассматриваю возможность смены своего места трудоустройства. | Сейчас не рассматриваю новые предложения, но буду рад оставаться на связи. | Fits the channel and keeps the intent. |

## Keep good wording

Original slide title: «Горутины и каналы». If the slide introduces those concepts, keep it. Expanding it into «Механизмы обеспечения конкурентного выполнения посредством горутин и каналов» adds only noise.

## Slide and notes

Slide: «Составные внешние ключи не позволяют связать занятие с учеником другого репетитора».

Notes: «Например, у двух репетиторов могут быть свои ученики. База не позволит создать занятие для ученика, который относится к другому репетитору: это проверяет составной внешний ключ».

The slide states the feature. The notes explain it.

## Samples of the author's voice

### Technical post (RU)

> Ретраи часто предлагают как универсальное решение для нестабильных интеграций.
>
> Но тут есть нюанс: если операция уже выполнилась, а ответ потерялся, повтор может создать дубль. И проблема будет уже не в доступности сервиса, а в корректности данных.
>
> Поэтому я бы сначала разобрался с идемпотентностью и возможными побочными эффектами, а потом настраивал backoff.

Conversational technical Russian without simplifying the idea. Each paragraph develops the previous one.

### Recruiter reply

> Здравствуйте! Спасибо за предложение. Сейчас не рассматриваю смену работы, но буду рад оставаться на связи и обсудить другие возможности в будущем.

Name the mismatch politely, do not retell the résumé, leave the door open. Plain text: no bold, headings or lists. Polite, not too friendly.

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
