# Editing examples

These examples illustrate editorial choices. They are not factual sources or templates for mandatory wording.

| Context | Before | After | Why |
| --- | --- | --- | --- |
| Technical slide title | Не ООП и не ФП: структуры, методы, интерфейсы | Структуры, методы и интерфейсы в Go | Names the subject without a disputed classification. |
| Technical slide title | Путь запроса: создание занятия | Обработка запроса на создание занятия | Uses a direct, descriptive title. |
| Slide thesis | Обеспечение возможности подмены источника времени в рамках тестирования | Интерфейс Clock позволяет подменять источник времени в тестах | Names the mechanism and its purpose. |
| Slide thesis | Классов нет: данные лежат в struct, поведение в методах | Структуры описывают данные, методы определяют их поведение | Keeps the technical meaning without unnecessary colloquial wording. |
| Slide thesis | Благодаря использованию атомарных операций обеспечивается эффективная обработка конкурентных запросов | Атомарное обновление ставки предотвращает потерю изменений при одновременных запросах | Names the behavior and consequence. |
| Talk | Harness — это не просто набор инструментов, а фундаментально новый подход к разработке | Harness задаёт условия, в которых агент работает: какие инструменты он использует, какие правила соблюдает и как проверяет результат | Explains the idea rather than announcing its importance. |
| Technical article | The framework empowers developers to deliver seamless and robust experiences. | The framework renders the initial page on the server and sends HTML to the browser. | Replaces promotional language with specific behavior. |
| Email | I would like to express my sincere gratitude for your reaching out regarding this exciting opportunity. | Thanks for reaching out. I'd be interested in learning more about the role. | Preserves a courteous professional tone. |
| Recruiter reply | На текущий момент я не рассматриваю возможность смены своего места трудоустройства. | Сейчас не рассматриваю новые предложения, но буду рад оставаться на связи. | Fits the channel and preserves intent. |
| Caveat | This approach guarantees better performance. | This approach reduces the number of database queries. We have not measured the latency yet. | Preserves the distinction between mechanism and evidence. |

## Keep good wording

Original: «Горутины и каналы».

If the slide introduces those concepts, keep the title. Do not expand it into «Механизмы обеспечения конкурентного выполнения посредством горутин и каналов».

## Match the format

For a slide: «Составные внешние ключи не позволяют связать занятие с учеником другого репетитора».

For speaker notes: «Например, у двух репетиторов могут быть свои ученики. База не позволит создать занятие для ученика, который относится к другому репетитору: это проверяет составной внешний ключ».

The slide states the feature. The notes explain it.
