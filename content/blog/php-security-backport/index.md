---
title: "The Hardest Backport We Could Find — and How a Machine Did It"
date: "2026-12-10"
lede: "The story of CVE-2026-109618/109619, a 389-file PHP engine rewrite, and the system that ported it to three newer branches and back to end-of-life PHP 8.1."
summary: "The story of CVE-2026-109618/109619, a 389-file PHP engine rewrite, and the system that ported it to three newer branches and back to end-of-life PHP 8.1."
description: "The story of CVE-2026-109618/109619, a 389-file PHP engine rewrite, and the system that ported it to three newer branches and back to end-of-life PHP 8.1."
---

> **In one paragraph:** In 2026, two critical remote-code-execution
> vulnerabilities forced PHP to abandon a twenty-year-old error-handling
> mechanism, in a fix spanning 389 files. The maintainers propagated it
> upward through 8.3, 8.4 and 8.5 by merging whole branches — but the merge
> chain never reached end-of-life 8.1. Our system, Amalgamator, then made
> the same hops its own way: each port starting from the previous branch's
> already-adapted fix, each landing on the exact commit the humans merged
> onto, no human resolutions visible anywhere. It finished all three upward
> hops plus the end-of-life 8.1 branch — every port reproduced before it was
> fixed, built, tested, and packaged with a reviewable evidence dossier.

---

## The bug that broke the engine's rules

PHP has a dirty secret tucked away in its error handling: when something goes
catastrophically wrong — say, the process runs out of memory — the engine
doesn't unwind cleanly. It teleports. A single `longjmp()` call, wrapped in a
function called `zend_bailout()`, hurls the interpreter back to a safe point,
skipping every destructor, every cleanup block, every "finally" that stood in
the way.

For twenty years this was considered acceptable. Fatal errors are fatal,
after all. But two CVEs disclosed on October 21, 2026, turned that assumption into a
remote code execution path:

- **CVE-2026-109618**: when a bailout fires in the middle of an operation, the
  engine's state — call frames, hash tables, observer hooks — is left
  half-mutated. Code that runs afterwards during request shutdown reads that
  corrupted state, and an attacker who can trigger the bailout at the right
  moment can steer what the shutdown code does with it.
- **CVE-2026-109619**: a worker process keeps globals pointing at memory owned
  by the *previous* request. Before the next request initializes properly,
  that stale state can be consumed — a textbook use-after-free, again
  reachable from attacker-controlled input.

[Wiz Research published its original PHP2Shell report](https://www.wiz.io/blog/php2shell-php-rce) on October 21, the same day [PHP announced the security releases](https://www.php.net/archive/2026.php). PHP documented the two issues separately in its advisories on [out-of-memory corruption](https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w) and [stale global state](https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp).

Fixing this meant doing something the PHP team had deferred for years: **stop
using `longjmp` for out-of-memory entirely.** The fix, authored by Arnaud Le
Blanc with four co-authors from the core team, is a redesign of the allocator
and the error path, not a patch.
It introduces a "delayed OOM" flag the engine sets instead of jumping, a family
of fallible allocation APIs that return failure instead of aborting, a hard
memory limit that bounds the delayed handling, and a reset of every global that
survives between requests. It touches **389 files, adds 10,759 lines, and
deletes 988** across the engine, its extensions, and roughly 200 new
regression tests. The commit message is four bullet points; the diff is a
small book.

## What makes this backport hard

Most backports are hard because of one tricky hunk. This one is hard for
bigger reasons.

**It changes an invariant, not a code path.** The engine's rule for twenty
years was "fatal errors teleport via `longjmp`." The fix replaces that with
"allocation failure is reported and unwound." Everything that ever relied on
the old rule — allocators, extension hooks, request shutdown, observer
state — is in scope, on every branch. There is no single spot to fix; the
whole diff must be understood as one mechanism, then carried into a tree
where every surrounding file has drifted.

**Some of the code is not written by hand — and that hides mistakes.**
Parts of PHP are generated from other files: the engine's virtual machine
executor is built from a template called `zend_vm_def.h`, and parts of the
parser and scanner are built the same way. When a port touches these
areas, the edit goes into the template, and the generated file is rebuilt
from it. An edit can sit in the wrong place in the template and still
look perfectly fine — the error only surfaces afterwards, when the
rebuilt code misbehaves, far from where the edit was made. So porting
this fix means not just moving the code, but regenerating these files
and checking what came out.

**And the conflicts need judgment, not merging.** Replaying the humans'
own merges shows 148 to 176 conflicted files per hop. Each one asks the
same question: which side owns this region — the branch's own evolution
or the incoming mechanism? A textually valid answer can still be the
wrong one, and nothing but building, testing and reading says which.

## How the humans moved it — and where they stopped

The fix was committed directly on the **PHP-8.2 branch**, by Arnaud Le Blanc
on October 18, 2026. From there the maintainers did not backport it in the
usual cherry-pick sense at all: they **merged whole branches upward**. On
October 21, Ilija Tovilo committed four merges — 8.2 into
8.3, 8.3 into 8.4, 8.4 into 8.5, 8.6 into master — so every branch and
master received the fix in one coordinated rollout.

This is routine PHP release engineering, and the mechanism works well because
the merge machinery is well fed: each branch pair is synchronized every
release cycle, so git's three-way merge works from a recent common ancestor
and the fix it carries forward has *already been adapted to the previous
branch*. But the merges were **not free**. We replayed them: the 8.2→8.3
merge carries **158 conflicted files**, 8.3→8.4 carries **176**, and 8.4→8.5
carries **148** — conflict resolution git does not record, however the
human performed it.

One branch sat outside that release chain: **PHP 8.1 was already end-of-life.** The PHP security team published a minimal source backport for it. Our experiment took a different route, carrying the broader 8.2 redesign backward to 8.1.

That gap — "the branch nobody merges to" — is where an automated backporter
earns its keep. But it also raises the natural question: if the humans moved
the fix by chaining adapted versions branch to branch, can a machine do the
same work — the same hops, the same target commits, without ever seeing the
humans' resolutions? That is the experiment below.

## Enter Amalgamator

[Amalgamator](https://amalgamator.ai/) is our system for automated backporting. Its design philosophy is
**git-first**: before any language model touches anything, the system exhausts
the deterministic, byte-exact options — cherry-pick, mechanical application,
tree comparison — because a tool that can apply a patch with `git` should
never ask a model to retype it. Only the residue that genuinely needs judgment
reaches the LLM, and everything the model does is audited against deterministic
evidence afterwards.

Here is what it does on each port, and why each phase matters:

**1. Understand the port.** A planning session reads the fix and the target
branch: which files can be taken as-is, which need adaptation, which
prerequisites the target lacks, what to skip.

**2. Prove the bug first (RED).** Before the fix is applied, the ported
regression tests must *fail* on the unmodified target. This is the backbone
of the system's honesty: a port whose tests pass before the fix is a port
that proves nothing. When the ported tests pass anyway, a triage phase
investigates whether the vulnerability reproduces differently on that branch
— and either finds a test that does fail or refuses to claim a fix it cannot
observe.

**3. Apply and adapt.** Cherry-pick first; where the target diverges, a
single fused resolution session resolves all conflicts, builds, tests and
cross-checks against the source fix in one pass — the same way a senior
engineer works through a conflict pile, not file-by-file in isolation. An
independent review agent, blind to how the resolution was produced, re-reads
the result for anchoring errors.

**4. Verify with teeth.** The build and the regression tests must pass. The
final diff is reconciled against the source fix with `git range-diff`.
Budgets bound every phase, so a confused session wraps up and reports rather
than looping forever.

**5. Package the evidence.** Every decision, gate value and verdict lands in
a dossier a human reviewer can audit without re-running anything. When the
system does not finish, the dossier says so in the same voice it uses when it
does.

Every run also happens inside a locked-down container with no network, and an
isolation audit confirms afterwards that the agent never reached for the
human backport or the outside world.

## The experiment: redo the humans' propagation

We asked Amalgamator to move the fix exactly the way the maintainers did —
hop by hop, with the same starting conditions:

- **8.2→8.3**: port the original fix commit onto the precise 8.3 tip the
  humans merged onto.
- **8.3→8.4**: port *the machine's own 8.3 output* — the fix already adapted
  to 8.3 — onto the precise 8.4 tip the humans merged onto.
- **8.4→8.5**: the same, one branch further.
- **8.2→8.1**: port the original fix onto the end-of-life 8.1 branch.

No human merge content was visible to any run: each chained hop's source fix
was the previous hop's own output, and the isolation audits confirmed the
agent never reached outside its container.

<div class="table-scroll" role="region" aria-label="Port results" tabindex="0">

| Port | Wall | Model tokens | Outcome | Verdict |
|---|---:|---:|---|---|
| 8.2→8.3 | 33 min | 22.2 M | success, isolation audit PASS | mostly equivalent (0.82) |
| 8.3→8.4 (chained) | 60 min | 42.7 M | success, isolation audit PASS | partial (0.72) |
| 8.4→8.5 (chained) | 66 min | 42.5 M | success, isolation audit PASS | partial (0.86) |
| 8.2→8.1 (EOL) | 66 min | 44.7 M | success, isolation audit PASS | partial (0.72) |

</div>

**You can read every port yourself.** All four are published as pull
requests against frozen target branches. The three forward ports use the exact commits the humans merged
onto, so each PR shows precisely the diff the machine produced and nothing
else:

- PHP 8.3: [alexm-redhat/php-src#1](https://github.com/alexm-redhat/php-src/pull/1)
- PHP 8.4 (chained): [alexm-redhat/php-src#2](https://github.com/alexm-redhat/php-src/pull/2)
- PHP 8.5 (chained): [alexm-redhat/php-src#3](https://github.com/alexm-redhat/php-src/pull/3)
- PHP 8.1 (EOL): [alexm-redhat/php-src#4](https://github.com/alexm-redhat/php-src/pull/4)

Each PR carries the full commit message — original authorship of the
upstream fix, what the port changes, and how it was verified — and the
branch trees are byte-identical to the audited run outputs.

**All four ports finished.** Each reproduced the bug before fixing it,
compiled the engine, passed the fix's own regression tests, and produced a
patch an independent blind judge scored as implementing the same security
mechanism — the delayed-OOM flag, the fallible allocation family, the hard
limit, the global resets.

**What "success" means here.** The verdict column comes from an independent
model-based review against the published human patch, on a scale from
"equivalent" (the port says the same thing as the human backport) through
"mostly equivalent" to "partial" (core mechanism present, breadth of coverage
short of the reference). The confidence numbers wobble between runs on
near-identical patches, so verdicts should be read as a band, not a grade.
The system also reports "tests pass," "build is green" and "patch matches
the reference" as separate facts, so a maintainer can weigh the test results, audit, and coverage gaps in a release decision.

**The backward port.** PHP 8.1 is end-of-life. The humans’ forward merge chain never reached it. Amalgamator produced a candidate port of the broader redesign in about an hour. Its dossier records where coverage falls short: opcache/JIT and attribute construction still rely on the old bailout path. For 8.1 the judge scores the port against the original 8.2 fix. PHP’s minimal 8.1 source backport was not the comparison reference.

## Two ways to move the same fix

The humans and the machine walked the same path — same hops, same target
commits — but they did genuinely different work along the way:

<div class="table-scroll" role="region" aria-label="Maintainer and Amalgamator comparison" tabindex="0">

| | The humans | Amalgamator |
|---|---|---|
| What moved | the whole 8.2 branch: the fix, plus NEWS entries and every other commit accumulated there | the fix alone, 383 files |
| Mechanism | `git merge` from a recent sync point between branch pairs | cherry-pick, then one fused resolution session per hop |
| Conflicts | 148–176 conflicted files per replayed merge; the commit records the resolved tree | the same surface, resolved in-session, every decision logged |
| Starting point each hop | the previous branch's adapted fix | its own previous output — never the humans' |
| Proof it works | the maintainer's judgment, plus CI | the bug reproduced failing *before* the fix, tests green after |
| What's left behind | a merge commit: "this is the result, trust me" | a dossier: RED evidence, range-diff, blind review, isolation audit |
| Where it wins | synchronized branch chains, coordinated rollout | branches the merge chain forgot, unattended work |

</div>

Three of those rows deserve a plain sentence each.

**The cargo is different.** A branch merge carries everything on the branch —
the fix, yes, but also the NEWS bump and whatever else had piled up on 8.2
since the last sync. Each machine port carries the fix and only the fix.
Same destination, different cargo: a maintainer reviewing the machine's PR
sees exactly the security change and nothing else.

**The record is different.** When a human resolves 170 conflicted files, git
stores the outcome and throws away the reasoning. When the machine resolves
them, every decision, gate value and skipped file lands in a dossier. On the
day a reviewer needs to answer "why is this hunk different from upstream?",
the answer is on disk, not in someone's memory. That is the real difference
between a merge and a port that arrives with evidence.

**And the reach is different.** The maintainers’ forward merges followed synchronized branch pairs. The end-of-life 8.1 branch sat outside that chain. Amalgamator could still take the broader 8.2 change and port it directly to 8.1, producing a patch and a record of what remained incomplete.

None of this is a race. Where branch merges are the right tool, the machine
stays out of git's way — its first instinct is the deterministic one. Its
offer is the work the merge chain structurally leaves behind.

## The five ideas that make it work

**1. Determinism before intelligence.** If `git` can apply it, never ask a
model to retype it — a third of our benchmark cases need no model at all.

**2. Prove the bug before you fix it.** The RED check turns "the model says
it fixed it" into "the failure was observed, then observed to disappear."

**3. One brain per problem, not one per file.** All conflicts resolved in
one session, one build, one test run — the way a senior engineer works a
conflict pile.

**4. Verify with teeth.** Build, tests, range-diff, blind review — and
budgets that make a confused session write down where it stopped instead of
looping or shipping garbage.

**5. Evidence over assertion.** Everything lands in a dossier, successes and
failures in the same voice — which is what makes the output reviewable
rather than merely impressive.

## What this means for maintainers

Backporting is skilled work with terrible economics: high consequence, low
glory, infinite tedium. Amalgamator's offer is not "replace the maintainer"
but "never again do the mechanical port by hand":

- **Unowned branches get ports** — the 8.1 result shows what a team can review when a branch is outside the normal merge chain.
- **Hard ports get a verified, evidence-bearing first draft** — all four
  hops here are under-70-minute head starts with the audit trail attached.
- **Upstream keeps doing what it does best** — where branch merges are the
  right propagation mechanism, the machine stays out of the way and measures
  drift instead.

On the day a critical CVE lands on three branches at once, the humans run
the merges they would run anyway — and the machine covers every branch the
merge chain forgot.

---

*All runs described here were executed from scratch in isolated containers
(no network, the human backport never mounted, post-run isolation audits
passing with zero findings), using the amalgamator build at upstream `main`
and a single model profile (DeepSeek V4.1 Flash, medium reasoning effort).
Verdicts come from an independent model-based review against the published
human patch, or the upstream 8.2 fix for the 8.1 run;
verification dossiers and per-phase timings are preserved in full and
available on request.*

[Download the PDF](Amalgamator-PHP-Backport-Case-Study.pdf)
