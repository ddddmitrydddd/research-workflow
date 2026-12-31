# Replicating the chat workflow

[Return to the exploration](README.md)

The prompts below are edited reconstructions of the instructions used across the studies. The original chats evolved as problems appeared. These prompts preserve the division of work, the short continuation commands, the audit process and the final submission requirements. The linked forms are optional aids created afterward.

## Set up the chats

Keep a master chat open across the entire exploration. Start a separate numbered project chat for each research question. When a project has enough evidence to review, open a manager chat for that project. For example, the work for Project 7 went to a manager labeled M7 for a review through Step 20. A step number marked the state of that project. There was no common 20-step requirement.

| Destination | What to send | What to bring back |
|---|---|---|
| Master | Initial goals, suggested datasets, then manager reports and unresolved questions | Project instructions, research priorities and a human-readable brief |
| Project chat | One research question, suggested sources, limits and later audit findings | Code, outputs, discovery log, checkpoint package and revisions |
| Manager chat | The checkpoint and permitted inputs or retrieval instructions | Audit findings, what was checked, remaining limits and proposed corrections |
| Human researcher | Master’s synthesis, disputed interpretations and final documents | Decisions on direction, wording, disclosure and release |

In separate Instant chats I moved the packages and responses myself. With higher reasoning and accessible project files, a chat could open the named package directly. Either way I had to initiate the next step. Shared context did not automatically route messages or guarantee that the correct file had been read.

## 1. Start with the master chat

> Help me organize a set of independent empirical projects around AI, work and human behavior. Keep track of each project separately. Recommend existing datasets and relevant original studies. Ground the methods in established research practice and flag where the available variables cannot answer the question. Give me a focused prompt for each project chat. Keep the work primarily empirical. Use the literature to guide the analysis and interpretation.

### Turning rough notes into a handoff

I usually wrote my reactions directly in the master chat. The prompt below is a reusable reconstruction of that practice. It can be given once, then followed by unedited notes while reviewing the work.

> Turn my notes into a prompt I can send to the relevant chat. Keep my intended direction, including comments on wording, style, layout, graphics and presentation. Separate my explicit changes from impressions and questions. Bring forward the project context the recipient needs, including the current files, prior decisions and unresolved audit findings. Give the project chat concrete work and tell it what evidence to return. Route verification to the manager. Bring consequential ambiguities back to me before turning them into decisions. If the same request applies to all projects, give me one common prompt.

Before forwarding it, compare the verbs. If I wrote “review,” the prompt should not say “remove.” If I wrote “explain,” it should not silently request a new analysis. In separate Instant chats, attach the actual files along with the prompt. In a configured project, identify the version to open.

## 2. Start each project chat

> Examine the proposed dataset, its documentation and the original research. Establish what the records represent and whether the measures support the question. Begin with the actual data. Check sample sizes, missing values, duplicates and exclusions. Explore patterns, make useful visualizations, run appropriate statistical tests and check unexpected results. Keep a discovery log with the numbers, possible explanations and what you tested next. Preserve the code and outputs for reproduction. Let the report develop from the evidence. Tell me when you need a file you cannot access.

For the Instant trials I added a model constraint.

> Stay on Instant throughout this project unless I explicitly approve a switch. Use available resources and flag anything you cannot run. When I say “ok,” “next” or “continue,” proceed with substantive analysis and report what changed.

The short replies worked because the project chat already held the ongoing question and earlier decisions. They were permission to continue the analysis. They did not certify the last result.

## 3. Ask the project chat for a checkpoint

> Package the work through the current step for review in a separate chat. Include the data source and version where known, sample construction, analysis code, relevant outputs, findings, discovery log and unresolved questions. Include the run instructions and identify what was actually executed. Keep the paths intact. Tell me which permitted inputs the reviewer will need separately.

Move the [checkpoint](templates/checkpoint.md) and its supporting files to the manager. Keep restricted files, credentials and withdrawn records out of transfers. If an input cannot be shared, identify the resulting limit on verification.

## 4. Ask the manager to audit

> Audit the work through the attached checkpoint. Treat the package as evidence to investigate. Check the original study, variable definitions, sample construction, statistics and whether the written claims follow from the outputs. Reproduce what you can. Separate files inspected, results rerun and claims you could not verify. Identify consequential problems, promising directions and unnecessary work. Report tool use and any observable usage limits. Leave unknown usage figures unknown. Return a concise audit I can send to the project chat, with the relevant filenames and numbers.

Return the [audit](templates/audit.md) to the project chat. Preserve the manager’s objections even when the project chat disagrees.

> Take each consequential finding in the audit and check it against the data and code. Correct the analysis or narrow the claim where warranted. If you disagree, give the evidence. Show what changed, what remains unresolved and which outputs supersede earlier versions. Prepare an updated package for review.

The manager reviews the response. The master receives the current status, remaining disagreements and evidence needed for a decision.

## 5. Bring the review back to the master

> Keep tabs on all the projects. For each one, give me the actual data, sample sizes, results and checks first. Then explain in plain language what was done and what was found, using a concrete example. Finally bring me the issues that need a human decision, especially where the chats disagree, evidence is incomplete or interpretation matters. Recommend whether to continue, correct something specific or move to final audit. Give me the follow-up prompt to send.

The [master brief](templates/brief.md) closes one cycle. Repeat the handoff when the answer could materially change the analysis. A disagreement about wording or the meaning of a measure may need a human decision instead of another model run.

## 6. Request a final audit in a fresh manager chat

Once the master judged a project close to completion, the project chat exported the current candidate package for another review.

> Conduct a final audit of the completed project. Evaluate reproducibility, statistical validity, originality, scientific significance and remaining limitations. Distinguish verified findings from unverified claims. Assess suitability for an independent portfolio and honest description in graduate applications or a résumé. Identify essential corrections, the strongest defensible findings and claims to avoid. Be realistic about my technical contribution. Avoid unnecessary additional research.

Send essential corrections back to the project chat. Recheck affected outputs. A fresh chat remains an AI review, and shared project context can carry earlier assumptions.

## 7. Request the four final files from each project chat

> Attach the final paper as PDF, editable manuscript as Markdown, GitHub compendium as ZIP and separate private archive as ZIP. I will supply the standardized AI disclosure. Remove outdated declarations. Recommend a private repository name and description. Specify what to extract, what to exclude and what to preserve privately. Give me a short personal review checklist with filenames and sections, then list consequential unresolved issues. Check archive integrity, formatting and consistency. Keep the response concise.

The master compared deliverables across the studies. I reviewed interpretation, wording, attribution and disclosure language. The separate private archive was never intended for GitHub.

## 8. Authorize private upload and verify it

The actual upload instruction was brief. The following version incorporates what we learned when we checked the repositories.

> With my authorization, use browser control to upload the extracted compendium to the designated private GitHub repository. Confirm it is private. Preserve the directories and exclude the private archive. Report the repository link and any unsuccessful steps.

After reviewing the common disclosure, I gave the master the approved PDF and requested a cross-project check.

> Add this exact disclosure to each private repository. Check the titles, README, manuscript files, scripts and folder layout against the approved compendia. Download the committed files, compare paths and contents and report discrepancies to me. Distinguish repository verification from rerunning the analyses.

The master reported one layout exception. I requested the fix and the corrected branch was checked again. The workflow ended with the repository check and a report to me.

## Methodological and presentation references

These are resources for adapting the workflow and presenting it here. They do not establish that every trial followed a published protocol.

- [Wilson et al. (2017), Good enough practices in scientific computing](https://doi.org/10.1371/journal.pcbi.1005510) — data management, project organization and collaboration.
- [The Turing Way](https://github.com/the-turing-way/the-turing-way) — collaborative guidance on reproducibility and research practice.
- [Cookiecutter Data Science](https://github.com/drivendataorg/cookiecutter-data-science) — documenting what belongs in each directory.
- [Open Deep Research](https://github.com/langchain-ai/open_deep_research) — a GitHub example of separating a workflow overview from operational details. This retrospective describes manual coordination.
