# Patterns of generic AI text

Read this file in the check step of `writing-content`. Groups go from strongest to weakest. One sign from groups 1–2 is enough to rewrite the sentence. A sign marked *weak alone* needs other signs nearby.
For Russian text, also read the Russian forms of these patterns in [ru.md](ru.md#patterns).

Rewrite the sentence around its point. Swapping a flagged word for a synonym keeps the pattern.

## 1. Staging instead of stating

The sentence signals importance and delays the fact.

| Sign | Example | Fix |
| --- | --- | --- |
| "Not X, but Y" when nobody holds X | "Harness isn't just a set of tools, it's a new approach" | State Y: "Harness defines which tools the agent uses and how it checks the result" |
| Staged run-up: an announcement, a colon or a question before the point | "Let me start with a number.", "Here's the thing:", "Why does it matter? Because…" | Write the point |
| One-line closer that repeats the paragraph | "That's it.", "That's the whole point." | Delete it, or end on a new fact |
| A saying that sounds deep | "Code is written for people, not machines" as a paragraph end | Keep only if the text argues it. Otherwise delete |
| Arguing with no one | "Some might say…" with no real opponent | State the claim |
| Dramatic fragments | "Fast. Reliable. Simple." | One full sentence with the fact |

A rewrite can keep the same contrast in another shape: "not only X: Y", "X? No, Y", "it's less about X and more about Y", "Y, not X". Check the rewrite for these shapes too.

Keep a contrast when the reader really holds belief X and the correction is the point. Example: "I'm not suggesting we delete the docs. We should document what the code can't show." The speaker prevents a real misreading.

## 2. Rhythm by rule

| Sign | Example | Fix |
| --- | --- | --- |
| Forced triad | "fast, convenient and reliable" | Keep the items that are true and matter. Two or four are fine |
| Same sentence length three times in a row | — | Join two related sentences or split a long one |
| Same opening in a row | "This allows… This gives… This means…" | Name the subject |
| Dash as the universal joiner | "The agent — a tool — and it…" | Use a period, comma or colon by meaning |
| Every paragraph ends with a conclusion | — | End on the fact. Conclude once, if at all |
| The same thought twice in a row, often as the last two sentences | "Instructions explain, checks guarantee. So we need both: instructions explain and checks guarantee." | Say it once |
| "That is", "in other words" that repeat the same fact | "in every fifth task, that is, one in five" | Keep one form |
| A closing question or appeal to the reader | "Agree?", "Thoughts?", "Ask yourself…" | End on the point |

## 3. Inflation

| Sign | Example | Fix |
| --- | --- | --- |
| Inflated significance | "key", "fundamental", "comprehensive", "plays a crucial role", "pivotal" | Say what it does, or give a number |
| Sales language | "seamless", "powerful", "robust", "revolutionary" | The behavior: "no second login" |
| Abstract nouns instead of a mechanism | "improving the efficiency of interaction" | Who does what: "the agent runs the tests itself" |
| Borrowed authority | "Experts believe", "Studies show" | Name the source, or delete |
| Trailing "-ing" phrase that adds nothing | "…added a cache, ensuring high performance" | End after the fact, or give the number in its own sentence |
| Avoiding "is" | "serves as", "stands as", "acts as" | "is" |
| Stock AI words (*weak alone*; the list changes with each model) | "delve", "tapestry", "landscape", "in today's world", "it's worth noting" | Delete or use the plain word |

## 4. Formatting by rule

| Sign | Fix |
| --- | --- |
| Bold on every item, or bold in a short message | Bold only a label that the reader scans for. None in a short message |
| Each bullet is "**Keyword:** sentence" | Plain sentences, or a list without labels |
| Headings in a short text | Paragraphs |
| Emoji as decoration, Title Case headings | Remove |

## 5. Leftovers from the chat

| Sign | Fix |
| --- | --- |
| "Great question!", "I hope this helps", "Let me know if you want…" inside the text | Delete. The content has no chat wrapper |
| "Below I describe…", "In this section…", a heading repeated in the first sentence | Start with the content |
| Text about how it was written: "compiled from…", "was added to replace…" | Describe the subject. Keep a source credit that the reader can follow |

## 6. Wrong reader

| Sign | Fix |
| --- | --- |
| A reply restates the background that the recipient wrote or knows | Start with the answer or the decision. Keep one fact they lack |
| Explains terms that this audience uses daily | Keep the term without the explanation |
| Primitive wording for an expert audience: the mechanism is gone, only a slogan stays | Restore the mechanism and the terms |

## When not to act

- A quote, a title, a proper name or a text about the phrase itself.
- A greeting, a sign-off or "let me know" in a message. People wrote them before chatbots.
- The author's deliberate choice: their sample uses the device, or they can explain it.
- Details that carry the voice: an unusual specific detail, mixed feelings, an aside, a self-correction.

Patterns adapted from blader/humanizer, bdouble/anti-slop and Wikipedia: Signs of AI writing.
