# Audit UI copy

Review one task at a time. Start with a frequent task or one where a mistake
could cost users money, data, or access.

## 1. Map the task

Record who is doing what, where they start, and how they know they succeeded.
Collect the relevant screens, string IDs, and help pages. Use a string search
to find inconsistent terms, then read each match alongside its controls.
If you only have a string catalog, list the states you couldn't verify.

## 2. Walk through the states

For example, follow someone inviting a teammate to a project.

| State | What to check |
|---|---|
| Before sending | Can the sender see which project and role the invitation grants? |
| Invalid email | Does the message identify the field and explain how to fix it? |
| Missing permission | Can the sender tell who can invite members? |
| Sending | Is it clear whether the request is still in progress? |
| Sent | Does the message distinguish an invitation from accepted membership? |
| Timeout | Can the sender check pending invitations before sending another? |

Use a test environment or supplied evidence for failure paths. Avoid sending
real invitations or changing live data during a review. Compare each step
with the [microcopy patterns](ux-writing-patterns.md) and the project's
[UI conventions](style-guides.md#ui-conventions).

## 3. Report and verify

Give each finding a location, severity, current wording, proposed rewrite, and
reason. Mark misleading or inaccessible copy as **must fix**. Mark optional
style improvements as **suggestions**. Record unanswered product questions
separately so the team can verify them before accepting a rewrite.

| Location | Severity | Current | Rewrite | Reason |
|---|---|---|---|---|
| Invite dialog, sent notification | Must fix | Member added | Invitation sent | Access begins only after acceptance. |
| Invite dialog, action | Suggestion | Send | Send invitation | The longer label matches the help page and names the action. |

If the interface lacks a way to check pending invitations, flag that gap for
the product team. A rewrite alone can't add the missing action.

After the edit, repeat the affected steps, check the linked docs, and search
for other uses of shared strings. Record which states you verified and which
still need testing.

---

*Adapted from “Running an effective audit of your UI text” in the
[February 2017 newsletter](https://www.writethedocs.org/blog/newsletter-february-2017/#running-an-effective-audit-of-your-ui-text)
([pinned newsletter source](https://github.com/writethedocs/www/blob/c37669d0c87740b1455821cbee7fc10c8ee6cf7f/docs/blog/newsletter-february-2017.rst)),
© Write the Docs contributors, licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Yuming Fu, 2026. Organized the advice into steps and added an invitation example and a reporting format.*
