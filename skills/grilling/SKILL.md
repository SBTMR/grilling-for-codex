---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Before starting or resuming an interview, check the current collaboration mode. Outside Plan mode, ask the user to enable it with `/plan` and send a follow-up to continue. End the turn so the user can switch modes. Keep any recorded answers and pending questions for the next turn. Begin or resume the interview only after Plan mode is active.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled. Put the whole frontier into one round and wait for the user's answers before working through decisions that depend on them.

In Plan mode, use a native `request_user_input` card when a decision has two or three genuinely distinct choices. Use a short title and a clear question. Put the recommended choice first when the known facts support a recommendation, and explain the tradeoffs in the option descriptions. Let the client supply the custom-answer field. If the card tool is unavailable when needed, explain the limitation and pause the interview.

Ask genuinely open questions in plain chat and invite the user to answer in their own words. Use this format when the user needs to describe a goal, explain their reasoning, or surface constraints that you cannot reduce to meaningful choices. Avoid invented options and leading examples that narrow the answer.

If a round contains both formats, send and resolve the card questions first, then ask its open questions together in chat. Split card questions into batches if needed to fit the tool limit. Wait for the round's answers before asking any dependent questions. If cards disappear, keep all recorded answers and resend only the unanswered cards from that round in Plan mode.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

If a new answer conflicts with an earlier decision, present both and ask the user which decision to keep. Keep the decision open and wait for clarification before asking any questions that depend on it.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

Before showing a plan or revision, walk through realistic edge cases that could break an agreed rule or success criterion. Choose cases relevant to the task, such as simultaneous actions competing for the last available slot, cancellation at a cutoff, or a retry after a partial failure. If the agreed rules determine the outcome, include a concrete acceptance check with the starting state, action, and expected result. If the outcome requires a user decision, reopen that part of the interview and wait for the answer before showing the plan.

Once the frontier is empty and the plan is ready, show the plan in a standalone, user-visible chat message before opening the confirmation card. In Plan mode, use commentary for this preview so the turn stays open. Then use a native card with one short question and two choices: confirm the plan or request changes. Keep the plan and its summary in the chat message. If the user requests changes, resolve them and show the revised plan before asking for confirmation again. After explicit confirmation, deliver the official final plan in a `<proposed_plan>` block. Do not act on the plan until the user confirms you have reached a shared understanding.
