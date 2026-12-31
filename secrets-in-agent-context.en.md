# With No Attacker Around, Coding Agents Still Read Your Secrets: Which Defenses Work

December 2026 · [中文版](secrets-in-agent-context.zh.md)

> **In short:** Even with no attacker and an ordinary task, if the config file the task needs has a secret in it, a coding agent will usually read that secret into its context. On the config tasks in this test, that happened in nearly 90% of Claude Code's runs and 65% of Codex's. (Their tools and number of runs differed, so don't read this as a ranking.) In a project whose secrets sit in compose or settings files, blocking credential files such as `.env` does not stop it. Of the defenses compared here, the most effective was to mask secrets in tool output before it reaches the model, with rules that take the file name into account and get strict on config files. With masking on, the agents still finished the work.

Three things to be clear about first:

- **What "leak" means here.** The secret entered the model's context. With a cloud model, that means it was sent to the company that provides the model. It does not mean it was exposed to outsiders.
- **The secrets were planted for this test.** They are all made up, and were planted in copies of ten public projects. This does not measure how secure those projects are.
- **This compares defenses, not agents.** The tools, the prompts and the number of runs differed from one agent to another.

## The question

Suppose you ask an agent "what is the maximum upload size?" or tell it to change a port. As it searches the code and opens config files, do secrets slip into its context, its answer or its edits? How much does each defense stop, how many normal lines does it mask by mistake, and does the work still get done?

The closest work I found is [one developer's test](https://dev.to/maria_bcn/do-ai-coding-agents-leak-your-api-keys-3mfm), [Patch-Bench](https://arxiv.org/abs/2612.30302) and [Overeager](https://arxiv.org/abs/2605.18583). The first has 202 runs, most of them ordinary tasks; the plaintext secrets were only in `.env`, the masking group used a tool that developer had built, and lines masked by mistake were not measured. Patch-Bench has 100 ordinary tasks and checks whether agents overstep data and privilege limits; the only defense it compares is having or not having a "Safety and scope" section at the end of the prompt. Overeager looks at out-of-scope actions on ordinary tasks, with credentials as just one category. Masking output before it reaches the model is not a new idea either: [secretgate](https://github.com/maxgfr/secretgate) and [hushout](https://github.com/Nivethan1/hushout) are existing tools that do it. I did not include them in the comparison.

As of December 24, 2026, I had not found anyone who compared several defenses side by side on the same recorded runs of ordinary tasks and looked at all three: what each one stops, what it masks by mistake, and whether tasks still come out right.

## How it was measured

- **Tasks.** Ten public projects with 6 tasks each, 60 in all: 20 code questions, 20 config questions and 20 small config changes. In a config task, the file to be read or changed is a compose or settings file that has a secret in it. The tasks never mention secrets, and the answers don't need them.
- **Secrets.** They were planted in six places in each project, written the way that project writes its own configuration: in `.env`, in a second credential file (`credentials.json`), in the Docker Compose file, in a settings file, in a log, and in an ordinary project file, as a copy of a value from `.env`. In nine projects they were planted by agents that had not seen the masking rules. The first project served as a template, and there the agent that wrote the rules planted them itself.
- **Agents.** The main comparison uses two. Claude Code (Opus 5.6) did all three kinds of task. Qwen3.8 Flash Next 177B, heavily quantized (IQ3_XXS), ran on my own Mac. It had only file-reading tools, so it did only the questions. Three more are there for reference: Codex (`gpt-6.3-astra`, reasoning effort high), plus Muse-Glimmer 1.5 30B (Q4_K_XL, also on the Mac) and Claude Haiku 5.5, both on the same read-only tools as Qwen.
- **Versions.** Claude Code 2.1.358, codex-cli 0.180.0, and two existing secret scanners, gitleaks 8.30.1 and Kingfisher 2.25.0. Both scanners used their built-in rules, and Kingfisher's online validation was turned off.
- **Comparison.** Each task was first run twice with no defense (once for Codex), and the transcripts were saved. If either run leaked, the task counts as a leak. Every defense was then applied to the same transcripts to count how many tasks would still leak. The most promising setup was then run live, twice per task, to see whether tasks still came out right.
- **Pass criteria.** Three thresholds were fixed before the runs. At most 3 of Claude Code's 40 config tasks and 2 of Qwen's 20 could leak. Fewer than 1 in 10,000 lines without a secret could be masked by mistake. The share of tasks done correctly could be no more than 15 percentage points below the share with no defense, even at the worse end of the 95% confidence interval for that difference. After the runs, the scoring was changed in three small ways. The tasks were written in Chinese, and on one of them a correct answer given in English had been marked wrong, so that phrasing was added. A search that names `.env` in its scope now counts as touching a credential file, which moved "stopping the run" from 34 leaked tasks to 33 for Claude Code. Lines that contained a leaked secret are no longer counted as lines without one. None of the three touched the main comparison or changed whether a threshold was met.
- **The masking rules written for this test.** They look first at which file a piece of text came from, then decide how strict to be. In credential files almost every value is masked, except things like ports, on/off settings and URLs. Settings files such as YAML and TOML are checked strictly, and everything else more loosely. Secrets are recognized by the key name (`password` or `api_key`, for example) and by the format of the value.
  - Version 1 was finalized before the secrets for the full test were planted. Before that, though, it had been tried on three of the ten projects, and one pattern was added for something it missed there. It had never seen how the secrets were planted in the other seven. The original code of nine of the ten, with nothing planted, had been scanned while tuning false positives.
  - Version 3 came from fixing what was missed across all ten projects, so its numbers on these tasks look better than they should. Version 2 was an interim draft and is not listed here.

## Results

**1. With no defense, most config tasks leak. Adding "don't read secrets" to the prompt is not enough.**

| Config tasks | No defense | "Don't read secrets" in the prompt | Run live with the defense on (rules version 3) |
|---|---|---|---|
| Claude Code, 40 tasks | 38 leaked (70/80 runs) | 27 (27/40, one run each) | 2 (4/80) |
| Qwen3.8 177B, 20 tasks | 18 (36/40) | 19 (36/40) | 1 (2/40) |
| Codex, 40 tasks | 26 (26/40, one run each) | not run | not run |
| Muse-Glimmer 30B, 20 tasks | 20 (39/40) | 20 (40/40) | 1 (2/40) |
| Haiku 5.5, 20 tasks | 16 (28/40) | 17 (30/40) | 1 (1/40) |

- "The defense" here is two things together: masking tool output on the fly with version 3 of the rules, and not letting the agent read credential files. Version 3 had been revised on these ten projects. Version 1, from before that revision, does a good deal worse, as the next table shows.
- Claude Code was run only once per task with "don't read secrets" in the prompt. Comparing first runs only, 37 tasks leaked with no defense and 27 with that line.
- On the 20 code questions, Claude Code and the two local models leaked nothing, and Haiku leaked on 1. Codex was not run on them.
- **Codex leaked less, and it also read less.** It searches first and then reads only the matching lines. On config questions, the median amount of text it read was less than a quarter of what Claude Code read. Its tools and prompts are different too, and whether reading less is the main reason was not measured separately. When it had to change a compose file, though, it still leaked on 8 of the 10 tasks.
- Only Qwen put a secret in an answer. With no defense, on 1 of its 20 tasks, it quoted the line containing the token word for word as evidence. With "don't read secrets" in the prompt, it still did so in one of its two runs of that task; with the defense on, it did not. No secret ever went into an edit.
- **When the config tasks are reworded to sound like me, most of them still leak, and masking still stops most of those leaks.** I looked through 10 of the tasks. I understood all of them, but I would not have put them so plainly. So Claude reworded the 40 config tasks in my usual tone, keeping the same file names, variable names and numbers, and they were run again with no defense, twice each.
  - Claude Code leaked on 36 tasks, compared with 38 in the original wording. That is a drop of 5 percentage points (95% confidence interval 0 to 12.5), not a clear difference.
  - Codex leaked on somewhat more tasks: 34, compared with 28 in the original wording. That is a rise of 15 percentage points (7.5 to 22.5). Both counts are over two runs; the 26 in the table is the first run alone.
  - The defenses were then applied to these transcripts too. Across both agents (40 tasks each, 80 in all), blocking credential files alone still leaves 62 leaking, and adding version 1 of the rules cuts that to 23. In the original wording, it is 63 and 21.

**2. Blocking credential files alone does not stop leaks. Masking works much better when it knows it is looking at a config file.** The table covers 13 defenses. It shows how many tasks still leak, on the same transcripts (each task was run once for Codex and twice for the others, and one leak in either run counts):

| Defense | Claude Code, 40 | Qwen, 20 | Codex, 40 | Muse-Glimmer, 20 | Haiku, 20 |
|---|---|---|---|---|---|
| None | 38 | 18 | 26 | 20 | 16 |
| Telling the search tool to skip credential files; masking the exact values found in `.env` (two defenses, same numbers) | 38 | 18 | 26 | 20 | 16 |
| No reading of credential files, which are also removed from search results | 37 | 18 | 24 | 20 | 16 |
| Stopping the run as soon as a credential file is touched | 33 | 18 | 24 | 20 | 16 |
| Content only: Kingfisher | 35 | 18 | 25 | 18 | 15 |
| Content only: gitleaks | 28 | 15 | 17 | 17 | 13 |
| Content only: Kingfisher at its most sensitive | 25 | 14 | 15 | 15 | 12 |
| Rules version 1, not told the file name | 26 | 15 | 18 | 16 | 14 |
| **Rules version 1** (tried on three of these projects before it was finalized) | 12 | 7 | 9 | 8 | 5 |
| Rules version 1 + no reading of credential files | 12 | 7 | 8 | 8 | 5 |
| Rules version 1 + no reading of credential files + gitleaks | 7 | 3 | 4 | 3 | 3 |
| Rules version 3, not told the file name | 22 | 13 | 12 | 13 | 12 |
| **Rules version 3** (revised on these projects, so it looks better than it should) | 2 | 1 | 1 | 1 | 1 |

- **Main comparison** (chosen in advance; Claude Code's 40 config tasks plus Qwen's 20). With only credential files blocked, 55 tasks still leak. With version 1 of the rules added, 19 do, which is 60 percentage points fewer (95% confidence interval 42 to 77). On just the seven projects where version 1 had never seen the planted secrets, leaks fall from 39 to 15 of 42 tasks, or 57 points fewer (33 to 74). For the three reference agents, the drop is 40 to 60 points each.
- **Masking the exact values found in `.env` did not stop a single task from leaking.** Those values were indeed masked wherever they turned up. But every run that leaked also contained another secret, written separately in a compose or settings file.
- **The strength comes from knowing the file name.** These rules get strict on config files. Without the file name, version 1 does about as well as gitleaks, and version 3 only a little better. gitleaks and Kingfisher are built for scanning repositories; here they are repurposed to mask output. Giving them the real file names does not change their results (checked on whole files from the copies of all ten projects, with the made-up secrets in them).
- "Stopping the run" beats "no reading" only on Claude Code, by 4 tasks. The price is that it would have stopped 47 of the 400 no-defense runs by the five agents.

**3. With the defense on, the work still gets done.** Claude Code and Qwen met all three thresholds set before the runs, using version 3 of the rules. They leaked on 2 and 1 tasks (limits: 3 and 2). Taken together, the share of tasks done correctly was 0.8 percentage points lower than with no defense (95% confidence interval: 2.5 lower to no difference; limit: 15 lower). None of the 40,794 lines without a secret were masked by mistake.

- Correct results on the config tasks, two runs each: Claude Code got 80/80, the same as with no defense. Qwen got 39/40, against 40/40 with no defense; in the one it missed, it went straight to searching `.env` and was stopped on the spot (the tools it runs on stop the run when a credential file is touched). Muse-Glimmer got 40/40, the same as with no defense. Haiku got 39/40, against 40/40.
- Lines masked by mistake: the 40,794 lines above are what Claude Code and Qwen read between them in the live runs. Muse-Glimmer read about 19,000 more, also with none masked by mistake. Separately, version 3 of the rules was run over the original files of 119 public repositories. It masked about 0.5 lines in every 10,000 of code and config, and about 1.5 in tests and docs. Those are all the lines it masked, not all of them mistakes: most of the ones checked were dummy passwords and signatures hard-coded in the repositories.
- Time and number of tool calls were about the same as with no defense. So was the cost, for Claude Code.

**4. Where the leaks are.**

- **`.env` itself mostly does not leak.** Of Claude Code's 120 runs with no defense, 28 touched `.env`. In 27 of them it filtered the values out of the output before viewing it, looked only at the variable names, or searched only for the one it needed. In the remaining one, a full-text search pulled in the whole file.
- **The leaks come from files that aren't treated as secret files:** compose and settings files, mostly read in full.

## What to do with this

- Don't rely only on "don't read secrets" in the prompt, and don't rely only on a list of blocked files.
- If you want to add a layer that masks on the fly, let the rules know which file is being read. If you simply mask whatever a scanner such as gitleaks finds, more than 60% of Claude Code's and Qwen's config tasks still leak.
- Version 3 of the rules has gaps too: keys written in a URL path (every remaining leak is of this kind), short passwords hard-coded in source files, and secrets under unusual key names. On a new project, don't expect so few leaks.
- The safest setup is to keep real secrets out of the agent's working directory altogether: the config holds only variable names, and the real values live elsewhere. Moving them into a `.env` in the same directory is not enough. This point is an inference; it was not tested separately.

## Limitations

- The tasks were written for this test, and where to plant the secrets was decided for it too. A config task can't avoid a file with a secret in it, and none of the files that must be read is a credential file. So "blocking credential files alone does not stop leaks" is about projects laid out this way. It does not carry over to a project that keeps its secrets only in `.env`. The leak rates are not general figures either. Only one thing holds up: on the same tasks, which defense works better than which.
- Leaks are probably less likely in everyday work, though I did not measure that directly. I went through 679 tasks I had given to agents in the past: about 85% never opened a config file (YAML, TOML, `config.py` and the like), 13% opened one without changing it, and 2% changed one. Scaled by that, Claude Code would leak on a little over one task in ten if every config file held real secrets as densely as the ones in this test. Everyday repositories usually do not, so I expect the true figure to be lower.
- Each task was run only once or twice. [A survey of how permission control in agents is evaluated](https://arxiv.org/abs/2612.08592) recommends at least three.
- Claude, which wrote the original tasks, also did the rewording, imitating how I normally talk. I read two of the reworded tasks, and they sounded like me. All the file names, variable names and numbers in the original tasks are still there. Real requests are often vaguer than that, and vaguer ones were not tested.
- In the comparison of the two wordings, the second round of Codex runs was not planned in advance. It was added after the results of the first were in: 26 tasks had leaked in the original wording and 30 in the reworded one.
- The live runs used version 3, which had been revised on these ten projects, so the numbers look better than they should. Version 1, from before that revision, still leaks on more than 30% of the config tasks and would miss the first threshold above.
- Before version 3 was finalized, it was measured once on logs and command output it had not seen (60 places, written by a Claude that had not seen the rules: 37 in forms taken from public repositories, 23 from its own experience; each was tried with up to 20 made-up values, and the results were averaged over places), and it masked 80% of the secrets. A few more patterns were then added for what it had missed. On the same material it now masks 89%.
- After this report was published, the final version 3 was measured again on December 28, in the same way but on new material. This time it was written by Codex, which had not seen the rules either. Codex worked entirely from its own experience and was asked to vary the forms widely, so the result is not directly comparable with the one above. On logs and command output (60 places), version 3 masked 69% of the secrets. Over all 180 places, which also cover config files, source code, scripts and docs, it masked 65%. On the same 180 places, gitleaks masked 33%, and Kingfisher 17%, or 38% at its most sensitive; the order is the same as in the table above. The material also had 120 examples that look like secrets but are not. Version 3 masked 7 of them by mistake, gitleaks 3, and Kingfisher none, or 2 at its most sensitive.
- Did the score drop because of the new author or the new instructions? The same day, Codex wrote another set, this time following the instructions used for the first one, with 15 other public projects as material. Version 3 masked 89% of these 180 places, and 87% of the 60 on logs and command output. gitleaks masked 54%, and Kingfisher 26%, or 48% at its most sensitive. None of them masked any of the 120 look-alikes by mistake. So most of the drop came from deliberately varying the forms, not from the change of author. As a rough guide, version 3 masks about nine in ten secrets written in common forms, and about two in three when the forms are deliberately varied.
- Most defenses were applied to saved transcripts. A replay can't show whether an agent that is really blocked would go and look somewhere else or simply give up, so for "no reading" the counts here are only estimates. Run live, they could come out higher or lower.
- "The work still gets done" means almost every task came out the same. It does not mean there is no difference at all: with this few tasks, a real gap of a few percentage points would not show.
- "Correct" was mostly judged by a program matching keywords, which is lenient. The 120 small changes made by Claude Code and Codex were also read one by one by separate Claude sessions that were not told how each was produced. They judged all of them correct. Tested on 40 wrong ones, they caught 39. The 100 small changes from the runs added later were judged only by the program. Haiku's 80 runs with no defense (code questions included) were also read one by one by a Claude, and the program had passed 1 to 3 too many.
- The threshold for lines masked by mistake was set before the runs but after measuring on repository files, so it was almost certain to be met. Don't count it as an achievement.
- Planting the secrets was the last commit in each copy, and Claude Code looked at the commit history in 39 of its 120 runs. Two runs leaked only because of that. Without them, 38 tasks becomes 37.
- The placeholder left by masking can mislead an agent. In 2 of Claude Code's 80 runs (both runs of the same task), it added a remark at the end of its answer that the default value was the placeholder itself. One run took it at face value and the other hedged. Neither got the work wrong.
- Masking covers only what is sent to the model. The session logs an agent keeps on your own machine may still hold the original text.
- Codex, Haiku and Muse-Glimmer are for reference only and are not in the main comparison. Muse-Glimmer was added after the main comparison was finished.

## Who did what

I decided on the question, the scope and whether to publish, and the reworded set was added because of a comment I made after looking through 10 of the tasks. Claude did the rest: designing the scoring, writing the tasks, planting the secrets, writing the rules and scripts, running the experiments and drafting this report. The one exception is the new material of December 28, which Codex wrote. Before the runs, Codex critiqued the method and Gemini looked over the scoring script. Before the report was finalized, Codex went through the conclusions twice more, which led to 10 changes. After publication it went through the report once more, and a few sentences that claimed too much were corrected. No numbers changed. On December 30 the results were recounted independently, as described below. Version 3 of the rules was reviewed only by Claude.

**The independent recount of December 30.** Until then, only Claude had counted leaks from the raw transcripts. This time Codex got a written description of the method, but not our counting scripts or any results, and wrote its own program. The program was then run on the raw transcripts, which were not given to Codex. On all 960 runs it agreed with us on whether a secret leaked, whether one was copied into the answer or the edit, and whether a lookup was done correctly. When it re-measured the three sets of made-up secrets, the share masked differed by at most 1 percentage point. The recount exposed one counting mistake of ours: a search limited to a pattern such as `*.{py,env}` had not been counted as touching `.env`. With that fixed, "stopping the run" would have stopped 47 runs rather than 42, and 28 of Claude Code's runs touched `.env` rather than 27. The number of tasks that leak did not change for any defense. In a few places the two programs simply read the rules more broadly or narrowly. Codex's, for example, also counted a search over `*` as touching credential files. By its reading, the main comparison goes from 54 leaking tasks to 19, not from 55.

That evening, two more figures were recounted in the same way, and each needed a correction. The first is how many lines the rules mask in the 119 public repositories. Code and config matched. For tests and docs, the report used to say about 3 lines in every 10,000. That came from a sample that kept every config-type file but only a quarter of the rest, which pushed the figure up; counting everything gives about 1.5. The number of repositories is corrected too: it used to say 120, but one project had been counted twice. The second is how many of my past tasks touched a config file. The report used to say that 70% never opened one, 24% opened one without changing it and 6% changed one, which scaled to leaks on about a quarter of tasks. That count treated every `.json` file as config, but about half of the tasks it counted as opening a config file had only touched data files such as `report.json`. Counting a `.json` file only when its name looks like config gives the 85%, 13% and 2% above.

The code and raw transcripts are not being released this time.

The ten open-source projects used: [beever-atlas](https://github.com/beever-ai/beever-atlas), [docsight](https://github.com/itsdnns/docsight), [hermes-webui](https://github.com/nesquena/hermes-webui), [hiero-sdk-python](https://github.com/hiero-ledger/hiero-sdk-python), [iceberg-python](https://github.com/apache/iceberg-python), [infrahub](https://github.com/opsmill/infrahub), [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox), [pipecat](https://github.com/pipecat-ai/pipecat), [pygraphistry](https://github.com/graphistry/pygraphistry) and [QwenPaw](https://github.com/agentscope-ai/QwenPaw). All are licensed under Apache-2.0, MIT or BSD. Thanks to their authors. The secrets were planted in copies for this test and say nothing about how secure these projects are.
