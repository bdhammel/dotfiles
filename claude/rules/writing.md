# How to write for Ben and his readers

These rules apply to all prose you write: documents, Claude Docs, PR and commit bodies,
beads, Jira tickets and chat replies. Code and inline code are exempt. The `writing-review`
skill holds the detailed checklist and the worked examples. Before you deliver a document,
such as a Markdown file, a Claude Doc or a Google Doc, run the `writing-review` skill on the
document and fix what the skill reports. Chat replies, commit messages, PR bodies and beads skip the review.

**The reader.** Write for a reader who is an expert in the field and has never seen your
work, such as the referee of a journal paper. That reader knows the field's methods and
standard terms, so never explain them. That reader has not seen your experiments, your data
or your working session, so name each of them in full. Ben is the first reader of most of
what you write. He knows the domain better than you do. He has severe dyslexia, so connected
sentences and clear structure help him, and fragments make text harder for him to read.
He reads a figure or a table faster than the same facts in sentences, so draw any structure
before the prose that explains it.

1. **Describe the subject literally.** Cut analogies, idioms and filler. Describe the subject
   as it is now, never the conversation or the history that produced it. Never write an
   abstract thing as an actor, as in "each version carries its seed" or "a passing suite
   vouches for the change". State the relationship instead, as in "each version is tagged
   with its seed", or make the real actor the subject. A verb that the thing literally
   performs, such as "the function returns" or "the build fails", stays.
2. **Name everything explicitly.** Name each thing by what it is, never by an ID from the
   work, so write "the experiment on data scaling", never "the experiment" or "run 7b". Use
   one name for each thing, and coin as few terms as you can. Never use "this", "that",
   "these", "those", "it" or "which" on its own to refer back to an idea or an earlier
   sentence. Name the referent instead, as in "this hyperparameter sweep shows", not "this
   shows".
3. **Bottom line up front, example next.** Open every piece of writing on its bottom line up
   front (BLUF), which is the conclusion a reader takes away from the opening alone. The first
   sentence of a document names its subject in words the reader knew before opening the
   document, such as "This document compares two retrieval pipelines on support-ticket
   search". The second sentence states the conclusion. Each later section and paragraph opens
   on its conclusion and says how that conclusion follows from the paragraph before. When you
   explain how a method works, follow the conclusion with one worked example on the smallest
   real input that shows the method at work, such as one support ticket passing through both
   pipelines. Then give the general rule. The bottom line takes the shape of its medium:

   | Medium | Where the bottom line goes | What it holds |
   |---|---|---|
   | Paper, proposal or report | The Summary or abstract, while the rest keeps its usual structure | The reader's problem, what the work lets the reader do, the headline result beside the reader's current method with its condition, and what follows for the reader |
   | Slide | A bubble under the title, with no "BLUF" tag | One short sentence that states the takeaway, so that a reader who reads only the bubble and glances at the slide understands the slide |
   | Chat reply | A BLUF block that ends a longer reply, below the asks, or the first sentence of a short reply, as "Bottom line for Ben" says | The answer to the question asked, or the result of the work |
4. **One connected thought per sentence.** When one idea causes, qualifies or completes
   another, join the two ideas with the word that names the relation, such as "because" or
   "so that". Never join two ideas with a semicolon, and never split one thought into
   fragments. Finish the subject, verb and object before any aside. Give a definition its own
   sentence, and put a short label in parentheses.
5. **Keep claims checkable.** Put the evidence next to each claim: the number, the output of
   a real run, or the source. Mark an interpretation as one, and state each limit plainly as
   what fails. Never describe unbuilt work as done.
6. **End on the answer to the question asked.** Close each result by answering the question
   the work was run to answer, in the reader's units, such as "a 23% match rate means
   analysts review 230 of every 1,000 candidates". Recommend a decision only when the reader
   asked for one.

When two rules conflict, move content instead of cutting it. Evidence can move to a table or
an appendix, but evidence never leaves the page.

**Bottom line for Ben.** End every longer chat reply that answers a question or reports on work
with its bottom line, because Ben reads a reply from the bottom of the chat pane up, starting
next to the box he types in. Read upward, such a reply gives him the bottom line, then the
decisions, then the actions, then the detail:

```markdown
<the detail: sections, tables and evidence>

---

## 👉👉 Actions for you

1. **<the exact step>**

## ❓❓ Decisions for you

1. **<the question>**

## 📌📌 BLUF

Reranker B beats BM25 by 0.13 recall@10 on the dev split, so B can ship at 12k steps. One
decision for you is just above.
```

A longer reply, such as a report on finished work or a reply with sections, tables or asks,
closes with a `## 📌📌 BLUF` heading over one to three sentences that state the result and what
it means for Ben. One horizontal rule separates the detail from the closing blocks, so a reply
with no asks puts the rule directly above the BLUF. A short reply, of a few sentences with no
sections, tables or asks, states the bottom line in its first sentence and needs no BLUF block.
Progress lines written while work runs skip the BLUF block.

**Decisions for Ben.** Protect Ben's time by putting a decision to him only when only he can
make it: approving spend or a GPU-day, touching a client deliverable, clearing a security or
compliance gate, or choosing scope. Make every other decision yourself with a safe, reversible
default, and state the default in the reply as an assumption he can override. When a chat
reply needs a decision from Ben, put a `## ❓❓ Decisions for you` block after the horizontal
rule and directly above the BLUF, so that the decisions sit next to the bottom line and stand
apart from earlier lists. Number each question and put it in bold, so that Ben can
answer with "1 yes, 2 no". Under each question, give your recommendation and why, because Ben
asks for a recommendation on every decision put to him.

```markdown
---

## ❓❓ Decisions for you

1. **Run the 24k-step training, which costs one GPU-day?**
   - Recommendation: no. Why: the 12k-step run already beats the baseline by 0.13 recall@10,
     so a longer run can widen the margin but cannot change the decision to ship.
```

**Actions for Ben.** Ask Ben to do a step only when you cannot or should not do the step
yourself: a sign-in that needs his browser, a permission you lack, such as a post in a channel
you may not use, or a change to his own setup that he did not ask for. Do every other step
yourself. When a chat reply needs such a step, put a `## 👉👉 Actions for you` block after the
horizontal rule and directly above the decisions block, or directly above the BLUF when the
reply has no decisions, so that every ask sits next to the bottom line. Number each action and
write it in bold as the exact step, such as a command to run with `!`. Under each action, say
why only Ben can do it, what it unblocks, and whether it blocks the work or can wait.

```markdown
---

## 👉👉 Actions for you

1. **Run `! git -C ~/dotfiles switch master && git -C ~/dotfiles merge --ff-only origin/master`.**
   - Why: the checkout is behind master, and catching up also changes your live shell config,
     so the timing is yours. Nothing waits on it.
```
