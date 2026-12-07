# Examples

Each example shows an editorial choice and why it works. Learn the move, not the wording: do not copy facts, numbers or personal claims into new text.
For Russian content, also read [Russian examples](ru-examples.md).

## Rewrites

| Context | Before | After | Why |
| --- | --- | --- | --- |
| Talk | Harness Engineering provides a comprehensive approach to improving the efficiency of working with AI agents. | Harness Engineering controls what context the agent gets, which tools it uses and how it checks its own result. | Names the mechanism instead of a category. |
| Slide point | Better control over the development process. | The agent cannot finish a task until tests, lint and type checks pass. | Moves from an abstract benefit to observable behavior. |
| Talk title | From prompt chaos to a governed engineering ecosystem. | Organizing development with AI agents. | Names the subject instead of a slogan with a manufactured contrast. |
| Slide title | Not OOP, not FP: structs, methods, interfaces | Structs, methods and interfaces in Go | Names the topic without a disputed classification. |
| Slide point | Enabling the substitution of the time source within testing | The `Clock` interface lets tests replace the time source | Names the mechanism and its purpose. |
| Talk | Harness isn't just a set of tools, it's a fundamentally new approach to development. | Harness sets the conditions the agent works in: which tools it uses, which rules it follows and how it checks the result. | Explains the idea instead of announcing its importance. |
| Article | The framework empowers developers to deliver seamless and robust experiences. | The framework renders the initial page on the server and sends HTML to the browser. | Specific behavior instead of promotion. |
| Email | I would like to express my sincere gratitude for your reaching out regarding this exciting opportunity. | Thanks for reaching out. I'd be interested in learning more about the role. | Courteous without ceremony. |
| Caveat | This approach guarantees better performance. | This approach reduces the number of database queries. We have not measured the latency yet. | Keeps mechanism and evidence apart. |

## Keep good wording

Original slide title: "Goroutines and channels". If the slide introduces those concepts, keep it. Expanding it into "Mechanisms for concurrent execution by means of goroutines and channels" adds only noise.

## Slide and notes

Slide: "Composite foreign keys prevent linking a lesson to another tutor's student."

Notes: "Say two tutors each have their own students. The database won't let you create a lesson for a student who belongs to a different tutor. The composite foreign key enforces that."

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

### Project announcement (EN)

> Finally wrapped up the first version of my Agent Workflow harness!
>
> I wanted a more structured approach to AI-assisted development without forcing every task through the same pipeline.

Personal motivation right after the news, then a concrete description of the project and its features without marketing promises.

### Recruiter reply (EN)

> Hi, thanks for reaching out! My background is in backend engineering and applied AI rather than machine learning. If you have any roles focused on LLMs, RAG or AI agents, I'd be happy to discuss them.

Name the mismatch politely, skip the résumé, leave the door open. Plain text: no bold, headings or lists. Polite, not too friendly.

### Support email (EN)

> Hi,
>
> I've recently started using 1Password and wanted to ask whether you offer a student discount through the GitHub Student Developer Pack. Could you let me know how to apply it to an existing account?
>
> Thanks for your help!

Short context, one concrete question, plain English.

## External references

- Dan Luu, [How (some) good corporate engineering blogs are written](https://danluu.com/corp-eng-blogs/): an article built on one observation, checked by talking to people.
- Ham Vocke, [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html): separates concepts and moves from a general model to practical code.
- Julia Evans, [A few reasons why networking is hard](https://jvns.ca/blog/2013/10/31/day-19-i-might-understand-why-networking-is-hard/): a conversational technical explanation through the author's own experiment.
