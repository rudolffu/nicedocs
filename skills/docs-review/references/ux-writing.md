# UX writing and microcopy

UX writing produces the text users see in an interface: buttons, labels, tooltips, empty
states, confirmations, error messages, and CLI output. It is often called *microcopy*.
It designs the conversation between a product and its user, and it rests on the same
skills as technical writing: clarity, consistency, precision, revision, and attention
to context and audience. Tech writers and UX writers are often the same person.

## Microcopy checklist
- [ ] **Clear.** Says exactly what happens. Button labels are verbs that name the action
      ("Save draft", not "OK").
- [ ] **Concise.** Shortest wording that is still unambiguous.
- [ ] **Consistent.** The same action has the same name everywhere, matching the docs.
- [ ] **Contextual.** Fits the user's state and task at that moment.
- [ ] **Human.** Plain words, no internal jargon or codes without explanation.

## Where does the explanation belong?

| If the user needs it… | Put it… | Example |
|---|---|---|
| To decide whether to proceed | Beside the action, before they commit | “Anyone with the link can view this report.” |
| To complete a field | In a visible hint near the field | “Use your work email.” |
| Only after selecting an option | With that option when selected | Show the expiration date when the user chooses temporary access. |
| To understand exceptions or configure a complex feature | In linked documentation | Link to **How sharing permissions work** for inherited access rules. |

Consider both frequency and impact. A rare action that exposes private data
still warrants a visible warning. If only some users need background, offer
an expandable explanation. Keep essential instructions visible. Check support
requests and usability feedback to see where users need more help.

## Error messages
Errors can't be avoided, but how they are worded decides whether users feel alienated
or helped. A good error message:
1. clearly says that something went wrong
2. is written like a human, not a robot
3. doesn't blame the user
4. is short and meaningful
5. describes the exact problem precisely
6. offers constructive advice on how to fix it.

Rewrite pattern: **what happened** + **why, if known** + **what to do next**.

| Before | After |
|---|---|
| `Error 0x80070005` | `Can't save report.pdf: you don't have permission to write to /reports. Choose another folder or ask an admin for access.` |
| `Invalid input` | `Port must be a number between 1 and 65535. You entered "80a".` |

### Check the recovery path

- **Known failure.** Give a next step the user can take with their permissions.
  If only an owner can grant access, say how to contact one when you know how.
- **Unknown outcome.** A timeout can follow a successful request. If users can
  check order history, say “We couldn't confirm your order. Check your orders
  before placing it again.” Verify that retrying is safe before suggesting it.
- **Partial success.** Say what changed and what remains. For example,
  “8 of 10 files uploaded. Select the two failed files to try again.”
- **Sensitive input.** Omit passwords, tokens, and private values from errors.
  Keep useful diagnostic IDs separate from the recovery instructions.

See [microcopy patterns](ux-writing-patterns.md) for other states and
[UI copy audits](ui-copy-audit.md) for reviewing an entire task.

## Learn more (linked)
- Browse the [Write the Docs UX writing topic index](https://www.writethedocs.org/topics/#ux-writing)
  for talks and newsletter discussions.
- Watch [Before the docs, writing for user interfaces](https://www.youtube.com/watch?v=LemM9PHDX6w)
  or [Kate Voss on error messages](https://www.youtube.com/watch?v=gBBZUATL7Qo).
- Explore the [Writers in Tech podcast](https://uxwritinghub.com/category/podcast/)
  or practice with [Daily UX Writing challenges](https://dailyuxwriting.com/).
- [NN/g error message guidelines](https://www.nngroup.com/articles/error-message-guidelines/)
- [PostgreSQL error message style guide](https://www.postgresql.org/docs/current/error-style-guide.html)
- [Microsoft error message guidelines](https://learn.microsoft.com/en-us/windows/win32/debug/error-message-guidelines)
- Books cited by WTD (not reproduced): *Microcopy: The Complete Guide* (Kinneret Yifrah); *Letting Go of the Words* (Janice Redish); *Don't Make Me Think* (Steve Krug)

---

*Adapted from the Write the Docs guide and newsletter sections listed below, © Write the Docs contributors, licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Yuming Fu, 2026. Added checklists, rewrite examples, and guidance on help placement and error recovery.*

- [UX writing guide](https://github.com/writethedocs/www/blob/c37669d0c87740b1455821cbee7fc10c8ee6cf7f/docs/guide/ux-writing.rst)
- [Style guide, error messages](https://github.com/writethedocs/www/blob/c37669d0c87740b1455821cbee7fc10c8ee6cf7f/docs/guide/writing/style-guides.md#error-messages)
- [What to include in your UI copy](https://github.com/writethedocs/www/blob/c37669d0c87740b1455821cbee7fc10c8ee6cf7f/docs/blog/newsletter-september-2016.md)
- [Edge cases and when (and where!) to document them](https://github.com/writethedocs/www/blob/c37669d0c87740b1455821cbee7fc10c8ee6cf7f/docs/blog/newsletter-june-2022.rst)
- [Short advice for writing error messages](https://github.com/writethedocs/www/blob/c37669d0c87740b1455821cbee7fc10c8ee6cf7f/docs/blog/newsletter-june-2018.rst)
