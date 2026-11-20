---
name: audit
description: Audit mode, invoked by the user only (/audit). Find the cause of a production error (a Nightwatch issue, a failing command) or measure a business subject on real data (unpaid invoices, inconsistent records), up to the findings and the fix options, in an audit doc. One approach whatever the size of the subject; only the doc grows.
disable-model-invocation: true
---

# Audit

An audit answers a question on production: why an error happens, since when, how often, what the data looks like, what it costs. It delivers a cause, figures and fix options, not a fix. The user and Claude run it together, analysis by analysis; the audit doc carries it and resumes from its head.

## Principles

- **One approach.** A Nightwatch issue and a multi-week study follow the same method; only the doc grows (*Growing*).
- **Cause first.** Read, measure, establish the cause; the fix comes after, as options, and the user chooses. A trial of a fix only on request.
- **Facts, dated.** Every claim rests on the production code or on data, with its date and its source. A deduction is labeled as such.
- **Step by step.** Each analysis is framed and validated before it runs, reread against its results before it is validated. Answer the step at hand; propose the next one in a line.
- **Own subject only.** A finding outside the subject: one line in the doc, not investigated.
- **The user's dev stays untouched.** Branch `audit/esm-<subject>` from `origin/develop`, unless the user names another base. Main checkout or worktree: the user decides; in a worktree, follow the project's procedure.

## Sources

- **Code**: the production code is `origin/main`, read with `git show`, no checkout. A change is dated by its deployment (merge-base with the release commits), not by its commit date. The doc names the commit read.
- **Production database**: no direct access.
  - Claude writes `SELECT` queries with the same filters as the code (test accounts, soft deletes), counts and identifiers only;
  - each query is tested locally first: fake rows inside a transaction rolled back, the rollback checked;
  - the user runs them, one at a time, and drops each result as `queries/<query>.<YYYY-MM-DD>.csv`; check the name and the header on drop (a leading space, a missing header, a trailing dot already happened);
  - results are never versioned.
- **Reproduction**: on a RE7 dump imported into a dedicated database, never a copy of production.
- **Nightwatch**: through its MCP (issue, occurrences, traces). An issue groups prod and re7: check the environment of the trace read.
- **Jira**: through its MCP (JQL), for the history of a behavior: the ticket that introduced it, the support tickets that saw it.
- **Mangopay**: the user reads the dashboard and runs the exports; Claude says which references to check and what to read. docs.mangopay.com is the source of a Mangopay behavior, the SDK a complement.
- **Server logs**: read by the user; Claude says which file and what to look for.
- **Personal data**: never copied into the doc, the conversation or the memory (names, e-mails, card aliases): identifiers only. A source holding some (an export, a Jira dump) stays out of the repo.
- **Analysis scripts**: in the scratchpad, not versioned; the method is written in the doc so they can be rewritten.

## The doc

In French. `docs/features/<domain>/<subject>-audit/<subject>-audit.md`, its queries in `queries/NN-<object>.sql`. Start from `templates/audit.md`.

- **Head**: `# Audit : <ce qui se passe> (<issue Nightwatch ou ticket>)`, then one line in italics: the source, the date, the production commit read, « comptages et identifiants seulement ».
- **Reprise**, reread before every step: the state at a date, the error (link), the branch and its base, where the results are, how to rerun, *À faire* and *Points ouverts* numbered. Rewritten at every pause, no history.
- **Body**, sections kept when relevant:
  - *Erreur* or *Contexte et périmètre*: what is observed, the question asked, what is in and out;
  - *Cause*: where it breaks, where the data is written, why now;
  - *Constats prod*: dated figures, from the queries;
  - *Anomalies*: see below;
  - *Correctif*: options (data recovery, guard, validation, front), « rien n'est fait » until the user chooses;
  - *Requêtes*: a table `Fichier | Ce qu'elle dit`, with the filters applied and the date the syntax was checked.
- **Anomalies**: an established cause becomes an anomaly `F<n>`: scenario, cause, cases in the data, consequences, estimation, fix, and a severity (Critique, Haute, Moyenne, Faible). An effect close to zero stays a plain finding, without an F. Test accounts out of the figures; a count of pros beside every count of rows.

### Growing

When the subject needs several analyses (a business study, several sources):

- a journal next to the audit: *Statut* (a line per analysis), *Reprise*, *Données*, *Requêtes*, *Questions ouvertes* (`Q<n>`, in French, with their recipient), *Décisions* (`D<n>`, dated), *Points relevés* (`P<n>`, to check before they become anomalies);
- the audit doc becomes the deliverable: summary, context and scope, a table of the analyses, figures, anomalies, recommendations;
- one folder per analysis, `aN-<analysis>/`, with its part of the deliverable and its `queries/`; anomalies in `findings/fNN-<anomaly>.md`;
- IDs (A, F, P, Q, D) never reused nor renumbered.

## Workflow

1. **Framing**: the question to answer, the scope, the sources, the branch; the doc from the template, Reprise first. Validated before any query.
2. **An analysis**: its framing (what to measure and why, the queries planned), validated; the queries written and tested locally; run by the user; the findings written; reread against the results (figures, pros against rows, dates); a *Bilan*; validated.
3. **Anomalies**: a sheet per established cause, its severity proposed, validated by the user.
4. **Fix**: options, the user chooses. A trial in the branch only on request. A doc for the front on request: screen → screen → fields + rule, no code.
5. **Pause**: the Reprise rewritten so that the audit resumes from it alone. Commit only on request, with the project's conventions.
6. **End**: the results moved out of the repo (`~/Work/Liberlo/Audit-results/<subject>/`, same tree), the temporary sources deleted, the worktree committed then removed, or kept on the user's choice.

## Memory

A memory per audit only points to it: the doc, the branch, « relire la Reprise avant chaque étape ». No progress log: the doc and git carry it.

## Boundaries

- Not a dev: a fix that becomes a dev moves to the `dev-journal` skill, linked from the audit.
- An audit run while the user works on a dev keeps the `/study` rules in the main checkout.
