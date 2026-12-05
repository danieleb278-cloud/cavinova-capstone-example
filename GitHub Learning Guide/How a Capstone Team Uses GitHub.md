# How a Capstone Team Uses GitHub

GitHub can help a three-person capstone team keep project work organized and review changes together. No programming experience is needed for this basic workflow.

## Set up the team

Each teammate creates and uses their own GitHub account. The repository owner invites the other two people to the private repository from its settings, choosing an appropriate access role. Each invitee must accept the invitation before they can work in the repository. Keep the repository private if project materials should only be visible to the team and invited reviewers.

## Track and review a change

1. **Create an issue:** Write one clear task or question, such as “Update the market assessment and check which financial model assumptions may need review.” Assign a teammate, agree on a target date, and add enough detail for the others to understand the task.
2. **Work separately:** The assigned teammate creates a branch—a separate working copy—so the shared main version is not changed while the work is in progress. They update the relevant document, save the change with a short message, and open a pull request (PR) proposing that it be added to the main version.
3. **Ask for input:** In the PR description, explain what changed and link the issue. Mention a teammate with `@username` to bring a comment to their attention, and use **Reviewers** to request a formal review from the teammate who should check the change.
4. **Review the proposal:** A reviewer reads the changes and can comment, approve the PR, or request changes. If changes are requested, the author updates the branch and asks for another review. The third teammate can review too, giving the group a chance to catch unclear wording or unsupported assumptions.
5. **Merge and close:** Once the team’s review is complete, an authorized person merges the approved PR into the shared main version. Close the issue when the task is done. A PR can also automatically close a linked issue when its description includes a phrase such as `Closes #12` with the correct issue number.

### Hypothetical Cavinova example

Suppose a teammate updates a market assessment in `Research and Evidence`. The team creates an issue to review the update and consider whether it affects an assumption in `Financial Model`. The author makes the research-document change on a separate branch and opens a PR, tagging teammates with `@username` and requesting a review. Reviewers check the source and discuss whether a model assumption should be revisited; they do not treat the market update as an established financial result. If a separate model edit is warranted, the team can track and review that work too. After the appropriate changes are approved and merged, the issue is closed. This is an example of a possible workflow, not a report of project events or findings.

## Notifications, reviews, and semester planning

A **notification** is an alert that something happened or that your attention was requested; receiving one does not mean you reviewed or approved anything. A **review request** asks you to examine a PR. **Formal approval** is the explicit approval action recorded in the PR’s review history. A mention, comment, or notification is not an approval. Repository rules can require approvals or restrict who may merge, but those automated requirements depend on the repository’s settings and GitHub plan availability; teams can still agree on a review process when such controls are unavailable.

For semester planning, a **milestone** can group issues around a due date, such as a draft or final submission. A **project board** can show tasks by status (for example, to do, in progress, and done). A **release** can mark a reviewed version or final set of materials for a submission. These features help organize work; they do not replace the course calendar or the team’s submission instructions.