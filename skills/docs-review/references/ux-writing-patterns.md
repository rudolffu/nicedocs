# Microcopy patterns

Start with the user's task and the actual product state. Use these examples only
when the behavior matches. Preserve variables, plural forms, and formatting tokens
when you edit a string in code.

## Choose a pattern

| Situation | Before | Suggested copy | Why |
|---|---|---|---|
| Button that opens a review step | Submit | Review order | The user still has a chance to change the order. |
| Button that commits the order | Continue | Place order | The label makes the commitment explicit. |
| Form label and hint | Name | Project name · Visible to everyone on your team. | The label identifies the object. The hint explains who can see it. |
| Field validation | Invalid date | Choose a date after the start date. | The user can correct the field without guessing the rule. |
| First visit | No data | You have no projects yet. | Pair this with a **Create project** button if the user can create one. |
| Filtered list | No data | No projects match these filters. | Offer **Clear filters** so the user can see existing projects. |
| Empty search result | No data | No projects match your search. | Suggest changing the search terms. |
| Failed request | No data | We couldn't load your projects. | Offer **Try again** if the request is safe to repeat. |
| Confirmation | Are you sure? | Delete “Atlas” and all its files? You can't undo this. | Name the scope and consequence. Label the actions **Delete project** and **Cancel**. |
| Progress notification | Success | Export started. | A queued job can still fail. |
| Completion notification | Done | Your export is ready to download. | Offer **Download CSV** when the file is available. |

## Check the copy in context

- Keep field labels visible after typing. Put hints and errors next to the field
  and associate them with it so screen readers announce them.
- Use the same name for the action in the control, the result, and the docs.
  If **Archive** is reversible and **Delete** is permanent, keep the distinction.
- Read a notification on its own. If several exports can run at once, include
  the report name. Make status changes available to assistive technology.
- Check long names and translated strings in the available space. If the interface
  cuts off a consequence or hides an action, flag the layout issue.

For failures, use the [error recovery checklist](ux-writing.md#error-messages).
For a sequence of screens, follow the [UI copy audit](ui-copy-audit.md).

---

*Adapted from [UX writing](https://www.writethedocs.org/guide/ux-writing/)
([pinned guide source](https://github.com/writethedocs/www/blob/c37669d0c87740b1455821cbee7fc10c8ee6cf7f/docs/guide/ux-writing.rst)),
© Write the Docs contributors, licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Yuming Fu, 2026. Added original examples and checks for each interface state.*
