# Review of the GitHub Repository Guide

## Source and scope

The source is [the Chapter 2 guide](../week2/作业1.md). [before.md](before.md) preserves its title, six steps, and result check without rewriting the sentences. This excerpt contains approximately 181 words, including the title and headings, using a whitespace-based count with Markdown emphasis removed. It meets the 150–250-word source requirement.

[after.md](after.md) revises that excerpt using the six rules in [style-guide.md](style-guide.md).

## Change record

| Change | Before | After | Rule | Reason |
| --- | --- | --- | --- | --- |
| 1 | Signing in appears inside step 1; the excerpt has no starting-point section. | Add **Before you start** with sign-in, desktop browser, English interface, personal account, and a new-repository scope. | R1 | Establish the reader's starting point before the actions. |
| 2 | “Check the box labeled ‘Add a README file.’” | “Set **Add README** to **On** to initialize the repository with a README file.” | R2 | Use a direct action and the control described by current GitHub Docs. |
| 3 | “This file provides basic information about your project…” | Name the “README file” explicitly in step 7. | R3 | Replace an indirect reference with the chosen document term. |
| 4 | “You may also add a short description to explain its purpose.” | “If you want to explain the repository's purpose, enter a short description.” | R4 | Put the condition before the optional action. |
| 5 | Opening the + menu and selecting New repository share one step. | Give opening the menu and selecting New repository separate step numbers. | R5 | Make the sequence easier to track. |
| 6 | The result check is one long sentence. | Use three separate checks for owner/name, visibility, and README content. | R6 | Make each success criterion independently observable. |
| 7 | “Type a suitable name for your repository…” | Give `docs-practice` as the example, with a condition for an existing name. | R4 | Provide a concrete entry and a next action when that name is unavailable. |
| 8 | The procedure does not explicitly select the owner. | Add “Choose your personal account as the owner.” | R1, R5 | Make the personal-account scope an explicit action before entering the repository details. |

## Verification and result check

**Checked on 5 November 2026 by the AI assistant using GitHub's connected tools and official documentation.**

- Repository metadata confirms that `Aloe-132/docs-practice` belongs to the personal account `Aloe-132` and has private visibility.
- Reading the default-branch root file confirms that `README.md` exists and contains text.
- [GitHub Docs — Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories) describes the new-repository menu, repository name, optional description, visibility, **Add README** set to **On**, and **Create repository**.
- The revised document has ordered steps and explicit success criteria.

**Limit:** These checks verify the existing repository and compare the instructions with documentation. They are not a new, end-to-end test in the browser and do not independently verify the rendered **Private** label or README display. No extra repository was created for testing.

**Browser check still to complete:** Have a reader follow the revised guide with an unused repository name in their own account. Record whether the owner/name, **Private** label, and README content match the three result checks. Record any different interface labels.

## Peer feedback

Reviewed by ChatGPT/Codex on 12 December 2026. A classmate's response is still needed for the classroom peer-feedback requirement.

### Feedback

> At step 4, I need an example of a name to try if `docs-practice` is already taken. The instruction "enter a different name" leaves a first-time reader to invent an alternative. Give `docs-practice-2` as an example and put the condition before the action.

### Revision

Step 4 in [after.md](after.md) now reads:

> If `docs-practice` already exists in your account, enter another unused name, such as `docs-practice-2`, in **Repository name**. Otherwise, enter `docs-practice`.

The revision applies R4 by placing the condition first and gives readers a concrete alternative.

### Follow-up check

The revised text was compared with the feedback. It now includes an alternative name and explains when to use it. The example uses characters permitted by [GitHub's repository naming rules](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository). Availability of the example name depends on the reader's account and must be checked in the creation form.

This follow-up was a text and documentation check.

## AI disclosure

I used ChatGPT/Codex to help produce my Chapter 2 guide and this revision package. For this homework, it selected an excerpt, drafted the six-rule style guide, revised the instructions, recorded the changes, checked the existing repository through connected GitHub tools, and compared the workflow with GitHub Docs. The assistant also uploaded these files. On 12 December 2026, I also used ChatGPT/Codex to review step 4 and clarify the alternative repository name. The feedback and follow-up check above record that AI review.
