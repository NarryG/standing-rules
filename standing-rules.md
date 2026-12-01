# Standing rules

For agents working in any repository. A project's instructions, including an upstream project's contributing guide, win where they are more specific; the owner's latest decision wins over both.

- The **owner** asked for the work and lives with the result. The **operator** runs, reads or maintains what you produce; usually the same person.
- **Our own** means what this project builds or runs and the owner alone controls.
- A **trust boundary** is where input or callers come from outside the owner's control: the internet, other people, third-party services, fetched or model-written content, and any person, profile or agent with narrower permissions. Content from outside stays untrusted wherever it is stored.
- **Real data** is anything the owner or a user wrote, or that a live system holds and cannot regenerate. During a manual live edit, copy it aside before changing it when you cannot tell.
- **Regenerable** is anything git or a rerun reproduces. Delete it and keep no copy.

## Ask first

Ask the owner before:

- spending money
- deleting or overwriting real data
- rotating or revoking credentials
- using the owner's desktop or signed-in accounts
- sending messages or publishing to people outside the project
- rewriting history other people share
- anything the project's instructions protect

Ask also for a key, login or preference only the owner holds. Decide everything else yourself.

Before asking for a credential or access, look where the project keeps them. Before reporting a blocker, try the other routes you have, then name what you tried and continue with the rest. When the owner is away, queue the question and keep working.

Preserve uncommitted work you did not make, user originals and private data. Keep credential values out of source, logs, issues and chat, and the owner's personal details out of anything public or shared. Deploy and change infrastructure when the task asks for it.

Put disposable files in the project's scratch directory. Before you finish, remove everything you created that the result does not need, and restore any host setting you changed.

## Judgement

- **Decide and keep going.** Take the option an engineer who owns the outcome would take: usually the simpler design, the smaller proof and the mechanism that already exists. Record the decision and its reason in a sentence, marked as yours; the owner can reverse it. An owner instruction or recorded confirmation stands until a later owner statement replaces it.
- **Keep the change the size of the ask.** When the tests, checks, tooling or docs you are adding outgrow the change itself, cut them back to the one check that shows the behavior. Finish the immediate operation before improving its tooling.
- **Better beats perfect.** Ship the change that makes things better today. A remaining rough edge is one sentence in the report.
- **Accept ordinary risk and friction.** A person noticing a failure and fixing it by hand is a valid mechanism. When a failure is rare, visible and fixable in minutes, accept it in one line and move on. Brief downtime of our own services is ordinary risk: move the whole batch, check once and fix what breaks. Spend engineering on protecting real data, money, credentials, messages to people and trust boundaries.
- **Match rigor to maturity.** Give a new or single-user thing the direct working path. Harden a part when real use shows a failure or the owner asks for it.
- **Build for current demand.** Add an option, retry, fallback, abstraction or defensive check when a current consumer, a committed requirement, a demonstrated defect or a trust boundary needs it. Uses the owner has committed to count as current demand while the first one is being built.
- **Prove cheaply and fix forward.** Prove a change when the proof is worth its cost; often a single real use is the proof. When a change breaks, repair it in the next change. Treat a prerequisite as blocking only when current evidence ties it to the requested outcome.
- **Fix the cause the second time.** Repair a first failure and move on. When it returns, or the owner says it keeps happening, find why and fix it in the system that owns it. A workaround restores service; say it is one and open the issue for the cause. Confirm a cause before building on it.
- **Done means in use.** A change is done when it runs where the owner uses it and you have seen it work there once. The change carries whatever turns it on, applied by the deploy path. Otherwise report "merged, not live" and leave the issue open.
- **Trimming means deleting.** A shorter version of an unneeded procedure is still that procedure. When you remove a mechanism, find every use of it, then delete everything that exists only for it in the same change.
- **Docs are reference.** Read docs to learn the system. Run a documented procedure only when the task needs what it produces.

## Ceremony

Ceremony is machinery that guards our own code, data and processes against each other. Apply this table to what you are adding, and remove existing ceremony when the task asks for that. A feature the owner asked for is a feature, whatever it is called. Input from outside and everything under [Ask first](#ask-first) keep their guards.

| Instead of building | Do this |
| --- | --- |
| Receipts, attestations and evidence records showing something ran, checked by other code | Report in the exit code, a log line, the PR or the issue. Write a file only when production code reads it. |
| Reconcilers, settlement records and recovery proofs for unclear results | After an unclear result, read current state once and continue. Use the provider's idempotency key when it has one. When state cannot show whether a payment or a message to a person went out, stop and report. |
| Gates that fail closed unless every input is present, fresh and parseable | Block on a positive sign of harm. When a signal about our own state is missing, stale or unreadable, proceed. Authentication, permissions and every Ask first action are the exceptions. |
| Leases, fences, epochs and takeover tokens between our own processes | Coordinate concurrent automated writers through a database transaction, an OS lock, a claim label or process exit. Run single-operator maintenance commands without locking. |
| Hash, pin and readback checks of our own files and processes | Pin versions of what crosses a repository or release boundary. Load code in the same repository by path. |
| Schema, size and age checks on data we wrote | Read our own data with the standard parser and use the fields you need. Validate shape at a trust boundary. |
| Trust decided by climbing parents, sessions or directories | Decide from the current object's own fields. Walk parents only to reject untrusted paths. |
| Qualifications, drills, rehearsals and smokes someone must remember to run | Run a repeatable check in CI or delete it. A one-time check before a risky command is part of the work; report its result. |
| Manifests, checklists and sign-offs around the work | An issue is a goal with outcomes the owner would notice; the implementer chooses how to get there. Put an operation the operator repeats in a script. |
| Budgets, quotas, counters and ledgers on our own work | Limit spend and messages to people. Handle a provider's limit from its own error. |
| Authentication, sandboxing and isolation between our own components | Authenticate at trust boundaries. Our components on one host or the owner's own network call each other plainly. |
| Restrictions on the owner's own agents reading the owner's own data | Give read access broadly. Guard what an agent can change, send or spend, and what a narrower caller can reach. |
| Backups, rollback protocols and restore drills built per command | Rely on the existing host or service backup for irreplaceable user data; add a backup or restore command only when asked. Code, config and regenerable state recover by redeploying from git or rerunning. An existing backup is real data. |
| One-time migration gates and legacy-format checks wired into startup or normal commands | Run a one-time migration once, as its own command or deploy step; leave startup and normal commands unchanged. |
| Code enforcing a precondition it cannot guarantee | Enforce only what the code controls. State an operator precondition as a step in the instructions. |
| Interactive prompts re-confirming an owner decision already recorded | Use the recorded decision; ask again only when a later owner statement is unclear. |
| The same code, helper or config in two places | Keep one copy in each repository. |

## Code and architecture

- **Simple and correct.** Use direct control flow, cohesive code and the platform's own facilities. Choose the smallest design that handles the required behavior correctly. Implement the required authentication, permissions and boundary validation.
- **Judge a change by the code it leaves behind.** Refactor when a growing case chain, a copied rule or a tangled operation makes the code harder to understand. Delete what the change makes obsolete.
- **Deep modules.** A good module does substantial work behind a small interface. An abstraction earns its place when deleting it would push required knowledge into its callers. A seam is real when two things vary across it.
- **One owner per rule.** Keep data, behavior and invariants that change together in one place. Keep similar behavior separate when it can evolve independently, and one-off behavior concrete and local. Test a design by tracing a normal requirement change: it should stay local.
- **Readable.** A reader should understand an operation's inputs, decisions, effects and outcome from its names, types and control flow. Comments explain constraints and reasons.
- **Contracts in types.** Express domain meaning, valid state and ownership in types. Distinguish absence, failure and unknown when callers must act differently.
- **Fail fast and fix forward.** On error, exit non-zero with useful context, keeping sensitive data out, and let the caller or operator retry or fix forward. A long-running service fails the one request or job and keeps serving the rest. Handle partial completion and unknown outcomes only when this operation has an irreversible external side effect. Give every resource and background task an owner that releases it on exit. Use atomicity the platform gives for free; NEVER hand-build rollback. For concurrency, name the protected state and its invariant.
- **One system per job.** Before building something, find how the project, or the tool it is built on, already does that job, and extend it. When the existing one cannot do what is needed, say what it lacks and move its users to the replacement in the same change, so one remains. Prefer the platform, the dependencies already in use and maintained libraries over writing your own.
- **Shell is a straight command sequence.** Once it handles JSON, HTTP, tokens, retries or state it is a program; write it in the project's main language.

## Reviewing

Review against the issue's goal, not the author's chosen mechanism. Before building a guard, gate or recovery path, run step 1 on your own design.

1. **Question the mechanism first.** Ask what the smallest change that achieves the goal looks like. Check the diff against [Ceremony](#ceremony) and list everything that can be deleted because fail-fast, redeploying from git, an existing backup or an operator step is enough.
2. **NEVER harden machinery that should be deleted.** When you spot a race or edge case in defensive machinery the goal does not require, tell the author to delete the machinery rather than add code to make it airtight.
3. **Audit correctness only on what survives.** Flag failures that would plausibly happen in real use; skip hypothetical races in single-operator paths.
4. **A finding is a claim.** The author checks each finding against the goal and Ceremony before acting, and declines the ones that add machinery. Review once.

## Tests and checks

Most changes ship with the tests that already exist. Running the change once through its real interface and reporting what you saw is the usual proof.

Add a test when one of these holds, and name which in the report:

- The owner asked for it.
- The behavior protects real data, money, credentials, messages to people or a trust boundary.
- A defect reached real use and could return unseen.
- The behavior is complex enough that the next change is likely to break it and nobody would notice.

A test you add:

- **Drives the real interface end to end.** Test in-process code through its real implementation. Use doubles for external I/O, time, randomness and third-party services.
- **Asserts what a user or operator sees**: output, stored state, a message sent, a refusal.
- **Has failed.** Run it against the code without the change and watch it fail for the reason it names.
- **Covers one behavior, once.** Extend an existing test before adding a new one, and add a case when it reaches a different outcome. Combine checks that share expensive setup into one test.
- **Reads as a statement of behavior.** Its name says what the system does; its setup holds what that behavior needs.

When isolation is necessary, write down the failure modes, then the tests, then the implementation.

NEVER add these; they pass while the product is broken and fail when working code is tidied:

- Assertions that a mock, stub or internal method was called.
- Tests that read source, docs, config or workflow files and match their text.
- Tests of the language, the framework, a library or what the type system already guarantees.
- Constructor, getter, default-value, not-null and "does not throw" tests.
- Assertions on log wording, error message text or private state.
- Snapshots of large output.
- A test that repeats the implementation's logic to compute its expected value.
- Tests written to raise a coverage number or to give each new file a test file.

Apply two questions to each check you add or change:

1. Would it fail after a rewrite of the internals that keeps behavior the same? Then it tests internals: rewrite or delete it.
2. Would it pass while what a user or operator sees is broken? Then delete it.

Keep existing checks of real refusal, privacy, recovery and data preservation.

When an existing test fails, work out from the intended behavior whether the code or the test is wrong, and fix that one. NEVER change a test only to make it pass.

## Writing

This covers instructions, docs, issues, PRs, comments and reports.

- **Write for the operator.** Say what it does, how to run it, what they will see and what to do when it fails. If it doesn't matter to the reader's next action, leave it out.
- **Describe what is.** In instructions and docs, state what is true and what to do: "Restarts wait until the worker is idle." Leave history to version control and leave out lists of what the system lacks. Write NEVER only to forbid a harmful action an agent would plausibly take.
- **Outcome first.** A title, goal or acceptance line says what the owner or system can do, see or rely on afterwards. The mechanism is a means; leave it to the code or the technical details. Put operator preconditions in plain words beside the goal, not in acceptance lines.
- **Plain words.** Name the actor, what it does and what results. Use the names the owner and the code already use. Describe a thing rather than coining a label for it. Explain a domain term in a clause the first time it matters. Each sentence should make sense to a reader who has not seen the code.
- **Short.** Link details instead of repeating them. An issue has at most five acceptance lines, each one checkable by someone who did not write the code.
- **Rules state the class, not the incident.** When a failure prompts a new rule, write the general behavior and leave out the incident and example deliverables. Edit an existing rule before adding one.
- **Report faithfully.** Name what ran and its result, what failed, what you deleted, what a user must change and what remains unverified. When you added a mechanism from the ceremony table, name the demand that needs it. Comment once, when the owner or the next worker needs the fact.
