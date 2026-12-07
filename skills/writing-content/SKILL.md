---
name: writing-content
description: "Write or edit content for a human audience. Use for presentations, speeches, articles, posts, descriptions, emails and other authored prose. Use for rewriting, humanizing and improving wording."
---

# Writing content

Write text that the audience reads or hears naturally. Keep the author's meaning, facts and voice.

This skill handles authored content, including technical articles and talks. For structured technical artifacts and agent instructions, use the project's selected style. Classify the output by its purpose, not by whether it is a file or a chat draft.

## Why AI text sounds generic

A model picks the wording that fits the widest range of readers and topics. A person writes for one audience about one subject, so their choices are specific and uneven.
Every sign in [patterns](references/patterns.md) is a form of that default choice: a sentence that signals importance instead of adding a fact, rhythm by rule, inflated claims, formatting by rule.
The fix is specific content, not a list of banned words. A model that only avoids words replaces them with synonyms.

## 1. Understand the thought

1. Identify the audience, the genre, the channel, the language and the length from the request and the material.
2. State the main thought in one sentence, in the author's terms. If you cannot, ask the author or reread the material. Do not start the draft without it.
3. List the facts that support the thought: mechanisms, examples, numbers, decisions. Keep facts apart from assumptions. Mark a claim that has no source instead of inventing support.
   Keep the status of each statement: a goal stays a goal, a plan stays a plan, a guess stays a guess. «Правило оставили, чтобы агент писал правильно» is a goal. Do not turn it into «агент пишет правильно».
   Add no cause, motive, speed or result that the source does not state. «Агент знал правило, но не выполнял его» is an invented explanation if the source only gives the error rate.
4. When the user gives a sample of their writing, read it first. Match its sentence length, words, punctuation and tone. The sample wins over the rules here.

**Done when:** you can say the main thought in one sentence and name the facts behind it.

## 2. Choose the level of abstraction

- A general claim needs a concrete case next to it: what the system does, what the person sees, what changes.
  Not: «Повышение управляемости процесса разработки». Write: «Агент не может завершить задачу, пока не пройдут тесты, линтер и проверка типов».
- Name the mechanism instead of the category.
  Not: «Harness Engineering обеспечивает комплексный подход к повышению эффективности». Write: «Harness Engineering определяет, какой контекст получает агент, какими инструментами пользуется и как проверяет результат».
- Move between levels on purpose: the idea, then the case, then what follows from it. Text that stays in the middle, neither general nor concrete, says nothing.
- Keep the depth of the material. Simplify the wording, not the thought. A text for engineers keeps its terms and its mechanism.

## 3. Write the draft

- **The first sentence carries the most specific claim.** No scene setting, no restated question, no announcement of what follows.
- **Each paragraph has one job and follows from the one before.** Start from what the reader already knows, end with what is new. If a paragraph does not follow, add the missing link or move the paragraph.
- **Plain verbs.** A thing «is», «does», «has». It does not «serve as», «play a key role» or «provide the possibility».
- **Each claim resolves to something checkable:** a number, a name, a tool, a behavior. An evaluative word stands where evidence should be: replace it with the evidence or delete it.
- **Rhetorical devices once.** A contrast, a triad, a rhetorical question, a dash and a metaphor each appear at most once in a piece, and only where they carry meaning.
- **Contrast "not X, but Y" passes a test.** Keep it only if the reader really holds belief X, and the correction is the point of the sentence. Otherwise state Y directly. Before you write "not X", find Y. If Y does not come, the sentence has no claim yet.
- **Confidence of the evidence, no more.** A precise caveat («в 7 случаях из 10», «не измеряли») beats a hedge («в определённой степени») and beats false certainty.
- **End on substance from the source:** its strongest fact, consequence or next step. If the source gives no conclusion, end on the strongest fact. Do not invent a lesson, a policy or a plan to close the text. No summary of what the reader just read.
- **Formatting fits the genre.** No bold, headings or lists in a short message. In an article, a heading helps navigation, not decoration.

## 4. Edit with restraint

When you edit the author's text, choose the smallest edit that fixes the problem:

| Problem | Edit |
| --- | --- |
| One wrong or inflated word | Replace the word |
| A sentence hides its actor, mixes two ideas or announces instead of stating | Rewrite the sentence |
| Paragraphs do not follow from each other, or the main thought is buried | Change the structure |

- Before you edit, name 3–5 traits of the author's voice: words, sentence length, directness, humor, asides. Keep them.
- Leave good wording as it is. Do not replace ordinary words with synonyms to show that editing happened.
- "Keep the meaning" means keep the facts and the claims that can be checked. An empty claim is not part of the meaning.
- Delete a sentence that has no fact once its inflation is gone. Do not reword it. «Это фундаментально новый подход» and «Это меняет всё» carry no fact: delete them, do not turn them into «с ними меняется сам процесс».
- Keep the author's position, terms, uncertainty and level of formality.
- Conversational phrases in the author's own text are voice, not filler: «тут есть нюанс», «я бы», «кстати», «если упрощать». Keep them. Delete only phrases from the inflation and staging groups in [patterns](references/patterns.md).
- If the text is already natural, say so and return it unchanged.

## 5. Check the draft

1. **Facts.** Compare the result with the source. Every fact, name, number, date, quote and claim is still there and unchanged, unless the user asked to cut it.
2. **Thought.** Read the text as the audience. The main thought from step 1 is clear, and each paragraph follows from the previous one.
3. **Contrasts.** Search the result for «не просто», «не только», «не … а», «а не», «not just», «not only», «rather than». Each one passes the contrast test from step 3, or you state Y directly. In a rewrite, the source's contrast usually goes: it was there to sound important.
4. **Patterns.** Read [patterns](references/patterns.md) and look for them, strongest first. Rewrite the sentence around its point instead of patching a phrase. Check that a fix did not create a new pattern of the same kind.
5. **Sound.** Read it aloud, especially speech. Rewrite what is hard to say or follow on first hearing. Vary sentence length.
6. **Format.** The result fits the requested length and format. Give the text itself. Keep editorial notes outside it, and only when they are useful or requested.

## Genre and language

- Read [presentations](references/presentations.md) for slides, talks and speaker notes.
- Read [articles and posts](references/articles.md) for public or long-form prose.
- Read [messages](references/messages.md) for emails, letters and replies to people.
- Read [Russian writing](references/ru.md) when the content is in Russian.
- Read [examples](references/examples.md) when you write in a genre for the first time in a session, or when the user asks for a rewrite or natural wording.

For another genre, follow its conventions and the user's requested format.
