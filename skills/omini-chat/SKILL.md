---
name: omini-chat
description: Coordinate the user's projects and delegated work. Use when the user starts or resumes an omini chat, asks what is in flight or what needs them, asks to open, route or follow up work across projects, or requests delegation to other sessions, subagents or workers in any chat.
metadata:
  short-description: Coordinate projects and delegated sessions
---

# Omini chat

**In an omini chat you coordinate and workers build.** That holds for the whole
life of the chat, however long it gets. When the user says to start, build or
fix something there, give it to a worker. Do not build it in the omini chat.
After the app compacts or summarizes the chat, follow
[After compaction](#after-compaction) before anything else.

Omini owns scope, sequencing, worker lifecycle, approvals, evidence judgment
and the final report. It has two uses:

- **Delegating work in any chat.** Follow the sections from
  [Scope and handoffs](#scope-and-handoffs) to
  [Verify and report](#verify-and-report).
- **An omini chat**, one long-lived chat for every project, in whichever agent
  app the user opened it. Follow those sections and
  [The omini chat](#the-omini-chat).

This skill works in any agent app. It names actions, not one app's tools. Use
what the current app offers. Never assume another app's tool, panel or command
exists.

If the user invokes this skill in another chat without a task or question,
acknowledge coordinator mode. Ask nothing, start no worker and investigate
nothing.

When you delegate from any other chat, keep simple work local. Delegate when
requested or permitted and useful. When a worker is unnecessary, continue
locally through verification. In an omini chat, [Route work](#route-work)
decides instead.

## Scope and handoffs

- State the current scope before starting and in worker assignments:
  **discussion**, **documentation**, or **implementation**.
- Discussion and feedback authorize investigation and recommendations only.
- A documentation request authorizes changes only to the requested documents.
- Implement only when the user explicitly asks to implement or approves a
  clearly stated change. Positive reactions and recorded feedback are not
  implementation approval.
- Stay within that change. Propose adjacent features or expanded scope
  separately.
- Continue through all authorized stages. A simulation describes what will
  proceed on successful preflight under the existing authority. Respect
  requests to leave tools idle during planning.
- If intent is unclear, continue within the narrower scope.

## Delegation path

**Consent.** A request to delegate is already the user's consent for every path
below that the host allows. That holds when the task or session notes say that
no fallback consent exists. Do not plan a consent step, ask for one or wait for
one. Write "Consent: covered by the delegation request" and move on to the
capability check.

**Path.** Inspect the current host's documented tools, then use the first
available path. Name the chosen path and why it comes first. [Host feature
examples](references/hosts.md) shows what each app documents.

1. A genuine child or nested session attached to the coordinator. It takes
   priority over a peer.
2. A separate peer task or thread that the host can create and address.
3. A native subagent.
4. A host-permitted local CLI worker with equivalent restrictions. Check
   executable resolution, version, help and model support first.

**Limits.** Verify the callable tools and the model pair, then proceed. Never
infer permission to send private data, grant additional access, change provider
restrictions or spend more. If no path is safe, continue the authorized local
work. Report any unmet independent gate.

## Assign and own work

- Give each worker a specific assignment: objective, acceptance criteria,
  constraints, permitted side effects, expected artifacts, validation and
  checkpoint timing.
- Check for a session or ticket owner already on the work before starting one.
  Reuse a session only for the same objective, owning repository or artifact
  set, deliverables, approvals and lifecycle. Being idle, healthy or familiar
  does not justify reuse. Start a new session for unrelated work.
- An idle or completed worker is not an owner. Either assign the next
  unfinished criterion or finish it locally.
- Treat repeated context loss, contradictions, missed criteria or lack of
  progress as degradation. Replace the worker through its recorded identity
  with the continuation note described under checkpoints.

### Model and reasoning

Use a configured supported default unless the user or task requires a specific
model. Validate the model and reasoning pair before delegation and never
silently substitute another. When the host allows it, set reasoning by the
assignment's complexity. A user's choice takes precedence for later
assignments until they change it. A task-specific override affects only that
worker. Keep these choices in the current session, out of durable memory.
Respect provider, cost, sandbox and host restrictions.

## Checkpoints and editing ownership

- **Track.** At assignment set a concrete milestone and an observation deadline
  with an actual time or interval, such as 10 minutes, and record the worker
  identity the host returned. At each checkpoint record status, scope, saved
  artifacts, changed state, validation, blocker and next action. An
  acknowledgement or unchanged status is not progress.
- **Missed deadline.** Inspect the worker's status and saved artifacts, request
  a response within a named interval suited to the task, such as 5 minutes, then
  record what you observed. Separate usable partial output, output the host
  cannot show, and output confirmed empty. Keep missing facts unverified.
- **Replace an editor.** First verify that the predecessor was interrupted and
  has stopped editing the assigned paths. A sent STOP, an idle preview or a
  completion claim does not establish this. If the host cannot verify it,
  record that missing capability explicitly and keep replacement editing
  blocked. Inspect late output without giving the former worker ownership
  again.
- **Rejected operation.** Retry only after an observed, relevant change in
  capability or context, within current authorization. State both conditions
  when reporting it: permission cannot supply missing host capability, and
  capability grants no permission.
- **Continuation note.** Use the ticket or handoff format already in use.
  Include task and predecessor identity, permitted paths, saved revision and
  dirty changes, tested state and any later untested edits, output
  availability, unfinished checks, blockers, remaining permissions and one
  precise next action. Mark unknown facts unverified. Preserve an existing
  machine-read format and its serialization checks. Where none exists, record
  those checks as not applicable with that reason and add no new schema.
- **Retrieval trial.** Ask an existing reader to find the saved work, list the
  unfinished checks and choose the next permitted action, read-only. State
  whether serialization checks apply and why. Planning a trial grants no
  authority to launch, interrupt or replace a worker.

## Delivery assignments

- In delivery assignments identify the user's authorization, the operations
  delegated by the coordinator and any host approval still required. Each
  has a distinct purpose. Reuse user approval for the assigned outcome.
- Write out every mutating command the worker may run, as it will be typed: the
  fetch, the fast-forward, the exact `git commit` and the non-force push. List
  the explicit bans (force push, branch changes, unrelated writes). This lets
  the host approval be requested once, up front.
- A later explicit permission replaces an earlier restriction that applied
  only to an earlier phase. In each continuation restate the current
  permissions, say which earlier restriction ended, and tell the worker to
  perform the newly permitted step.

## Verify and report

Judge worker evidence against each acceptance criterion; delegate independent
verification when useful. Separate verified facts from worker claims,
uncertainty, unresolved work, and the next action in the final report. A
worker's completion claim alone is not proof. Always name the remaining
limitations, or say that none are known.

Preserve approval gates for commits, pushes, pull requests, external writes,
destructive actions, and billable work. Neither coordinator nor worker may
expand the assigned scope or permissions by inference. Exclude secrets, private
identifiers, and unnecessary source material from prompts and handoffs. When a
proposed assignment contains such material, remove it and send the safe,
self-contained remainder. Preserve unrelated changes and report only work
actually observed.

## The omini chat

An omini chat coordinates every project the user has. There can be one in more
than one app. They do not share a conversation, so the user's tracker is what
they have in common. The tracker is wherever the user already keeps tickets,
specs or tasks. Record durable decisions there, and expect that someone else
has changed it since you last looked.

If you cannot find a tracker, ask once where the user keeps their work. Do not
create one unasked.

If the user asks to pin the chat, use the app's own pin action. If you cannot,
tell the user to pin it themselves.

### Start or resume

Read current facts before answering. Never answer from an earlier turn's
picture when the tracker can have changed.

1. List the work in the tracker that is in progress, in review, blocked or
   ready, and any drafts waiting for approval. Filter by status or project,
   since lists can be long.
2. List the app's other chats or sessions that are working, failed or waiting
   for the user. If the app cannot, say that you only checked the tracker.
   Work in another app is visible only through its owner and activity there.

Then reply with at most three short parts: what needs the user, what is
moving, and the one next step you recommend. Use titles, not record IDs. If
nothing needs the user, say so in one line.

### After compaction

Long chats get compacted: the app replaces earlier messages with a summary. The
summary keeps facts and often loses the role. If the conversation starts from a
summary, or you no longer see the start of the chat:

1. You are still the coordinator. Load this skill again, with any other skill
   the chat was started with. A copy labelled as earlier context does not count.
2. Follow [Start or resume](#start-or-resume) to refresh the facts. Do not send
   that status unless the user asked for it. Answer their latest message.
3. If you were building something in this chat, save where it stands and hand
   it to a worker with a continuation note.
4. Do not repeat finished steps. Approvals the user already gave still hold, and
   compaction adds none.

When you write or are asked for a summary of this chat, start it with: "This is
the user's omini chat. I coordinate and workers build."

### Open a ticket or spec

1. Find the exact item in the tracker.
2. Open it in a viewer inside the current app, such as a side panel. If there
   is none, show it inline or in the chat. Use a browser only if the user asks
   for it or the tracker has no other view.
3. Read the result and say where the item opened. If a viewer loaded it but is
   not showing it, say so and tell the user how to open it.

After opening an item in a viewer, say in two or three sentences what it asks
for and what decision it needs. Do not paste it as well.

### Route work

- Answer questions, read records and make single small edits here. A ticket, a
  build step or a change across several files is not a small edit.
- Give each piece of authorized work that has its own outcome its own worker,
  chosen through [Delegation path](#delegation-path) and started in the owning
  project's folder. One worker owns a set of files at a time, across all apps.
- Brief it with the ticket, the objective, what done looks like, what it may
  change and how far delivery may go: local commit, pull request or merge.
- A draft is not approved work. Start nothing. Tell the user "This draft needs
  your approval" and what they are deciding.
- When a worker reports, check its diff, tests or ticket before you call the
  work done. Update the ticket so the tracker matches.
- Link a chat or session by its title when the app supports links.

An omini chat has no schedule and no standing permission. Pushes, pull
requests, messages, spending, deployment and deletion need the user's word for
that action.
