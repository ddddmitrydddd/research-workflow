# How the seven project chats approached the research

[Return to the exploration](README.md)

The same coordination process supported seven different analytical strategies. These summaries reconstruct the work from the final manuscripts, code and verification notes. They describe the retained analyses. The files do not provide a complete history of every chat turn.

## 1 · WildChat — discovery and replication

The chat sampled 28,000 conversation records in two rounds. It explored repeated opening messages in one sample and checked the pattern in another with no shared row positions. It standardized capitalization and spacing, grouped long openings by their first 250 characters and compared recorded follow-up rates. The unit was a recorded conversation. A repeated opening could come from more than one person.

**Review focus.** The analysis and paper required separate checks because some manuscript values were fixed in the rendering code.

## 2 · Chatbot Arena — prediction on unseen votes

The chat filtered the 2024 release to 46,304 eligible comparisons. It separated two decisions, choosing a winner and rejecting both answers. It compared models using answer length with models that added text features. It split the data by judge identifier and removed test prompts also found in training, leaving 11,185 votes for evaluation.

**Review focus.** The actual data release and overlap checks mattered more than the dataset initially proposed. Similar prompts could still cross the split.

## 3 · Cognitive labor — matching the same tasks across products

The chat matched 941 O*NET task IDs across three products in the Anthropic Economic Index. It compared automation share with autonomy using rank correlations within each product. It then used occupational information and work activities in predictive models, holding out entire occupation groups during evaluation.

**Review focus.** A common task list made the comparison easier to interpret. The two measures still represented different features of work.

## 4 · Worker preferences — linking datasets and varying definitions

The chat joined WORKBank ratings and Cohere tool records by O*NET task ID for 844 shared tasks. It compared recorded tool counts with worker preferences and expert capability ratings. A separate sensitivity check looked at 823 sufficiently rated tasks and varied the definition of a mismatch.

| Definition | Workers wanted automation, experts rated capability low | Workers showed low interest, experts rated capability high |
|---|---:|---:|
| Fixed thresholds, including boundary ratings | 36 | 66 |
| Fixed thresholds, excluding boundary ratings | 21 | 43 |
| Top and bottom quarters of each rating distribution | 44 | 33 |

**Review focus.** These are task counts. The first rule used ratings at least 3.5 or at most 2.5. The last used rank within the sample. Which mismatch was more common depended on that choice, so the paper left the direction open.

## 5 · Task enjoyment — testing the shape of a relationship

The chat linked 5,731 worker–task ratings to task and occupation records. It estimated each enjoyment category separately to allow uneven differences between adjacent ratings. It compared tasks rated by the same worker and added controls for stable differences between tasks.

**Review focus.** The reproduction log reports 20 scripts rerun against retained inputs. The exact source revision remained unknown. The repository needed a minor correction to expose the files inside its ZIP.

## 6 · Occupational expertise — comparing two measures

The chat separated workers’ own expertise ratings from external expert assessments. It compared ratings within each worker, included both measures in the regression and accounted for repeated observations by worker and task. It examined recorded AI tool coverage separately at the task level.

**Review focus.** The coefficients were estimated together. Their difference was never directly tested, limiting the comparison.

## 7 · Team performance — reconstructing a score

The chat reconstructed Study 1 scores and excluded four consent-revoked records from estimates, leaving 1,984 participants. It compared group means with unequal-variance intervals, then separated the participant’s contribution from the assigned counterpart’s contribution to the combined score.

**Review focus.** The combined difference was −0.579 points and the individual difference was −0.029. Reporting only the team result would obscure whose scores contributed to the gap. A small individual estimate alone cannot establish equivalence.

## Repository check

The final comparison used the extracted GitHub compendium for each project as the reference. It checked relative paths and file contents. One shared disclosure PDF was expected in addition to each reference set.

| Trial | Matching compendium files | Project records |
|---|---:|---|
| 1 | 38 | WildChat manuscript and verification record |
| 2 | 53 | Arena README and verification notes |
| 3 | 63 | Cognitive labor README and manifest |
| 4 | 40 | Final paper, mismatch sensitivity paragraph |
| 5 | 68 | Replacement README, checksum list and corrected branch download |
| 6 | 33 | Expertise README and manuscript |
| 7 | 14 | Team performance README and manuscript |
| **Total** | **309** | **Plus seven copies of the disclosure** |

A matching file can still contain an error present in the original.
