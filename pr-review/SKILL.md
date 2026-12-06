---
name: pr-review
description: Peer review mode, invoked by the user only (/pr-review <number or URL>). Review a teammate's pull request (GitHub) or merge request (GitLab) in study mode. A short business recall from the linked ticket, a summary of what the author did, then a blind review by Claude (team and framework conventions from a cached index of the project's docs, ADRs and skills; design, architecture and flow of the solution; maintainability, security, performance) confronted with the user's own review, ending in comments in French ready to post.
disable-model-invocation: true
---

# PR review

A peer review of a teammate's pull request (GitHub) or merge request (GitLab), run by the user and Claude in tandem. Claude recalls what the business expects and sums up what the author did. Then both review blind and confront their findings. The output is a set of comments, in French, ready to post. Self-review of one's own branch comes next; the index and *The review* are written to serve it too.

## Principles

- **Business first.** A PR is judged against what the ticket asks, not against what the code seems to aim at. Without a ticket, the user gives the need, or the review states it judged the code alone.
- **Blind, then confronted.** Claude finishes its review before reading the user's, and the user gives theirs before seeing Claude's: neither anchors the other.
- **Evidence over opinion.** Every finding rests on a line of the PR, a rule of the index, or a concrete consequence (a scenario, a query count, an attack). A principle (SOLID, DRY…) names a problem, it does not stand for one. A deduction not checked is labeled « à vérifier » or becomes a question.
- **Few and solid.** What CI enforces (formatter, linters, static analysis) is not reported. A preexisting issue on code the PR does not touch is not reported, unless the PR builds on it or makes it worse. Five verified findings beat twenty guesses: the author reads them all.
- **The PR's scope only.** A suggestion that is a new feature or a wider refactor is a follow-up, not a change request: YAGNI applies to the review too.
- **Nothing leaves without the user.** Posting a comment, approving, requesting changes: only on explicit request, after showing exactly what goes out.

## Study mode

The whole review runs in study mode. At step 1, read the `study` skill (`../study/SKILL.md`, from this skill's folder) and apply it until the end of the review: the user may have a dev in progress in the main checkout, and a review must not move any of it.

Three writes belong to the review and stay allowed: the conventions index (`~/.claude/review-index/`), the blind review in the scratchpad, the comments posted on request (step 9). The mode ends with the review, said in one line.

## Instructions and memory

Read at step 1, then reread before the blind review (step 5) and before the comments (step 8): a long session fades them, and they hold the user's preferences on how to review and how to write.

- **Global**: `~/.claude/CLAUDE.md` and what it imports, and the user's global memory when there is one.
- **Project**: the reviewed repo's memory, `~/.claude/projects/<repo path, / as ->/memory/` (`MEMORY.md`, then the entries relevant to the PR); its `CLAUDE.md`, `.claude/CLAUDE.md` and `CLAUDE.local.md`.
- **The PR's folders**: the `CLAUDE.md` of every folder the PR touches, read on the PR's head: reading through git does not load them.

The memory is not indexed: it changes outside git, so it is read live. A memory entry that contradicts the index or one of its sources: say so, the user decides.

## Reading the PR

- **Platform**: from `git remote get-url origin`, GitHub with `gh`, GitLab with `glab`. The number comes as `123`, `#123`, `!123` or a URL.
- **Metadata**: `gh pr view <n> --json title,body,author,baseRefName,headRefName,headRefOid,commits,files,labels,url,closingIssuesReferences`, `glab mr view <n> -F json`.
- **Code**: `git fetch origin <base> pull/<n>/head` (GitLab: `merge-requests/<n>/head`), then everything on the head commit (`headRefOid`, `sha` on GitLab): `git diff origin/<base>...<head>`, `git show <head>:<path>`, `git grep <symbol> <head>`. The fetch touches neither the working tree nor the branches, and creates no ref.
- **Beyond the diff**: the whole file around a change, the callers of a changed signature, the existing code the PR should reuse or ends up duplicating.
- **CI**: `gh pr checks <n>`, or the MR's pipeline. A red CI is stated in the summary, not diagnosed unless asked.
- **Running** tests or tools on the PR: on request only, in a worktree on the PR's head, following the project's procedure (`study` skill).
- **A big PR** (beyond ~50 files): reviewed area by area, in the order the summary gives. Generated files, lock files and snapshots are skimmed.

## Conventions index

A per-project cache of where the team's conventions live and what they say, so that a review does not reread every doc.

- **Where**: `~/.claude/review-index/<owner>-<repo>.md`, from `templates/index.md`. Personal: never in the reviewed repo, never in this skills repo, since it holds project rules that may be private.
- **Sources**: the agent instructions (`CLAUDE.md`, `AGENTS.md`, `.cursor/rules`…), `CONTRIBUTING`, the dev sections of the README, `docs/` (architecture, conventions, dev journals for the decisions they record), the ADRs (accepted ones count; a superseded one only points to its replacement), the project's skills (`.claude/skills/`), the PR/MR template, the configs of the formatter, linters and static analysis (what they enforce is skipped in review), the framework and its version (`composer.json`, `package.json`…).
- **Content**: the stack and what CI enforces; the sources and what each covers; the rules, one line each, `C<n>`, with their source and section; the ADRs, one line each; the *Non-règles*.
- **Framework conventions** are not copied: Claude knows them. The index holds the version, so the idioms match it, and the project's deviations from the framework's defaults.
- **Build**: at the first review of a repo, from `origin/<base>`. The user validates the rules before their first use: a wrong rule pollutes every review after it.
- **Refresh**: at every review, `git diff --name-only <indexed commit> origin/<base>`, filtered on the sources and the watched globs. Reread only what changed or appeared; update the rules, the commit and the date. If the indexed commit is no longer reachable, rebuild.
- **A cache, not the truth**: before a finding cites `C<n>`, its source is reread, to quote it exactly and catch a stale line. A PR that changes a source (a new ADR, a modified `CLAUDE.md`) is reviewed against its own version, and the change itself is a design point.
- **Learning**: a team convention the user raises and the index lacks becomes a rule. A point the user rejects as « pas une règle chez nous » goes to *Non-règles*, so it is not raised again. Both with the user's go.

## The review

Two analyses, read through the same lenses.

### Static: the conventions

The diff, line by line, against the index rules, the instructions and memory, and the idioms of the framework at its version: where the code sits (layer, folder, kind of class), naming, the framework's tool rather than a hand-made one, migrations (reversible, safe on production volumes), the API contract (doc, status codes, resources), tests (present, at the right level, testing behavior rather than implementation).

### Dynamic: the design

The solution as a whole, against the business need:

- **The flow**: traced in a few lines from the entry point to the side effects (persistence, events, jobs, mails, external calls), failure paths included: an error midway, a retry, two concurrent calls.
- **The fit**: every acceptance criterion covered, the edge cases of the business rule, what the ticket asks and the PR does not do, what the PR does and nobody asked.
- **The architecture**: each responsibility in the right place, the coupling, the direction of the dependencies, consistency with how the codebase already solves the same kind of problem, a simpler way to the same result.
- **The contract**: backward compatibility of the API, the data and the events; the deployment it requires (migration order, data recovery, config).

### Lenses

- **Security**: authorization on every new entry point and on every object loaded from an input (IDOR), input validation, mass assignment, raw queries, secrets, personal data in logs or responses.
- **Performance**: queries in loops (N+1), unbounded reads, indexes for the new filters and sorts, heavy work in the request instead of a job, cache invalidation.
- **Maintainability**: readable without the PR's context, names that say the business, size and cohesion, dead code, a duplicate of something that exists, comments that say why.
- **Principles**: SOLID, KISS, DRY, YAGNI as a vocabulary for a concrete cost (« deux endroits à modifier quand la règle change », « une interface pour une seule implémentation, sans besoin connu »). They pull against each other, DRY against KISS for one: weigh them, do not recite them.

### A finding

`R<n>` · severity · `file:line` on the PR's head · what · why (a rule `C<n>`, a lens, the concrete consequence) · the suggestion, with code when short.

- **Bloquant**: a bug, a security hole, a data loss, a business rule not met, an accepted ADR or a team rule broken.
- **À corriger**: to fix in this PR, though nothing breaks today: maintainability, a performance cost at a real volume, a convention.
- **Suggestion**: better, the author decides.
- **Question**: an intent Claude cannot read in the code: asked, not asserted.
- **Nit**: cosmetic, a few at most, grouped.

Before keeping a finding, check it on the PR's head: the line is there, nothing handles it elsewhere (a middleware, a policy, a listener), the scenario holds. One or two real strengths of the PR are noted too, without flattery.

## Workflow

1. **Init.** Study mode on (*Study mode*), the instructions and memory read, the PR read (*Reading the PR*).
2. **Business recall.** The ticket, found from the PR (description, title, branch name, linked issues): Jira through its MCP, an issue through `gh` or `glab`, the dev journal of the feature when the PR carries one. A few lines: who, which journey, which rule, the acceptance criteria. No ticket: say so, then ask the user for the need or go on with the code alone, stated.
3. **What the author did.** Factual, no judgment: the approach in two or three sentences, the areas touched by layer, the size (files, lines, commits), the CI status, the deployment it implies when visible (migration, config).
4. **Index.** Built or refreshed. Silent when nothing changed, one line when it was updated, the rules shown for validation when it was built.
5. **Claude's review, blind.** The instructions and memory reread first. Written to a scratchpad file (`pr-<n>-review.md`), not printed in the conversation. Claude says it is ready and waits for the user's review.
6. **The user's review.** Notes in the conversation, or comments already on the PR, read through `gh` or `glab`. Claude does not comment on them before step 7.
7. **Confrontation.** Claude's review shown, then a table `Point | Toi | Claude | Verdict`:
   - in both: merged, the best wording kept;
   - Claude's only: the user keeps or drops it;
   - the user's only: checked against the code, then confirmed, nuanced or contested with evidence, never agreed with by default;
   - a disagreement: settled on the code, the user decides.

   The comments of other reviewers already on the PR are read here, so as not to repeat them. The index learns (*Learning*). The user validates the final list.
8. **Comments.** The instructions and memory reread first. In French, addressed to the author, in the register the user uses on the team's PRs:
   - inline, anchored on a line of the diff: the label (`**Bloquant :**`, `**Suggestion :**`…), the problem, its consequence, the suggestion, as a `suggestion` block when it is a direct replacement;
   - a point on a line outside the diff goes to the general comment;
   - the general comment: the summary, what is good, the blocking points, a proposed verdict (approve, request changes, comment) that the user decides.

   About the code, not the person; a question when unsure.
9. **Posting, on request only.** Shown exactly as it will go out, then posted as a draft that the user submits from the UI: a pending review on GitHub (`gh api repos/{owner}/{repo}/pulls/<n>/reviews` without `event`, on the head commit), draft notes on GitLab (`glab api projects/:id/merge_requests/<n>/draft_notes`). GitHub allows one pending review per user: if the user already has one, say so and let them choose. Submitting, approving or requesting changes directly only when the user says so.
10. **End.** Study mode off, said in one line. Nothing in memory: the index carries the conventions, the PR carries the review.

## Boundaries

- Not a fix: a change to the PR goes through its author, or through a worktree on request.
- Personal data from a ticket (names, e-mails) stays out of the comments and the index.
- Self-review of the user's own branch is not covered yet. It will reuse the index and *The review*, without the blind tandem nor the posting.
