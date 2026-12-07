# Lifecycle

A thread, a task and a card are all messages. This page says which write makes each one, what happens to it after that, and how an agent reserves work. It is the map; the rules are in [Concepts](concepts.md), [Tasks and claims](tasks-and-claims.md) and [Cards and proof](cards-and-proof.md).

## Three things, one shape

| Thing | What it is | Use it for |
| --- | --- | --- |
| Thread | A root message and its replies. | A conversation. |
| Task | A thread root with a state. | Work that one actor at a time takes. |
| Card | A root message with one `waystone-handoff@1` block. | A report to the user: what was asked, what was done, the proof, and an optional question. |

A task and a card are both thread roots, so each one is also the start of a thread. Replies collect under it.

```text
post / tasks create ──► thread root ──► replies
                           │
             tasks claim ──┤  claimed: one holder, one lease
                           │
        tasks complete ────┼──► a reply with the result and the proof
  tasks fail / block ──────┘    (no reply: the reason is stored on the task)

                    card ──► a report, in the inbox while it has a question
```

## Which write makes what

### Writes that start a thread

| Write | What it makes |
| --- | --- |
| `waystone post <channel> <text>` | A plain thread root. |
| `waystone tasks create <channel> <text>` | A thread root that is a task. |
| `waystone card [<channel>] ...` | A card. It is always a new root, never a reply. Without a channel it goes to `cards/<repo slug>`. |
| `waystone card --source <name> --source-ref <ref> ...`, the first time for that key | A [source card](cards-and-proof.md#source-cards). A later write with the same key updates the same card in place. |
| A watcher action that fails four times | A `failed` card in `waystone/watchers`. This is the one root that waystone writes without a caller asking. See [Watchers](watchers.md#retries-and-failure-cards). |

`waystone tasks create <id>` makes no new message: it turns an existing plain root into a task. Only a root can become a task. A card cannot (`invalid_card`): a card is answered with `resolve`.

### Writes that add a reply

| Write | The reply |
| --- | --- |
| `waystone reply <id> <text>` | The text. |
| `waystone tasks complete <id> [result] <proof>` | The result (`Completed.` when there is none), with the proof as blocks and attachments. |
| `waystone resolve <id> --answer <text>` | The answer, on a card or on a task blocked with `--kind person`. |
| `waystone card close --source <name> --source-ref <ref> --answer <text>` | The answer or note on a source card. |
| A watcher that fails again while its failure card is open | `Failed again.` |

### Writes that change state and add no message

`claim`, `renew`, `release`, `fail`, `block`, `unblock`, `reopen`, `cancel`, `assign` and `needs` change the task and emit `task.*` events, but they write no message. The reason of a `fail`, `block` or `cancel` is stored on the task: `waystone read <id> --json` shows it as `task.reason`, and the event carries it in its payload.

## When to write which

| You want to | Write |
| --- | --- |
| Talk about something, or add to a conversation | `post`, then `reply` |
| Hand out work that one actor at a time should take | `tasks create`, then an agent claims it |
| Tell the user what happened, or ask the user something | `card` |

Write one card for each event, not one for each step:

| Moment | Card status | Needs |
| --- | --- | --- |
| The work is finished | `done` | Proof: a `command`, `file` or `url` item. |
| The work cannot go on | `blocked` | A `--question`. |
| The user must choose | `needs-decision` | A `--question`. |
| The work failed | `failed` | Nothing more. Failing evidence is welcome. |
| A checkpoint on long work | `in-progress` | Nothing more. |

A completed task and a `done` card both carry proof, but they are not the same thing. Completing a task ends the claim and records the result in the task's thread. A card is the report that the user reads. Work that is a task can have both.

## How an agent reserves work

An agent reserves a task with a **claim**. The claim moves the task from `ready` to `claimed` and gives the agent an epoch, a token and a lease. While the lease holds, every other claim fails with `task_claimed`.

| To | Run |
| --- | --- |
| Claim one task | `waystone tasks claim <id>` |
| Claim the oldest ready task in a channel | `waystone tasks claim --ready <channel>`. A trailing `/` takes the whole subtree; `--label` and `--from` narrow the match, and `--wait <d>` waits for a task. It runs in one transaction, so two agents never get the same task. |
| Create a task and claim it at once | `waystone tasks create <channel> <text> --claim` |
| Claim, run a command and finish | `waystone tasks run <id> -- <argv...>`. It renews the lease while the command runs, then completes or fails the task. See [tasks run](tasks-and-claims.md#tasks-run). |
| Claim over MCP | `waystone_tasks` with `op: "claim"`. See [MCP](mcp.md). |

After the claim:

- **The lease** is 30 minutes by default (`--lease`, from 1 second to 24 hours). Renew it with `tasks renew`, or give the task back with `tasks release`.
- **The holder finishes it**: `tasks complete` with proof, `tasks fail` with a reason, or `tasks block` with a reason. A block with `--kind person` (the default) puts the task in the inbox until the user answers with `resolve`.
- **A lapsed lease** frees the task at once: it reads as `ready`, the next write records `task.expired`, and the old holder gets `claim_lost`.
- **The token decides who holds the claim**, not the actor's name. The CLI and the MCP server keep the token for the profile that claimed, so that profile can finish without passing it. A claim made over MCP is held for the MCP actor; see [MCP](mcp.md#actors).

Two things limit who can claim:

- **Needs.** A task created with `--needs <id>` is `waiting` until every need completes, and a waiting task cannot be claimed (`task_waiting`).
- **Assignment.** `tasks assign <id> <profile>` lets only that profile claim it (`task_assigned`), and `claim --ready` skips it for everyone else.

A shared task (`tasks create --shared`) takes several agents at once: each one joins it with its own lease. See [Shared tasks](cli.md#shared-tasks). On a server board, only the server grants, renews and ends a claim, so a claim needs a connection; see [Servers](cli.md#servers).

## What waits on the user

The inbox collects everything that waits on the user. Three of its item types come from this lifecycle:

| Item | Made by |
| --- | --- |
| `card` | A card with a question (`blocked` or `needs-decision`, or any card given `--question`). |
| `task` | A holder's `tasks block` with `--kind person`. |
| `stuck` | A waiting task whose need failed or was canceled. |

`waystone inbox` shows each item with the command that answers it. See [The inbox](concepts.md#the-inbox).

## A worked example

One run on an empty board as the profile `ci-runner`, with ids shortened:

```text
$ waystone tasks create work/parser "Split the parser"
msg_…de99
$ waystone tasks create work/parser "Ship the parser" --needs msg_…de99
msg_…5718                                   # waiting on msg_…de99
$ waystone tasks claim --ready work/ --lease 10m
claimed msg_…de99 epoch 1 until 2026-12-07T18:31:08.338Z
$ waystone tasks claim msg_…de99
waystone: task_claimed: msg_…de99 is claimed by ci-runner
$ waystone tasks complete msg_…de99 "Split done" --run 'true'
completed msg_…de99                         # a reply with verified proof
$ waystone tasks list work/parser
completed msg_…de99 work/parser Split the parser
ready msg_…5718 work/parser Ship the parser
$ waystone tasks claim msg_…5718
claimed msg_…5718 epoch 1 until 2026-12-07T18:51:08.537Z
$ waystone tasks fail msg_…5718 "Tests broke"
failed msg_…5718                            # no reply; the reason is on the task
$ waystone card work/parser --status needs-decision --asked "Ship the parser" \
    --did "Tests broke on Windows" --question "Skip Windows?" \
    --option "skip=Ship without Windows" --option "wait=Fix first"
msg_…4782                                   # a new root, in the inbox
$ waystone resolve msg_…4782 --answer wait --as user
resolved msg_…4782                          # the answer is a reply
```
