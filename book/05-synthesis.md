# Chapter 5 · Directing the work, checking the result

“Make this shirt sound amazing” leaves an AI assistant free to guess what matters. Imagine it answers with “The perfect fit for everyone.” That sounds confident. How would you prove it?

## Give the assistant three decisions

Take the ruler campaign from Chapter 4.

| Lens | Question | Direction |
|---|---|---|
| Persuasion | What response would help the shopper? | Compare a familiar shirt before choosing a size |
| Archetype | Who can the shopper become? | A Sage who can check the evidence |
| Design language | How should it look and feel? | Calm grid, readable labels and one obvious next step |

A **specification** turns those decisions into boundaries. Here is one you can test.

> Write a headline of eight words or fewer and two sentences for a mobile size guide. Explain how to measure a favorite tee laid flat. End with a button labeled “Compare sizes.” Use only supplied product data. Flag missing measurements and leave checkout unchanged.

The same approach works for code. Ask for a size-guide component with a visible button, keyboard access and a helpful message when data is missing. Limit changes to that component and its tests. A narrow scope makes a surprise change to checkout easy to spot.

## What counts as a good check?

A **deterministic check** applies a fixed rule. A script can count the headline words, check the button label and confirm that all chapter files exist. These checks are cheap to repeat after every edit. “Perfect fit for everyone” passes the word limit.

A **probabilistic review** can catch a different kind of problem. Ask an AI reviewer to underline each promise and identify the evidence behind it. It might flag “perfect” in one pass and overlook it in another. Check the original data yourself.

A human editor decides whether the claim is true, whether the tone fits the situation and whether the page actually helps. Try “Compare the fit with a tee you own.” It gives the reader something they can do.

```mermaid
flowchart TD
 A[Human intent] --> B[Specification]
 B --> C[Bounded AI work]
 C --> D{Deterministic checks pass?}
 D -->|No| C
 D -->|Yes| E[Human review]
 E -->|Revise scope| B
 E -->|Approve| F[Versioned result]
```

## Make time for a pit stop

A race crew picks moments to bring the car in and inspect it. Give a project the same kind of pit stop before merging. Pause the automation, preview the page on a phone, read every claim and ask a classmate to find their size. If they hesitate, watch where they look.

Git keeps a record of those decisions. Start with an issue, work on a branch, inspect the diff and include the issue number in the commit. Push, merge and check the result. If a later edit removes the measuring instructions, compare versions and restore the missing lines without losing a teammate's other changes.

## Questions for Next Week

- Which AI suggestion would you keep, and why?
- What did the automated check miss?
- What did you change after reading the page as a shopper?
- What did you learn that would change your next prompt?

## What You Should Remember

Decide what the reader should be able to do. Give AI a limited task, automate the rules you can define and take responsibility for the promises you publish.
