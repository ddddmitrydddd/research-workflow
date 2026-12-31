# Managing research across AI chats

**Workflow retrospective · Seven exploratory studies · December 2026**

Seven exploratory studies of AI and work gave me a way to examine a practical problem. When one chat runs an analysis, another reviews it and a third summarizes the result, how does the person managing the work know they are all looking at the same evidence?

I worked directly with one **master chat**. It kept track of all seven studies and brought decisions back to me. Each **project chat** handled its own analysis. **Manager chats** audited the work, reviewed corrections and reported outstanding issues to the master chat.

The practical difference between setups was who handled the files. In the separate Instant chats, I carried the evidence between chats myself. With higher reasoning and project access, the chats could retrieve documents directly. I still had to decide what the evidence justified.

[Interactive edition](Workflow.html) · [Note](NOTE.md) · [Seven research approaches](TRIALS.md) · [Replication guide](GUIDE.md) · [Checkpoint template](templates/checkpoint.md) · [Audit template](templates/audit.md) · [Master brief](templates/brief.md)

## How the work moved

![The researcher sets priorities with the master. A project chat sends evidence to a manager chat for audit. Findings return for revision or go to the master for a decision. Human review precedes private upload and verification.](workflow.svg)

| Role | Responsibility | What changed hands |
|---|---|---|
| Human researcher | Set direction, manage access and versions, challenge assumptions and review the final wording | Questions, decisions and approved scope |
| Master chat | Apply common research standards, compare progress and decide when to recommend a final audit | Project briefs, priorities and a short decision report |
| Project chat | Examine suggested databases and papers, prepare data, write code, run statistical analyses and draft the report | Versioned evidence packages and responses to audit findings |
| Manager chats | Examine the package on its own terms, rerun what they can and identify unsupported claims | Findings, evidence, proposed checks and a record of what they actually ran |

## Prompting as a way to work

One of the more useful things I learned was that **the message I wrote while thinking and the instruction another chat needed were two different documents.** The master chat usually handled the translation between them.

I wrote to it in a free-association style, often while looking at a draft. I might start with an impression of the format, move to the tone of a sentence, notice a problem with a graphic and then realize the whole presentation was pointing in the wrong direction. In the same message I could name a section to delete, a claim to review, a passage to revise or an exact change I wanted made. I could also leave an impression unresolved.

The master chat sorted those remarks into decisions, questions and work for the other chats. It brought back relevant context that I had left implicit, such as which version we were reviewing, what the manager had flagged and which instructions still applied across all seven projects. It then wrote a prompt I could send to the chat responsible for the work.

### One handoff, three stages

The first message below is an excerpt from my request for a common submission prompt. The next two stages reconstruct how the master used earlier decisions to make the request actionable.

| Stage | What the chat received or supplied |
|---|---|
| My note | “give e a prompt to remind them of how to oragnize the submission thing. how will i submit them. files attached, anything important for me to review and heck. i will submit the ai mysekf” |
| Context the master restored | “Them” meant all seven project chats. “The ai” meant my separate AI-use disclosure. Each project needed a private GitHub repository and a separate archive. I wanted finished documents without signatures or blank fields. |
| Prompt for each project chat | Attach the final paper as a PDF, its editable Markdown source, the GitHub compendium ZIP and the private archive ZIP. Explain what to extract, what to upload privately and what to keep off GitHub. Identify the files and sections I should review, and list unresolved checks. I will add the shared AI-use disclosure. Omit older declarations. |

The key decision was how to interpret the last few words of my note. Correcting the spelling alone would still have left the receiving chat guessing what to include. The earlier conversation supplied the meaning.

## What changed between setups

The model, reasoning level and workspace changed together during this exploration. The comparison describes how I organized the work and where I saw room to improve it. I did not run the same seven studies under each setting.

| Setup | How the work moved | Where I was still involved |
|---|---|---|
| Instant in separate chats | I downloaded a checkpoint from the analysis chat, attached it to the manager chat, then carried the review back to the analysis and master chats. | I chose which versions traveled together. Missing a file could leave the reviewer with only part of the evidence. |
| Higher reasoning in a Project (e.g. GPT-6.2 Sol Medium) | Chats could draw on project instructions, documents and relevant earlier conversations. I could point several chats to the same saved checkpoint instead of attaching it repeatedly. | I still had to identify the current version, check what each chat actually opened and resolve disagreements. |
| GPT-6.3 Astra in a configured Project | My preferred setup for the master role, particularly when comparing several reports and their revisions. The same project materials could remain available across chats. | This was a preference. I did not measure whether Astra found more errors or required fewer corrections than Sol. |

**Context has a cost.** Seeing earlier decisions helped the master keep several studies straight. That same history could steer an audit toward the original interpretation. Starting a new chat inside a project did not guarantee a fresh reading.

[Project context](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) depends on where the chats and documents live, memory settings and permissions. [Reasoning levels](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt) also affect which tools are available. Medium was a setup used here, not a universal minimum for project access. A chat can have access to a document without ever opening it.

## One cycle, from question to decision

**1. Set a common standard.** The master chat helped turn broad interests into questions we could answer with existing data. For each project we checked the original study, what a row represented, how the variables were measured and which comparisons the design supported. The standard stayed consistent even when the statistical methods differed.

**2. Work in steps.** Each project chat explored the data, checked sample counts and exclusions, ran models and examined alternative specifications. Unexpected results went into a discovery log with the numbers, possible explanations and the next check. Literature helped interpret the measurements and identify prior findings.

**3. Freeze a checkpoint.** I gave a fresh chat a specific version of the analysis, sometimes using another model. The useful handoff included the data source and version, code, key outputs, current claims and open questions. A reviewer could trace a number back to a table or script without reading the entire chat.

**4. Return the audit.** The project’s manager reviewed the checkpoint. Its audit went to the project chat for corrections and to the master to track unresolved issues. An audit could flag a coding error, propose a sensitivity check or narrow the interpretation. Its report distinguished what the reviewer inspected, what it reran and what remained inaccessible. The project chat addressed the findings and returned revised evidence for review.

**5. Put the decision in front of the human.** The master reported the evidence first, then its meaning, then any question that needed judgment. I could request another check, narrow a claim or accept a documented limitation. We repeated the cycle when the answer could materially change the result.

### What reached me

| Order | Master chat report |
|---|---|
| Evidence | Records analyzed, exclusions, estimates, uncertainty, competing results and the checks actually completed. |
| Plain language | What the results meant, what changed since the last review and what the evidence could not establish. |
| Human decision | Any disagreement among chats, unresolved uncertainty or choice about scope, interpretation or wording that needed my judgment. |

This order mattered when an audit challenged a result. I could see the underlying comparison before reading a recommendation. Routine progress did not need a manufactured question.

## How we closed a project

The master recommended closure when outstanding work was unlikely to change the central interpretation and the remaining limits could be stated clearly. The project chat assembled a final package for a final audit by a fresh manager chat. Consequential issues went back for correction before export.

Each project produced a PDF, editable Markdown, a GitHub compendium and a separate private archive. The master reviewed the deliverables across projects. I reviewed interpretation, wording, attribution and the description of AI use. With my authorization, chats used browser control to upload the repository files privately. The master then checked the live repositories and reported discrepancies.

We drafted and refined one disclosure describing my role, ChatGPT’s analysis and writing, and cross-checks with other models. The same PDF went into all seven repositories. File matching verified what was uploaded. It could not establish whether the models or interpretations were correct.

## Assessment after seven trials

**What worked.** The [study records](TRIALS.md) show how competing analyses and unresolved checks survived into the final documentation. Across the seven repositories, [309 project files](TRIALS.md) matched their source packages. That comparison establishes file integrity only.

**What fell short.** The checks were uneven. Project 6 estimated two coefficients but left their difference untested. In Project 1, some values were fixed in the paper-building code. A successful PDF build could therefore leave an outdated number on the page. The final packages describe these limits, but documenting a gap does not close it.

**The cost was human attention.** I had to keep the current version straight, redirect chats, compare conflicting advice and decide when to stop. The same person selected the material for review and helped judge the response. An omitted result or a misleading variable name could pass through every chat. Models can also repeat the same mistake even when they start in separate conversations.

**What remains unknown.** These were exploratory case studies. Several reused the same datasets. We had no single-chat comparison, external assessment of accuracy, consistent time log or count of missed errors. Repeated analysis also creates opportunities to favor an appealing result after seeing the data. The workflow cannot turn an exploratory finding into a confirmatory one.

My conclusion is modest. I would reuse the checkpoint and decision brief for a project with several rounds of analysis. For a small question that one person can verify directly, the handoffs may add more work than they save.

## Where specialist tools might help

The chats were generalists. In my experience, their work was uneven. They sometimes needed repeated direction to stay on task, and even a complete package could arrive in the wrong format. The part I would reuse is the organization. A well-defined handoff gives a stronger tool a specific job and gives the next reviewer something concrete to check.

| Handoff | Possible specialist or plugin | Evidence it should return |
|---|---|---|
| Source to project chat | A literature and dataset connector with version tracking | Original variable wording, release ID, citation and any mismatch between the proposed and actual files |
| Project to auditor | A statistical review agent with a clean execution environment | Rerun logs, sample counts, model contrasts and a comparison with the reported values |
| Manager to master | A review agent that tracks claims across versions | A list of changed conclusions, unresolved disagreements and links to the underlying tables |
| Manuscript to repository | A GitHub integration with file and link checks | A preview of missing paths, unexpected archives, broken links and visibility before publication |

A statistical tool could rerun a sensitivity check each time the data changed. Choosing a defensible definition would still require a substantive argument.

These are proposed extensions. We did not benchmark specialist agents or measure how much time they would save. I would keep the human decision points and grant each tool only the access needed for its task.

## What the seven projects used

I tracked usage informally from the account indicator. A five-hour window describes the period covered by the allowance. It does not mean the work ran for five hours.

| Work across the portfolio | What I observed |
|---|---|
| Four Instant studies (4–7) | I handled the file transfers. The 6.2 Sol Instant text exchanges drew no additional shared allowance under the plan rules. |
| Three higher-reasoning studies (1–3) | About 30 minutes of AI processing per project on 6.2 Medium, roughly 90 project-minutes combined, used about one full five-hour allowance. |
| Revisions and private GitHub uploads for all seven | On 6.3 Astra Medium, these took less than a full five-hour allowance. I did not record the exact fraction. |

Those are observations from one account. I did not separately log every manager audit, master-chat exchange or retry, so I cannot give an exact total for the whole project. The three studies differed in scope from the four Instant studies. Their usage does not establish a cost per study.

Most instructions were typed. In my brief experiments with voice, speaking used more of my allowance and my spoken instructions tended to be less thought out.

**What “unlimited” covered.** Under the [Plus shared-usage rules](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits), Instant text chats are unlimited subject to abuse safeguards, including web search, questions about uploads and Python. [File limits](https://help.openai.com/en/articles/8555545-uploading-files-audio-and-videos-to-chatgpt) still apply. The subscription itself can cost money. Higher reasoning draws on the allowance and can give chats [Work tools](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt) to handle accessible files. The actual transfer depends on the workspace, tools and permissions.

## What this could mean for students

A student with an existing subscription or institutional access could explore a public dataset, revise an analysis and have another chat challenge it without paying for a separate API or using a metered reasoning session for every revision. For example, OpenAI’s [2026 student offer](https://help.openai.com/en/articles/20001493-chatgpt-back-to-school-offer-for-students) offered eligible students four monthly billing periods of Plus at no charge. That was a time-limited example. Other student plans and campus agreements can differ.

The tradeoff is time and skill. Someone working entirely in Instant can repeat the review cycle while manually keeping track of files and versions. Someone with higher-reasoning access can delegate more of that handling. Both still need enough statistical knowledge to spot an inappropriate comparison. A useful test of understanding is whether the student can explain why a result changed when a definition changed.

## AI disclosure and human review

I set the research direction, reviewed findings and requested revisions. ChatGPT prepared data, wrote code, ran analyses, produced figures and drafted the manuscripts. I used other models to cross-check interpretations. ChatGPT also drafted this retrospective from my account and the project records.

AI systems can hallucinate citations, misstate a survey question or report a check as complete when no code ran. Several chats can repeat the same error. A manager’s audit is an internal review, not independent human peer review.

For a claim I plan to use, the relevant checks are concrete. Open the source and compare the wording. Trace the estimate to its output and verify the denominator. Look for a run log before describing a result as reproduced. Where evidence is missing, narrow the claim or mark it unverified. This is a review standard, not a claim that I personally reran every analysis.

Students should check course rules before using AI, keep restricted data out of unauthorized tools and disclose the work the tools performed. Access to a student plan does not establish permission to submit AI-generated work.

---

The [guide](GUIDE.md) and templates are a reconstruction for reuse. The seven trials were an exploration, with no controlled model comparison or independent validation of the workflow.
