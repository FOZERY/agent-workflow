# Patterns of generic AI text

Read this file in the check step of `writing-content`. For Russian text, also read the Russian forms in [ru.md](ru.md#patterns).

Each group describes one habit of a model, not a list of banned words. A model that only avoids words replaces them with synonyms. Find the habit, then rewrite the sentence around its point.

## How to judge

- One sign alone proves little. Act on a cluster: two or more signs in one paragraph, or one sign from groups 1–2. A sign from group 8 is enough alone.
- A sign marked *weak alone* needs other signs nearby.
- A fix must not create a new sign of the same group. A contrast rewritten as "Y, not X" is still a contrast. A closer rewritten as a softer closer is still a closer.
- After the fixes, read the text again as the author. If it lost the author's words, asides or doubts, put them back. Text with no signs that sounds like nobody is also a failure.

## 1. Staging instead of stating

The sentence builds suspense or importance and delays the fact.

| Sign | Example | Fix |
| --- | --- | --- |
| Contrast with a belief that nobody holds, in any shape: "not X, but Y", "not only X: Y", "X? No, Y", "less about X, more about Y", "Y, not X", "Sure, X. But Y." | "Harness isn't just a set of tools, it's a new approach" | State Y: "Harness defines which tools the agent uses and how it checks the result" |
| Run-up: an announcement, a label with a colon or a question before the point | "Here's the thing:", "The result:", "Honestly?", "Why does it matter? Because…" | Write the point |
| Arguing with no one, or a fake alternative | "Some might say…", "A tempting approach would be…" | State the claim |
| Dramatic fragments | "Fast. Reliable. Simple." | One full sentence with the fact |

Keep a contrast when the reader really holds belief X and the correction is the point. Example: "I'm not suggesting we delete the docs. We should document what the code can't show." The speaker prevents a real misreading.

## 2. Endings that comment instead of adding a fact

The last sentence of a paragraph or a text evaluates, repeats or sums up what the reader just read.

| Sign | Example | Fix |
| --- | --- | --- |
| A closer that repeats the paragraph | "That's it.", "That's the whole point." | Delete it |
| A moral or a saying | "This shows the importance of testing.", "Code is written for people, not machines" | Delete it, unless the text argues it |
| A mirrored pair: two parallel sentences with opposite outcomes | "New algorithms protect what we send tomorrow. They don't protect what was already recorded." | Remove the parallel half. If the pair holds a fact, keep the fact in one plain sentence: "The new runner does not speed up old artifacts." Do this also when you edit the author's text: the shape is the problem, not the fact |
| An outlook with no fact | "Despite these challenges, the future looks bright." | Name the real problem and its status, or delete it |
| A conclusion after every paragraph | — | End the paragraph on its fact. Conclude once, if at all |
| The same thought twice in a row | "Instructions explain, checks guarantee. So we need both: instructions explain and checks guarantee." | Say it once |
| A question or an appeal to the reader | "Agree?", "Ask yourself…" | End on the point. Ask only a question that the author wants answered and that fits only this text |

## 3. Rhythm by rule

| Sign | Example | Fix |
| --- | --- | --- |
| Forced triad | "fast, convenient and reliable" | Keep the items that are true and matter. Two or four are fine |
| Uniform length: three sentences or paragraphs of one length in a row | — | Join two related sentences or split a long one |
| Same opening in a row | "This allows… This gives… This means…" | Name the subject |
| Dash as the universal joiner | "The agent — a tool — and it…" | Use a period, comma or colon by meaning |
| A repeat with "that is" or "in other words" | "in every fifth task, that is, one in five" | Keep one form |
| A new synonym for the same thing in each sentence | "The company… The organization… The firm…" | Repeat the name |

## 4. Inflation

| Sign | Example | Fix |
| --- | --- | --- |
| Inflated significance | "key", "fundamental", "plays a crucial role" | Say what it does, or give a number |
| Significance by association: the subject tied to a bigger trend | "reflects the growing influence of AI", "shaped the discussion about privacy" | Give one checkable consequence, or delete |
| Sales language | "seamless", "powerful", "revolutionary" | The behavior: "no second login" |
| Abstract nouns instead of a mechanism | "improving the efficiency of interaction" | Who does what: "the agent runs the tests itself" |
| A vague connection | "associated with the project", "in connection with the release" | Name the relation: "led the project" |
| Borrowed authority or a prestige list | "Experts believe", "featured in Wired, Forbes and TechCrunch" | Name one source and what it says, or delete |
| A trailing "-ing" phrase that adds nothing | "…added a cache, ensuring high performance" | End after the fact, or give the number in its own sentence |
| Avoiding "is" | "serves as", "stands as" | "is" |
| Stock AI words (*weak alone*; the list changes with each model) | "delve", "tapestry", "landscape", "in today's world" | Delete or use the plain word. Count density: one word proves nothing |

## 5. Hedging

| Sign | Example | Fix |
| --- | --- | --- |
| Stacked hedges | "This could potentially help to some extent" | One hedge, or a precise caveat: "helped in 7 cases out of 10" |
| A disclaimer about sources | "Details are limited", "based on available information" | Name the missing fact, or delete |
| A passive with no actor (*weak alone*) | "It was decided to roll back" | Name the actor: "The team rolled back" |

## 6. Performed tone

| Sign | Example | Fix |
| --- | --- | --- |
| An emotion or a confession that the author did not state | "Confession: I was blown away", "Honestly, this hit me hard" | Keep only the feelings that the author states. Give them in the author's words |
| Forced positivity | "an exciting journey", "I'm thrilled to share" | State the news |
| An invented scene or anecdote | "Last week a junior asked me…" | Make the point without it |

## 7. Formatting by rule

| Sign | Fix |
| --- | --- |
| Bold on every item, or bold in a short message | Bold only a label that the reader scans for. None in a short message |
| Each bullet is "**Keyword:** sentence" | Plain sentences, or a list without labels |
| Headings in a short text, or a heading that repeats the title | Paragraphs |
| Decoration: emoji, arrows, horizontal rules, Title Case headings | Remove |
| Leftover markup: `**`, `###`, citation tags, tracking parameters in links | Remove |

## 8. Leftovers from the chat

| Sign | Fix |
| --- | --- |
| "Great question!", "I hope this helps", "Let me know if you want…" inside the text | Delete. The content has no chat wrapper |
| "Below I describe…", "In this section…", a heading repeated in the first sentence | Start with the content |
| Text about how it was written: "compiled from…", "I reviewed each source…" | Describe the subject. Keep a source credit that the reader can follow |

## 9. Wrong reader

| Sign | Fix |
| --- | --- |
| A reply restates the background that the recipient wrote or knows | Start with the answer or the decision. Keep one fact they lack |
| Explains terms that this audience uses daily | Keep the term without the explanation |
| Primitive wording or an analogy for an expert audience: the mechanism is gone | Restore the mechanism and the terms |

## When not to act

- A quote, a title, a proper name or a text about the phrase itself.
- A greeting, a sign-off or "let me know" in a message. People wrote them before chatbots.
- The author's deliberate choice: their sample uses the device, or they can explain it.
- Details that carry the voice: an unusual specific detail, mixed feelings, an aside, a self-correction, a feeling that the author states.
- Signs that do not indicate AI text: correct grammar, a formal register, a single dash, a single transition word.

Ideas adapted from blader/humanizer, bdouble/anti-slop and Wikipedia: Signs of AI writing.