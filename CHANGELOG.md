# Changelog

All notable changes to Poplolli Agent are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses two version lines (git tags are prefixed accordingly):

- **Extension (VSIX)** — `0.2.x`, tags `ext-v0.2.x` — published to Open VSX from
  [vscode-extension/package.json](vscode-extension/package.json).
- **macOS app / CLI** — `0.3.x`, tags `app-v0.3.x` — built with py2app from
  `pyproject.toml` / `setup.py`.

## [Unreleased]

## [app only] — 2027-01-02 — app 0.3.107

### Added
- Page check: the agent can click at a place in a canvas, map or board and drag things,
  also onto one another. It is told where a drawing changed, when a step changed nothing
  in it, and when a drawing is not the same after a reload.

### Fixed
- With a planner and a reviewer: an agent that only wrote a plan and asked whether to
  begin is told to do the work, and nothing is reviewed before there are changes.
- An agent that runs one throw-away script after another without changing the project is
  interrupted once and pointed to simpler tests and the page itself.
- Settings, Team: the list of models opens under its field and in the theme's colours, and
  the field no longer turns white after a choice. Speech and embedding models are left out.
- Settings: selecting text in a field and letting go outside the dialog no longer closes it.
- Settings: the free context per small-model mode is measured again when the provider,
  model, MCP tools or compaction size changes, and the system prompt is saved when you
  leave its field, not only with Done.
- Settings: the browser no longer fills saved logins into the URL and key fields,
  checkboxes and native lists follow the theme, every field has a name for screen readers,
  the sandbox options are readable, and the approval policy has the same names as in the chat.

## [0.2.174] — 2027-01-02

### Added
- Page check: the agent can click at a place in a canvas, map or board and drag things,
  also onto one another. It is told where a drawing changed, when a step changed nothing
  in it, and when a drawing is not the same after a reload.

### Fixed
- With a planner and a reviewer: an agent that only wrote a plan and asked whether to
  begin is told to do the work, and nothing is reviewed before there are changes.
- An agent that runs one throw-away script after another without changing the project is
  interrupted once and pointed to simpler tests and the page itself.
- Settings, Team: the list of models opens under its field and in the theme's colours, and
  the field no longer turns white after a choice. Speech and embedding models are left out.
- Settings: selecting text in a field and letting go outside the dialog no longer closes it.
- Settings: the free context per small-model mode is measured again when the provider,
  model, MCP tools or compaction size changes, and the system prompt is saved when you
  leave its field, not only with Done.
- Settings: the browser no longer fills saved logins into the URL and key fields,
  checkboxes and native lists follow the theme, every field has a name for screen readers,
  the sandbox options are readable, and the approval policy has the same names as in the chat.

## [CLI 0.3.107] — 2027-01-02

### Added
- Page check: the agent can click at a place in a canvas, map or board and drag things,
  also onto one another. It is told where a drawing changed, when a step changed nothing
  in it, and when a drawing is not the same after a reload.

### Fixed
- With a planner and a reviewer: an agent that only wrote a plan and asked whether to
  begin is told to do the work, and nothing is reviewed before there are changes.
- An agent that runs one throw-away script after another without changing the project is
  interrupted once and pointed to simpler tests and the page itself.

## [app only] — 2027-01-02 — app 0.3.106

### Added
- Chat: a finished step opens to what was done in it (files read and edited, commands
  run), in the pinned card while the agent works and in a long plan's card afterwards.
  The running step shows its calls as they come.

### Changed
- Chat: every checklist has the step card's top line, with the current step's name and a
  progress bar, also when the work is not split into sessions.

### Fixed
- A model that writes the same text without end is stopped, and the repeated part is cut
  from its reply. A saved chat that holds such a reply no longer freezes the window.
- Chat: line breaks in your own messages are kept.
- Chat: `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` and `[!CAUTION]` are shown as boxes.

## [0.2.173] — 2027-01-02

### Added
- Chat: a finished step opens to what was done in it (files read and edited, commands
  run), in the pinned card while the agent works and in a long plan's card afterwards.
  The running step shows its calls as they come.

### Changed
- Chat: every checklist has the step card's top line, with the current step's name and a
  progress bar, also when the work is not split into sessions.

### Fixed
- A model that writes the same text without end is stopped, and the repeated part is cut
  from its reply. A saved chat that holds such a reply no longer freezes the window.
- Chat: line breaks in your own messages are kept.
- Chat: `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` and `[!CAUTION]` are shown as boxes.

## [CLI 0.3.106] — 2027-01-02

### Fixed
- A model that writes the same text without end is stopped, and the repeated part is cut
  from its reply.

## [app only] — 2027-01-01 — app 0.3.105

### Added

- **The agent opens the page it changed and uses it.** On macOS and Linux, with
  Chrome, Edge or Chromium installed, it can start the project's app, click, type and reload in a real browser, and
  sees JavaScript errors, failed requests and what each click did. The app runs in a
  temporary copy without databases and secret files, so your data stays as it is. An agent
  that edited a page and did not open it is asked to before it ends, one that saw a
  fault and ends anyway is sent back to it, and the reviewer gets what the page showed.

### Changed

- **A long plan is shown as one card.** It has a check mark for each finished step, a progress
  bar, the session the step is in, and the current step's checklist under that step. Before, each change of step added a row to the chat,
  often the same one many times. Notices are slimmer, and the chat stays at the newest text
  when the card grows.
- **Settings has tabs:** Model, Agent, Team, Tools, Limits and Look. What is rarely needed is under
  Advanced, and settings that the chosen provider does not use are hidden.
- **Small-model mode says what each choice gives and costs.** Settings shows Auto, Middle, On and
  Off as rows, each with what it leaves out and how much context stays free for the work with your model.
- **A small model no longer loses its place.** When its context is nearly full in the middle
  of a piece of a long plan, it first writes what it has read for, then the piece goes on in an
  empty one, with notes that Poplolli takes from the files: the functions changed so far, the checklist and the last check's result.
  Before, the model had to sum up its own work, which took about a minute each time, and it
  then searched for where it had stopped.

### Fixed

- **Local models on oMLX get the context that fits in memory.** The size of a model's files was
  taken for the memory it uses, so a model that keeps part of them on disk was held to 32k. The
  memory is now also measured again for each session of a long plan: the context grows when
  memory is freed, and shrinks when it runs short.
- **Git commands that throw away your uncommitted changes ask first.** `git checkout -- file`,
  `git restore`, `git reset --hard`, `git stash drop` and the like now take your OK when they
  hit changes that are in no commit, with Auto-Approve too.
- **A piece of a plan no longer counts as done while its tests fail or its own
  checklist has open steps.** A small model ended with
  "two tests are left for the next session", and the work went on with the next piece. Such a
  piece is now sent back a few times, and after that the end of the work hears of it.
- **The end of a long plan no longer hangs.** When the context of the closing session was
  compacted, the model asked for the plan again and again and was told that there is none. It
  now gets the request back, and a model that only asks for the plan is stopped.
- **An edit that names lines but not their text is explained.** Small models repeated it
  several times; they now get the lines to copy.

## [0.2.172] — 2027-01-01

### Added

- **The agent opens the page it changed and uses it.** On macOS and Linux, with
  Chrome, Edge or Chromium installed, it can start the project's app, click, type and reload in a real browser, and
  sees JavaScript errors, failed requests and what each click did. The app runs in a
  temporary copy without databases and secret files, so your data stays as it is. An agent
  that edited a page and did not open it is asked to before it ends, one that saw a
  fault and ends anyway is sent back to it, and the reviewer gets what the page showed.

### Changed

- **A long plan is shown as one card.** It has a check mark for each finished step, a progress
  bar, the session the step is in, and the current step's checklist under that step. Before, each change of step added a row to the chat,
  often the same one many times. Notices are slimmer, and the chat stays at the newest text
  when the card grows.
- **Settings has tabs:** Model, Agent, Team, Tools, Limits and Look. What is rarely needed is under
  Advanced, and settings that the chosen provider does not use are hidden.
- **Small-model mode says what each choice gives and costs.** Settings shows Auto, Middle, On and
  Off as rows, each with what it leaves out and how much context stays free for the work with your model.
- **A small model no longer loses its place.** When its context is nearly full in the middle
  of a piece of a long plan, it first writes what it has read for, then the piece goes on in an
  empty one, with notes that Poplolli takes from the files: the functions changed so far, the checklist and the last check's result.
  Before, the model had to sum up its own work, which took about a minute each time, and it
  then searched for where it had stopped.

### Fixed

- **Local models on oMLX get the context that fits in memory.** The size of a model's files was
  taken for the memory it uses, so a model that keeps part of them on disk was held to 32k. The
  memory is now also measured again for each session of a long plan: the context grows when
  memory is freed, and shrinks when it runs short.
- **Git commands that throw away your uncommitted changes ask first.** `git checkout -- file`,
  `git restore`, `git reset --hard`, `git stash drop` and the like now take your OK when they
  hit changes that are in no commit, with Auto-Approve too.
- **A piece of a plan no longer counts as done while its tests fail or its own
  checklist has open steps.** A small model ended with
  "two tests are left for the next session", and the work went on with the next piece. Such a
  piece is now sent back a few times, and after that the end of the work hears of it.
- **The end of a long plan no longer hangs.** When the context of the closing session was
  compacted, the model asked for the plan again and again and was told that there is none. It
  now gets the request back, and a model that only asks for the plan is stopped.
- **An edit that names lines but not their text is explained.** Small models repeated it
  several times; they now get the lines to copy.

## [CLI 0.3.105] — 2027-01-01

### Added

- **Burmese in the CLI**: the CLI asks the terminal how wide it draws Burmese
  signs, so the cursor stands where you type and no old text stays behind (the
  terminals in VS Code and its kin count them differently from others, and
  Ghostty gives a letter with all its signs two cells at most). ← → and
  Delete take a whole letter with its signs, Backspace one sign, and answers
  are broken between syllables, not inside one.
- **The agent opens the page it changed and uses it.** On macOS and Linux, with
  Chrome, Edge or Chromium installed, it can start the project's app, click, type and reload in a real browser, and
  sees JavaScript errors, failed requests and what each click did. The app runs in a
  temporary copy without databases and secret files, so your data stays as it is. An agent
  that edited a page and did not open it is asked to before it ends, one that saw a
  fault and ends anyway is sent back to it, and the reviewer gets what the page showed.

### Changed

- **A small model no longer loses its place.** When its context is nearly full in the middle
  of a piece of a long plan, it first writes what it has read for, then the piece goes on in an
  empty one, with notes that Poplolli takes from the files: the functions changed so far, the checklist and the last check's result.
  Before, the model had to sum up its own work, which took about a minute each time, and it
  then searched for where it had stopped.

### Fixed

- **Local models on oMLX get the context that fits in memory.** The size of a model's files was
  taken for the memory it uses, so a model that keeps part of them on disk was held to 32k. The
  memory is now also measured again for each session of a long plan: the context grows when
  memory is freed, and shrinks when it runs short.
- **Git commands that throw away your uncommitted changes ask first.** `git checkout -- file`,
  `git restore`, `git reset --hard`, `git stash drop` and the like now take your OK when they
  hit changes that are in no commit, with Auto-Approve too.
- **A piece of a plan no longer counts as done while its tests fail or its own
  checklist has open steps.** A small model ended with
  "two tests are left for the next session", and the work went on with the next piece. Such a
  piece is now sent back a few times, and after that the end of the work hears of it.
- **The end of a long plan no longer hangs.** When the context of the closing session was
  compacted, the model asked for the plan again and again and was told that there is none. It
  now gets the request back, and a model that only asks for the plan is stopped.
- **An edit that names lines but not their text is explained.** Small models repeated it
  several times; they now get the lines to copy.

## [app only] — 2027-01-01 — app 0.3.104

### Changed

- **Big tasks with a small context are done piece by piece.** With a planner, a model whose
  context is small now does each piece of a long plan in a session of its own, which gets
  only that piece and short notes on the finished ones. Before, one session carried the whole
  plan and could fill up again and again before its first edit. A piece that gets stuck or
  fails the project's check is tried once more. One whose context filled up with reading
  alone is told to write a first small part before it reads everything again.

### Fixed

- **Deleting your untracked files asks first.** With Auto-Approve a model that cleaned up after
  a test could delete a local database or a `.env` that git cannot bring back. Such a command
  now needs your OK each time; files made during the task and build folders do not.
- **The plan is handed over once.** Small models asked for it twice in a row, which filled
  their context with two copies.
- **A finished edit is no longer lost to a reminder.** Right after the context was compacted,
  the reminder of the plan or the step list could refuse a long edit, and small models did not
  write it again.
- **One search can no longer fill the context.** A search in a file with very long lines, or in
  the agent's own conversation log, returned up to 49,000 characters. On macOS and Windows
  folder searches now leave out minified files and source maps.

## [0.2.171] — 2027-01-01

### Changed

- **Big tasks with a small context are done piece by piece.** With a planner, a model whose
  context is small now does each piece of a long plan in a session of its own, which gets
  only that piece and short notes on the finished ones. Before, one session carried the whole
  plan and could fill up again and again before its first edit. A piece that gets stuck or
  fails the project's check is tried once more. One whose context filled up with reading
  alone is told to write a first small part before it reads everything again.

### Fixed

- **Deleting your untracked files asks first.** With Auto-Approve a model that cleaned up after
  a test could delete a local database or a `.env` that git cannot bring back. Such a command
  now needs your OK each time; files made during the task and build folders do not.
- **The plan is handed over once.** Small models asked for it twice in a row, which filled
  their context with two copies.
- **A finished edit is no longer lost to a reminder.** Right after the context was compacted,
  the reminder of the plan or the step list could refuse a long edit, and small models did not
  write it again.
- **One search can no longer fill the context.** A search in a file with very long lines, or in
  the agent's own conversation log, returned up to 49,000 characters. On macOS and Windows
  folder searches now leave out minified files and source maps.

## [CLI 0.3.104] — 2027-01-01

### Changed

- **Big tasks with a small context are done piece by piece.** With a planner, a model whose
  context is small now does each piece of a long plan in a session of its own, which gets
  only that piece and short notes on the finished ones. Before, one session carried the whole
  plan and could fill up again and again before its first edit. A piece that gets stuck or
  fails the project's check is tried once more. One whose context filled up with reading
  alone is told to write a first small part before it reads everything again.

### Fixed

- **Deleting your untracked files asks first.** With Auto-Approve a model that cleaned up after
  a test could delete a local database or a `.env` that git cannot bring back. Such a command
  now needs your OK each time; files made during the task and build folders do not.
- **The plan is handed over once.** Small models asked for it twice in a row, which filled
  their context with two copies.
- **A finished edit is no longer lost to a reminder.** Right after the context was compacted,
  the reminder of the plan or the step list could refuse a long edit, and small models did not
  write it again.
- **One search can no longer fill the context.** A search in a file with very long lines, or in
  the agent's own conversation log, returned up to 49,000 characters. On macOS and Windows
  folder searches now leave out minified files and source maps.

## [app only] — 2027-01-01 — app 0.3.103

### Fixed

- **The planner's plan survives a full context.** Each time a small context was compacted,
  the end of the plan was lost and the model looked for it or guessed. It now gets the
  whole plan with the new `read_plan` tool, and again after every compaction.
- **Text search finds what is there.** The model's search for `a|b` looked for that exact
  text, and a match often gave only the file's name. Alternatives now work, and the
  matching lines are shown. On Windows a search in a single file found nothing at all.

## [0.2.170] — 2027-01-01

### Fixed

- **The planner's plan survives a full context.** Each time a small context was compacted,
  the end of the plan was lost and the model looked for it or guessed. It now gets the
  whole plan with the new `read_plan` tool, and again after every compaction.
- **Text search finds what is there.** The model's search for `a|b` looked for that exact
  text, and a match often gave only the file's name. Alternatives now work, and the
  matching lines are shown. On Windows a search in a single file found nothing at all.

## [CLI 0.3.103] — 2027-01-01

### Fixed

- **The planner's plan survives a full context.** Each time a small context was compacted,
  the end of the plan was lost and the model looked for it or guessed. It now gets the
  whole plan with the new `read_plan` tool, and again after every compaction.
- **Text search finds what is there.** The model's search for `a|b` looked for that exact
  text, and a match often gave only the file's name. Alternatives now work, and the
  matching lines are shown. On Windows a search in a single file found nothing at all.

## [app only] — 2027-01-01 — app 0.3.102

### Fixed

- **A review that finds nothing wrong counts as approved** when the reviewer lists what
  it checked instead of saying "APPROVED": it is asked for its verdict. Small local
  models do this, and the chat's model then went over finished work again.
- **A reviewer or planner that reads too much still replies.** When it had used up its
  reads and asked for one more file, its whole review was lost ("came to no result").
  Further reads are now refused with a request for the reply, and it gets a few calls to
  give it. The reviewer also sees twice as much of the changes, so it has less to read.
- **Long plans reach the chat's model.** A plan was cut after 6,000 characters, often in
  the middle of its last step; now after 16,000, and between lines. A draft that the planner wrote before the plan itself is left out.

## [0.2.169] — 2027-01-01

### Fixed

- **A review that finds nothing wrong counts as approved** when the reviewer lists what
  it checked instead of saying "APPROVED": it is asked for its verdict. Small local
  models do this, and the chat's model then went over finished work again.
- **A reviewer or planner that reads too much still replies.** When it had used up its
  reads and asked for one more file, its whole review was lost ("came to no result").
  Further reads are now refused with a request for the reply, and it gets a few calls to
  give it. The reviewer also sees twice as much of the changes, so it has less to read.
- **Long plans reach the chat's model.** A plan was cut after 6,000 characters, often in
  the middle of its last step; now after 16,000, and between lines. A draft that the planner wrote before the plan itself is left out.

## [CLI 0.3.102] — 2027-01-01

### Fixed

- **A review that finds nothing wrong counts as approved** when the reviewer lists what
  it checked instead of saying "APPROVED": it is asked for its verdict. Small local
  models do this, and the chat's model then went over finished work again.
- **A reviewer or planner that reads too much still replies.** When it had used up its
  reads and asked for one more file, its whole review was lost ("came to no result").
  Further reads are now refused with a request for the reply, and it gets a few calls to
  give it. The reviewer also sees twice as much of the changes, so it has less to read.
- **Long plans reach the chat's model.** A plan was cut after 6,000 characters, often in
  the middle of its last step; now after 16,000, and between lines. A draft that the planner wrote before the plan itself is left out.

## [app only] — 2026-12-31 — app 0.3.101

### Fixed

- **A planner or reviewer that does not answer no longer holds up the work.** After
  45 seconds without a sign of life from a cloud model it is asked once more, then
  the chat's model goes on without it. This could take over 10 minutes, with nothing
  shown in the chat. Stop now also ends the open request.
- **Half-finished plans** ("Let me check one more file") are not passed on as the
  plan: the planner is asked for the plan itself, and skipped if none comes.
- **Plans for a small local model** come in small steps that are each complete, and
  the model is told to finish one before it reads for the next. On a broad request
  it read files until its context was full, forgot them and read them again, without
  writing anything.
- **More secret files stay with the worker**: `.aws/`, `.ssh/`, `.kube/` and `secrets/`
  folders, `secrets.yaml`, `credentials.json`, Terraform state and similar files are
  no longer shown to the planner and the reviewer.

## [0.2.168] — 2026-12-31

### Fixed

- **Hybrid and multi-agent mode in the IDE extension**: the planner and the reviewer
  never ran there ("No module named 'rich'"), so the chat's model worked alone.
- **A planner or reviewer that does not answer no longer holds up the work.** After
  45 seconds without a sign of life from a cloud model it is asked once more, then
  the chat's model goes on without it. This could take over 10 minutes, with nothing
  shown in the chat. Stop now also ends the open request.
- **Half-finished plans** ("Let me check one more file") are not passed on as the
  plan: the planner is asked for the plan itself, and skipped if none comes.
- **Plans for a small local model** come in small steps that are each complete, and
  the model is told to finish one before it reads for the next. On a broad request
  it read files until its context was full, forgot them and read them again, without
  writing anything.
- **Extension updates install new Python packages.** An existing setup kept its old
  ones, so web search went without its search package.
- **More secret files stay with the worker**: `.aws/`, `.ssh/`, `.kube/` and `secrets/`
  folders, `secrets.yaml`, `credentials.json`, Terraform state and similar files are
  no longer shown to the planner and the reviewer.

## [CLI 0.3.101] — 2026-12-31

### Fixed

- **A planner or reviewer that does not answer no longer holds up the work.** After
  45 seconds without a sign of life from a cloud model it is asked once more, then
  the conversation's model goes on without it. This could take over 10 minutes, with nothing
  shown on screen. Stop now also ends the open request.
- **Half-finished plans** ("Let me check one more file") are not passed on as the
  plan: the planner is asked for the plan itself, and skipped if none comes.
- **Plans for a small local model** come in small steps that are each complete, and
  the model is told to finish one before it reads for the next. On a broad request
  it read files until its context was full, forgot them and read them again, without
  writing anything.
- **More secret files stay with the worker**: `.aws/`, `.ssh/`, `.kube/` and `secrets/`
  folders, `secrets.yaml`, `credentials.json`, Terraform state and similar files are
  no longer shown to the planner and the reviewer.

## [app only] — 2026-12-31 — app 0.3.100

### Fixed

- **Budget limits** (max model calls, tool calls and tokens) count for each message
  again. They added up over the whole chat, so after a few messages every reply
  stopped after one step. This also hit free-tier models with a daily request
  limit, where a limit per message is set automatically.

## [0.2.167] — 2026-12-31

### Fixed

- **Budget limits** (max model calls, tool calls and tokens) count for each message
  again. They added up over the whole chat, so after a few messages every reply
  stopped after one step. This also hit free-tier models with a daily request
  limit, where a limit per message is set automatically.

## [CLI 0.3.100] — 2026-12-31

### Fixed

- `--max-model-calls` and `--max-total-tokens` no longer count what a resumed
  conversation used before.

## [app only] — 2026-12-31 — app 0.3.99

### Added

- **Hybrid & multi-agent**: the reviewer also checks the fixes it asked for.
  "Reviews per turn" (1 to 3, default 2) in Settings.
- The planner and reviewer now know the last messages of the chat, so "yes, do
  it" can be planned. The reviewer is told how the project's check command ended,
  and a long diff shows a part of every file.
- A message added to a running turn while the planner or reviewer works reaches
  the chat's model in the same turn.

### Fixed

- **Hybrid & multi-agent**: after a few turns the planner and reviewer had used up
  their model calls for the whole chat, and half a sentence was passed on as the
  plan or as review findings. The limit is now per turn, and one that reaches it
  is asked once to answer from what it has read.
- Stop now also works while a role waits for a rate limit or the turn is between
  two models.
- If the run that fixes review findings failed, the first reply and its token
  count were lost.
- No fix run starts after a run stopped at your own limit, or past a daily limit.
- A plan approved after a plan turn is no longer replaced by the planner's.
- "APPROVED" with an explanation on the same line, or right after other text, is
  understood. A refused edit no longer starts a review.
- `.env` and key files mentioned with `@` in a message are not sent to the planner
  or reviewer.
- Settings: changing several multi-agent options quickly could save an older choice.

## [0.2.166] — 2026-12-31

### Added

- **Hybrid & multi-agent**: the reviewer also checks the fixes it asked for.
  "Reviews per turn" (1 to 3, default 2) in Settings.
- The planner and reviewer now know the last messages of the chat, so "yes, do
  it" can be planned. The reviewer is told how the project's check command ended,
  and a long diff shows a part of every file.
- A message added to a running turn while the planner or reviewer works reaches
  the chat's model in the same turn.

### Fixed

- **Hybrid & multi-agent**: after a few turns the planner and reviewer had used up
  their model calls for the whole chat, and half a sentence was passed on as the
  plan or as review findings. The limit is now per turn, and one that reaches it
  is asked once to answer from what it has read.
- Stop now also works while a role waits for a rate limit or the turn is between
  two models.
- If the run that fixes review findings failed, the first reply and its token
  count were lost.
- No fix run starts after a run stopped at your own limit, or past a daily limit.
- A plan approved after a plan turn is no longer replaced by the planner's.
- "APPROVED" with an explanation on the same line, or right after other text, is
  understood. A refused edit no longer starts a review.
- `.env` and key files mentioned with `@` in a message are not sent to the planner
  or reviewer.
- Settings: changing several multi-agent options quickly could save an older choice.

## [CLI 0.3.99] — 2026-12-31

### Added

- **Hybrid & multi-agent**: the reviewer also checks the fixes it asked for.
  `/team rounds` sets how often it may check in a turn (1 to 3, default 2).
- The planner and reviewer now know the last messages of the chat, so "yes, do
  it" can be planned. The reviewer is told how the project's check command ended,
  and a long diff shows a part of every file.

### Fixed

- **Hybrid & multi-agent**: after a few turns the planner and reviewer had used up
  their model calls for the whole chat, and half a sentence was passed on as the
  plan or as review findings. The limit is now per turn, and one that reaches it
  is asked once to answer from what it has read.
- Stop now also works while a role waits for a rate limit or the turn is between
  two models.
- If the run that fixes review findings failed, the first reply and its token
  count were lost.
- No fix run starts after a run stopped at your own limit, or past a daily limit.
- A plan approved after a plan turn is no longer replaced by the planner's.
- "APPROVED" with an explanation on the same line, or right after other text, is
  understood. A refused edit no longer starts a review.
- `.env` and key files mentioned with `@` in a message are not sent to the planner
  or reviewer.
- The planner and reviewer no longer create a `.poplolli` folder in the
  project, and their tool calls no longer count toward `--max-steps`.

## [app only] — 2026-12-31 — app 0.3.98

### Fixed

- **Hybrid & multi-agent**: the planner and reviewer can no longer read or search
  `.env` and key files. Before, a search over the project could send their lines
  to the planner's or reviewer's provider.

## [0.2.165] — 2026-12-31

### Fixed

- **Hybrid & multi-agent**: the planner and reviewer can no longer read or search
  `.env` and key files. Before, a search over the project could send their lines
  to the planner's or reviewer's provider.

## [CLI 0.3.98] — 2026-12-31

### Fixed

- **Hybrid & multi-agent**: the planner and reviewer can no longer read or search
  `.env` and key files. Before, a search over the project could send their lines
  to the planner's or reviewer's provider.

## [app only] — 2026-12-31 — app 0.3.97

### Added

- **Hybrid & multi-agent mode** (off by default). A second model can plan before
  the chat's model works, check its changes after, or both. Mix local and cloud
  models, or two cloud models. Set it up in Settings under "Hybrid & Multi-agent".

### Changed

- **Fewer tokens per model call** for local and free-tier models: the short prompt
  is now also used when Auto picks the middle tool set without MCP servers (about
  6-7k tokens instead of 9-11k). Long
  files are read in parts, and free-tier chats are compacted earlier.

### Fixed

- **Your MCP server list could be lost** when its file could not be read at that
  moment and you then added, imported or switched a server. The change now fails
  with an error and the list stays as it was.
- **Two windows could undo each other's MCP servers.** Each saved its own copy of
  the whole list. Now only what you changed is saved, and opening the MCP page
  shows servers added in another window or with the CLI.

## [0.2.164] — 2026-12-31

### Added

- **Hybrid & multi-agent mode** (off by default). A second model can plan before
  the chat's model works, check its changes after, or both. Mix local and cloud
  models, or two cloud models. Set it up in Settings under "Hybrid & Multi-agent".

### Changed

- **Fewer tokens per model call** for local and free-tier models: the short prompt
  is now also used when Auto picks the middle tool set without MCP servers (about
  6-7k tokens instead of 9-11k). Long
  files are read in parts, and free-tier chats are compacted earlier.

### Fixed

- **Your MCP server list could be lost** when its file could not be read at that
  moment and you then added, imported or switched a server. The change now fails
  with an error and the list stays as it was.
- **Two windows could undo each other's MCP servers.** Each saved its own copy of
  the whole list. Now only what you changed is saved, and opening the MCP page
  shows servers added in another window or with the CLI.

## [CLI 0.3.97] — 2026-12-31

### Added

- **Hybrid & multi-agent mode** (off by default). A second model can plan before
  the chat's model works, check its changes after, or both. Mix local and cloud
  models, or two cloud models. Set it up with `/team`, or for
  one run with `--agents plan|review|both`.

### Changed

- **Fewer tokens per model call** for local and free-tier models: the short prompt
  is now also used in CLI chats with small-model mode on, and when Auto picks the
  middle tool set without MCP servers (about 6-7k tokens instead of 9-11k). Long
  files are read in parts, and free-tier chats are compacted earlier.

### Fixed

- **Your MCP server list could be lost** when its file could not be read at that
  moment and you then added, imported or switched a server. The change now fails
  with an error and the list stays as it was.
- **Two windows could undo each other's MCP servers.** Each saved its own copy of
  the whole list. Now only what you changed is saved.

## [app only] — 2026-12-31 — app 0.3.96

### Fixed

- **Saving settings could lose your API keys** when the settings file could not
  be read at that moment. The save now fails and the file stays as it was.

## [0.2.163] — 2026-12-31

### Fixed

- **Saving settings could lose your API keys** when the settings file could not
  be read at that moment. The save now fails and the file stays as it was.
- **Windows**: saving settings or a chat no longer fails with "Access is denied"
  when another window or a virus scanner has the file open for a moment.

## [CLI 0.3.96] — 2026-12-31

### Fixed

- **Saving settings could lose your API keys** when the settings file could not
  be read at that moment. The save now fails and the file stays as it was.

## [app only] — 2026-12-31 — app 0.3.95

The app catches up with extension 0.2.162 (last app release: 0.3.94).

### Added

- **Help for small, local and free-tier models**: a call repeated with the same
  result is refused, and a model that only repeats refused calls is stopped.
  Line numbers copied into an edit and made-up project paths (`/project/app.py`)
  are corrected, a failed edit shows the closest lines, and a turn that ends
  with a syntax error or no answer is continued (at most twice each).
- **oMLX memory**: the context limit counts the other loaded models too, and
  subagents are off when less than 8 GB is left. Memory pressure during a turn
  is reported, and the next turn uses a smaller context.

### Changed

- **Free-tier models** of OpenAI-compatible providers (NVIDIA and others) get
  the reduced tool set (`middle`) when small-model mode is `auto`.

### Fixed

- **oMLX**: a model being unloaded was reported as an error.

## [0.2.162] — 2026-12-31

### Added

- **Help for small, local and free-tier models**: a call repeated with the same
  result is refused, and a model that only repeats refused calls is stopped.
  Line numbers copied into an edit and made-up project paths (`/project/app.py`)
  are corrected, a failed edit shows the closest lines, and a turn that ends
  with a syntax error or no answer is continued (at most twice each).
- **oMLX memory**: the context limit counts the other loaded models too, and
  subagents are off when less than 8 GB is left. Memory pressure during a turn
  is reported, and the next turn uses a smaller context.

### Changed

- **Free-tier models** of OpenAI-compatible providers (NVIDIA and others) get
  the reduced tool set (`middle`) when small-model mode is `auto`.

### Fixed

- **oMLX**: a model being unloaded was reported as an error.

## [CLI 0.3.95] — 2026-12-31

### Added

- **`@terminal`** gives the agent the output of your last `!command` (macOS and
  Linux). Nothing is sent unless you write it.
- **`/verify <command>`** sets or stops the check during a session.
- **`/unload`** frees oMLX models this session does not use (asks first), and
  you are warned before a turn when the model does not fit in memory.
- The files a turn changed are listed when it ends, and a mistyped command gets
  a suggestion.
- **Help for small, local and free-tier models**: a call repeated with the same
  result is refused, and a model that only repeats refused calls is stopped.
  Line numbers copied into an edit and made-up project paths (`/project/app.py`)
  are corrected, a failed edit shows the closest lines, and a turn that ends
  with a syntax error or no answer is continued (at most twice each).
- **oMLX memory**: the context limit counts the other loaded models too, and
  subagents are off when less than 8 GB is left. Memory pressure during a turn
  is reported, and the next turn uses a smaller context.

### Changed

- **Free-tier models** of OpenAI-compatible providers (NVIDIA and others) get
  the reduced tool set (`middle`) when small-model mode is `auto`.

### Fixed

- **Shift+Tab in `auto`** showed `accept-edits` while commands still ran without
  asking. It now leaves `auto`, and the toolbar always names a policy other than
  `ask`.
- **`@file`** works for `/add-dir` folders, names with spaces (`@"my file.md"`)
  and names in other scripts.
- A message that starts with a path (`/Users/me/x.py …`) is no longer refused as
  an unknown command.
- A stopped or failed turn keeps the part of the answer already shown, for
  `/history`, `/export` and `/copy`.
- Ctrl-C in a `!command` ends only that command.

## [app only] — 2026-12-31 — app 0.3.94

The app catches up with extension 0.2.161 (last app release: 0.3.90).

### Added

- **Existing tests are protected** while a Verify command is set: changing one
  asks you, Auto-Approve included. Shell commands are not covered.

### Changed

- **Asks before doing something else**: when a request looks unsafe or wrong,
  the agent now says why, proposes an alternative and waits for your answer,
  instead of making its own version.

### Fixed

- **Restoring a checkpoint could lose your uncommitted work**, and did not undo
  what the agent had committed.
- **Restoring a file from an expired checkpoint deleted the file.** Now nothing
  changes and you are told the checkpoint is gone.
- Saving a checkpoint no longer touches the git index.
- **A typo in `settings.json` or `mcp_servers.json` could cost you your API keys**:
  the invalid file is now kept next to it as `settings.json.invalid-…`.
- Terminal: typing `exit` no longer keeps a CPU core busy, and Burmese and other
  non-English characters are no longer broken in long output.
- One-shot commands: output that is not UTF-8 no longer fails, and a timeout
  also stops the processes the command started.
- The step checklist no longer asks for approval.

## [0.2.161] — 2026-12-31

### Fixed

- **Restoring a checkpoint could lose your uncommitted work**: if a new file
  was in the way, your other changes were dropped and it still said it worked.
  It also did not undo what the agent had committed.
- **Restoring a file from an expired checkpoint deleted the file.** Now nothing
  changes and you are told the checkpoint is gone.
- Saving a checkpoint no longer touches the git index (it marked merge
  conflicts as resolved).
- **A typo in `settings.json` or `mcp_servers.json` could cost you your API keys**:
  the next save replaced the whole file. The invalid file is now kept next to it
  as `settings.json.invalid-…`.
- Terminal: typing `exit` no longer keeps a CPU core busy, and Burmese and other
  non-English characters are no longer broken in long output.
- One-shot commands: output that is not UTF-8 no longer fails, and a timeout
  also stops the processes the command started.

## [CLI 0.3.94] — 2026-12-31

### Fixed

- **`/undo` could delete a file** if git had already removed the checkpoint. Now
  nothing changes and you are told the checkpoint is gone.
- Each turn's checkpoint no longer touches the git index (it marked merge
  conflicts as resolved).
- **A typo in `settings.json` or `mcp_servers.json` could cost you your API keys**:
  the next save replaced the whole file. The invalid file is now kept next to it
  as `settings.json.invalid-…`.
- Leaving the sandbox and changing an existing test are asked every time,
  without an "always allow" choice.
- `--verify`: when the agent fixes a failure with a command, the check runs
  again before the exit code is decided.

## [0.2.160] — 2026-12-31

### Added

- **Existing tests are protected** while a Verify command is set: changing one
  asks you, Auto-Approve included. Shell commands are not covered.

### Changed

- **Asks before doing something else**: when a request looks unsafe or wrong,
  the agent now says why, proposes an alternative and waits for your answer,
  instead of making its own version.

## [CLI 0.3.93] — 2026-12-31

### Added

- **`--verify "pytest -q"`**: the agent's edits are checked with your command
  and it fixes what fails; print mode exits 7 if the check still does not pass.
  Also `--verify-rounds` and `--verify-timeout`.
- **Existing tests are protected** while a check command is set: changing one
  asks you, `accept-edits` and Auto-Approve included, and is refused where
  nobody can answer. Shell commands are not covered.

### Changed

- **Asks before doing something else**: when a request looks unsafe or wrong,
  the agent now says why, proposes an alternative and waits for your answer,
  instead of making its own version.

## [0.2.159] — 2026-12-30

### Added

- **Facebook page** link on the extension page.

### Fixed

- The step checklist no longer asks for approval.

## [CLI 0.3.92] — 2026-12-30

### Added

- **CI use**: `--max-model-calls` and `--max-total-tokens` limit a print mode
  run. The README explains how to run the CLI in a pipeline.

### Changed

- **Print mode exit codes**: 3 when a tool was refused because there was nobody
  to ask, 4 at a step or token limit, 5 on `--print-timeout`, 6 for errors
  worth retrying (before: 1, or 0 for the first two). The JSON result has
  `status` and `exit_code`.
- **Print mode without a terminal** refuses approvals instead of prompting.

### Fixed

- Reaching `--max-steps` no longer writes a plain line into JSON output or
  prints a `GeneratorExit` traceback.
- Print mode fails with a hint to use `--no-sandbox` when the OS refuses the
  command sandbox (in Docker the run used to end with exit code 0).
- The step checklist tools no longer ask for approval.

## [0.2.158] — 2026-12-30

### Changed

- **Extension page**: it now describes the macOS app and the command line (CLI)
  beside the extension, with how to install each. No code changes.

## [0.2.157] — 2026-12-30

### Added

- **Windows support (preview)** for the extension: the backend runs on Windows,
  and the terminal panel opens PowerShell. It passes the automated tests there
  but has not been used much yet; the command sandbox is not verified on
  Windows. Please report problems with the text of the Poplolli Agent output
  panel.

### Fixed

- Saving the same attachment twice at once no longer fails on Windows.

## [CLI 0.3.91] — 2026-12-30

### Added

- CLI: `/rewind`, `/fork`, `/btw`, `/context`, `/config`, `/theme`,
  `/thinking`, `/hooks`, `/keybindings` (or `?`).
- CLI: an install file (wheel) for macOS and Linux, released as `cli-v<version>`.

### Changed

- CLI: new terminal look: a ruled `>` input with a status line under it, one-line
  thinking summaries, and tool approvals as a menu.

## [0.2.156] — 2026-12-29 — app 0.3.90

### Added

- CLI: streamed answers are shown as Markdown; Shift+Tab switches between
  default, accept-edits and plan; `/sandbox`; `/diff` in colour.

- **Run outside the sandbox without asking** (Settings → Execution & Advanced,
  or `/sandbox outside allow` in the CLI): off by default. When on, a command
  that leaves the command sandbox runs with no dialog, with your full file and
  network access. Read-Only still refuses.

### Fixed

- CLI: Ctrl-C in a slash command (loading models, `/undo`) no longer quits; a
  bad `@~user` mention or a number like `²` no longer errors out of the loop;
  `<` or `&` in a model name no longer breaks the status bar; `@file`
  completion searches the whole project, not its first 300 files.

## [0.2.155] — 2026-12-29 — app 0.3.89

### Added

- **Settings → Planning**: *Steps first* (default) has the agent list its steps
  before it edits files or runs commands; *Approve first* writes a plan, shows it
  in the chat with a **Proceed** button and changes nothing until you approve;
  *Off* leaves it to the model.
- CLI: `/model` lists and switches models, `/models` lists every configured
  provider, `/provider` shows each provider's status, `/key` and `/url` save
  settings shared with Web Studio. New `poplolli models`, `providers`,
  `conversations` and `mcp` commands.
- CLI flags: `-c`, `-r`, `--add-dir`, `--mode`, `--effort`, `--sandbox`,
  `--dangerously-skip-permissions`, `-i`, `--output-format`, `--input-format`,
  `--json-schema`, `--print-timeout`, `--max-steps`.
- CLI session: `/mode`, `/effort`, `/add-dir`, `/diff`, `/undo`, `/init`,
  `/skills`, `/status`, `/copy`, `!command`, and answering the agent's
  questions.
- CLI: `/model` and `/provider` are searchable arrow-key lists across every
  ready provider, with recent models first and `/model -` for the last one.
- CLI: small-model mode (`/small`, `--small-model`).
- CLI: piped input with `-p`, `--version`, `-r <number>`.
- CLI: skills run by name (`/<skill>`, also with `-p`); `/history`, `/export`,
  `/rename`, `/permissions`; a resumed conversation shows its last turns;
  `poplolli install` puts the command on PATH.
- Folder trust: the CLI, Web Studio and the IDE extension ask before the agent
  works in a new folder, and share one list of trusted folders. The CLI does not
  start an untrusted folder's `.poplolli/mcp.json` servers (`--trust`); Web
  Studio runs nothing there until trusted (chat mode needs no trust).
- Lolli, the pixel cat, walks in the CLI while the agent works (`/cat`).

### Changed

- CLI: conversations are saved under `~/.poplolli-agent/cli_sessions/` instead
  of `<project>/.poplolli/`. Earlier CLI sessions stay where they were
  (`--save-dir <project>/.poplolli/sdk_sessions` to reach them).
- CLI: each start is a new conversation; `-c` (or `--resume` without an id)
  continues the latest one. A task may now use 200 tool calls (was 25).
- CLI: print mode exits with 1 when the run fails.

### Fixed

- The step checklist stayed at 0 while the agent worked: the agent is now
  reminded to update it after 15 tool calls and before it finishes, and no step
  keeps spinning after the turn ends.
- `/plan` with local (OpenAI-compatible) models could edit files and run commands
  before you approved. A plan turn now blocks edits, commands, subagents and all
  MCP tools.
- The implementation plan written by `/plan` was not shown in the chat.
- `/undo` (and file revert) in a project below the repository root deleted a
  changed file instead of restoring it.
- CLI: `[...]` in tool arguments or errors crashed the turn; one Ctrl-C at the
  prompt no longer quits; `--max-steps` applies in the REPL.
- CLI: switching provider kept the previous provider's API key and base URL.
- CLI: `@file` mentions were completed but their content was not attached.
- CLI: Ctrl-C during a turn ended the whole session.
- Approval previews show a diff for file writes instead of raw arguments.

## [app only] — 2026-12-29 — app 0.3.88

### Added

- Interactive `poplolli` CLI (`prompt_toolkit` + `rich`) with streaming thoughts,
  Markdown responses, colored diff/command approvals (`[y] Approve / [n] Reject /
  [a] Always allow / [q] Abort`), `@file` completion, and slash commands
  (`/plan`, `/model`, `/provider`, `/policy`, `/mcp`, `/resume`, `/clear`,
  `/tokens`, `/help`, `/exit`).
- Global `poplolli` console script entry point in `pyproject.toml` and `-p`
  short flag for `--prompt`.

## [0.2.154] — 2026-12-29 — app 0.3.87

### Changed

- While a task is running, its step list stays pinned above the chat, so it no
  longer scrolls away behind tool calls and replies.

## [0.2.153] — 2026-12-28 — app 0.3.86

### Fixed

- An approval or question card that is waiting for your answer now stays at the
  bottom of the chat, instead of being pushed up by notes that arrive after it.

## [0.2.152] — 2026-12-28 — app 0.3.85

### Added

- A queued message can be added to the running task with **↳**, without
  stopping it. The agent reads it at its next tool call (that call is skipped
  once and can be repeated), or before the turn ends. A message the agent did
  not take is sent after the turn, as before. Messages with images or starting
  with `/` can only be queued.

### Fixed

- Pressing Enter twice, or double-clicking Send, after queueing a message no
  longer stops the running task and drops the queue. Enter in an empty composer
  does nothing while a task runs; Esc and the Stop button still stop it.

## [0.2.151] — 2026-12-28 — app 0.3.84

### Fixed
- Planning no longer turns into code changes when the project has a verify
  command. Writing the plan file counted as an edit, so the checks ran, and a
  failing check told the agent to fix the code. Only edits inside the project
  start the checks now.

## [0.2.150] — 2026-12-27 — app 0.3.83

### Added
- Next-prompt suggestion: after a reply, the empty message box shows a likely
  next prompt. Tab fills it in (it is not sent), Esc dismisses it. Settings →
  Prompt suggestions: Auto (the model on cloud providers without rate limits;
  free built-in rules on local and limited ones), On (always the model) or Off.

## [0.2.149] — 2026-12-27 — app 0.3.82

### Changed
- An answered approval moves up into the turn's work block, so approvals no
  longer pile up under the reply and hide it.
- "Context compacted" notes no longer appear in the chat; the Activity panel
  still records them.
- The pinned bar above the composer reads "Uncommitted: N files", so it no
  longer looks like a copy of the reply's "files changed" card.

## [0.2.148] — 2026-12-26 — app 0.3.81

### Changed
- An answered approval card folds to one line (outcome, tool, and the command
  or file). Click it to see the details again.
- A request to run outside the command sandbox says why Auto-Approve does not
  cover it.

### Fixed
- Long commands in an approval card wrap, so you see all of what you approve.
- Diffs no longer show an empty line between changed lines.
- Narrow panels: the folder name stays on one line, and model names are no
  longer squeezed out of the model picker.
- The model picked by default is no longer an audio, embedding or OCR model.
- Opening a folder inside a git repository now honours `.gitignore` and reports
  that folder's git status.

## [0.2.147] — 2026-12-26 — app 0.3.80

### Security
- Projects get a `.poplolli/.gitignore` that keeps chat history, SDK session
  state and pasted images (`sessions/`, `sdk_sessions/`, `attachments/`) out of
  git. Rules, skills, hooks and `mcp.json` can still be committed. An existing
  file is left as it is, and files already committed stay tracked.

## [0.2.146] — 2026-12-26 — app 0.3.79

### Security
- With the command sandbox on, a command that asks to run outside it
  (`BypassSandbox`) needs your OK every time, in Auto-Approve too; "always
  allow" and switching to Auto-Approve do not answer it. Read-Only refuses it.
  Before, the model could leave the sandbox by itself, without a prompt.
- With the command sandbox on, workflow scripts (`run_workflow`) are off: their
  Python ran outside the sandbox.
- `.poplolli/hooks.py` no longer runs just because a project has it. Review and
  trust it in Settings → Project hooks; a changed file must be trusted again.

### Added
- `scripts/release_app.sh` now also builds a `.dmg` (drag-to-Applications
  layout) alongside the `.zip`, and publishes both to the
  [public mirror releases](https://github.com/BlacMeW/poplolli-agent-public/releases)
  in addition to the private repo.
- README links to the public releases page for prebuilt `.dmg` / `.zip`
  downloads.

## [0.2.145] — 2026-12-26

### Changed
- Every modal has the same header and close button, opens with focus inside,
  keeps Tab inside, returns focus when closed and is announced as a dialog;
  menus take the arrow keys.
- Question and approval dialogs: full-width numbered choices, keyboard
  control (digits and Enter), an answer summary after sending, and a clear
  "Expired" state once the agent is no longer waiting.

### Fixed
- A question or approval left unanswered for 10 minutes no longer ends the
  turn (or reloads the oMLX model) as if the model had stalled, and the page's
  12-minute watchdog skips that wait too.
- Enter or a digit no longer answers an approval hidden behind Settings or
  another modal.
- Esc closes the modal or menu in front without also stopping the running
  task; the model picker asks and Settings saves as their close buttons do.
- The folder dialog no longer disappears after 2 minutes, opens for folder
  names with quotes, opens only once, reports failures and does not claim to
  switch workspace during a run.
- Desktop GUI approval: no button is focused, so a stray Space cannot approve.
- VS Code: cancelling the workspace folder list no longer opens a second dialog.
- A dialog answered too late no longer shows "Answered" or "Approved".

## [0.2.144] — 2026-12-26

### Changed
- Release & download links in the README and `vscode-extension/README.md`
  now point at the [public mirror releases](https://github.com/BlacMeW/poplolli-agent-public/releases)
  as the primary source (the private repo is only visible to collaborators,
  so the old links looked stale/broken to everyone else). Republished so the
  Marketplace / Open VSX listing pages show the corrected README.

## [0.2.143] — 2026-12-25 — app 0.3.78

### Fixed
- **Empty sessions are no longer saved.** Opening a new conversation and not
  sending anything no longer creates an empty saved session in the session
  store; the session is saved as soon as it has content.

## [0.2.142] — 2026-12-25

### Changed
- `repository`, `bugs`, and `changelog` links now point to the public
  documentation mirror ([poplolli-agent-public](https://github.com/BlacMeW/poplolli-agent-public)).
- No change in behaviour.

## [0.2.141] — 2026-12-25

### Changed
- No change in behaviour. Internal test fix only.

## [0.2.140] — 2026-12-25

### Fixed
- **Queued messages are no longer lost.** **Send now** could drop the next message in the queue, and a model warning could drop a queued one.
- **Queued messages stay with their conversation.** You can no longer switch conversations from the project list while a reply is running, so a queued message or **Stop** can't act on a different one.
- The queue keeps going after a command such as `/help`.
- The send button shows **Stop** again after you queue a message.
- Sending only an image while a reply is running no longer stops the reply.
- Editing a queued message keeps what you were already typing.

## [0.2.139] — 2026-12-25

### Security
- **Other websites can no longer reach the local server.** Before, a page open in your browser could run shell commands through the running app or extension. The server now checks `Host` and `Origin`, and the app and the extension use a new secret token on each start.
- The Browser panel's **Fetch** mode no longer runs a fetched page's scripts with access to the app.
- The local API-key proxy refuses requests from browsers.

### Changed
- Internal: the largest source files were split into smaller modules. No change in behaviour.

## [0.2.138] — 2026-12-24

### Fixed
- **Check for Extension Updates** now updates the IDE you are using (VS Code, Cursor, Antigravity) through that IDE's own store. Before, it always updated VS Code, and it installed from a file, which turned auto-update off. If auto-update is off for Poplolli Agent, the check now tells you and opens the page where you can turn it on.
- **Web search in the extension** now installs `ddgs`, so it can use several search engines without an API key.
- HTTPS works on Macs without Homebrew certificates (macOS app).
- "Model not found" is shown only for a real 404 answer, not for any error text containing "404".
- The browser panel's Copy button does nothing when there is no URL.

## [0.2.137] — 2026-12-24

### Added
- **Code / Chat switch** in the app's composer. Chat mode answers without file or command tools; web search still works. The VS Code extension always stays in Code mode.

### Improved
- **Test sends a real message.** For cloud providers, Test in Settings now sends one short message to the selected model and shows ✓ only when it answers. Otherwise it says why: no answer within 30 seconds, wrong key, model not available, quota reached or host unreachable. Each test uses one request (two for some models).
- **Refresh** always reloads the model list and shows the result. Only models the provider really lists are shown.
- A model that is gone or not offered to your account now gets its own error message.

### Fixed
- "Could not fetch /models" on slow connections: the model list may now take up to 8 seconds instead of 3.

## [0.2.136] — 2026-12-24 — app 0.3.77

### Fixed
- **Sideways scroll bar in the chat.** Long file paths and commands in thoughts, steps, status lines, changed-file lists, notes, errors and approval cards now wrap instead of widening the whole chat. Code blocks and diffs still scroll inside their own box.

## [0.2.135] — 2026-12-23

### Added
- Extension self-update: new command **Poplolli Agent: Check for Extension Updates** and a background check (24h throttle) that downloads the newest VSIX from the VS Marketplace gallery API and installs it via the `code` CLI, bypassing Marketplace auto-update propagation delay.

## [0.2.134] — 2026-12-23 — app 0.3.76

### Added
- **Chutes provider** (OpenAI-compatible, decentralized inference) with live model catalog and per-token USD pricing.
- Free-tier notes for Groq, Cerebras, Mistral, GitHub Models and Cohere shown when a free tier is selected.

## [0.2.133] — 2026-12-23

### Added
- Show the VS Code extension version alongside the app version in the topbar (`ext v0.2.x · app v0.3.x`).

## [0.2.132] — 2026-12-23 — app 0.3.75

### Improved
- **Built-in Poploli Web Search** now uses a multi-tier pipeline: optional Search API key (Tavily or Brave Search API, configurable in Settings → Web search, fetch & crawl), followed by oMLX when running, then `ddgs` multi-engine search (`bing`, `auto`, `yahoo`, `duckduckgo`, `brave` with `us-en` region), and finally the stdlib DuckDuckGo HTML parser as fallback.
- Added `ddgs>=9.0` to `requirements.txt`.

## [0.2.131] — 2026-12-23 — app 0.3.74

### Fixed
- **"Context limit too small" in chats started before 0.2.130.** A saved chat is compacted with the prompt of its last model call, so one saved with hundreds of skills kept failing after the update. The turn is now retried once with a higher threshold; the next turn is back to normal.

## [0.2.130] — 2026-12-23 — app 0.3.73

### Fixed
- **"Context limit too small" after installing many skills.** With small-model mode Off, every global skill (`~/.agents/skills`, `~/.claude/skills`, `~/.gemini/skills`, `~/.poplolli/skills`) was listed in the prompt, up to about 16k tokens. For local models a global skill folder is now loaded only when its list fits the context; the chat names the folders left out. Project skills are always loaded.
- The compaction guard and the Settings hint count the skill list, and sizes learned with and without skills are kept apart.

## [0.2.129] — 2026-12-23

### Fixed
- Re-release of 0.2.128 under a new version, so that an early 0.2.128 build with the blank panel also updates to the fixed page. The extension is otherwise unchanged.

## [0.2.128] — 2026-12-23 — app 0.3.72

### Fixed
- **Blank panel with both drawers open.** A broken edit around the Web On/Off toggle stopped the whole page script. The composer buttons (model, policy, branch, attachments) and clipboard fallbacks lost in 0.2.126 are back.
- **Web Off** now removes every web tool, including the SDK's own search and page reading (Gemini and Vertex too).
- **Web Search / Fetch / Crawl dialog.** HTTPS pages load on Python builds without a CA bundle; search uses oMLX when it is running; a DuckDuckGo human check and failed crawls show as errors instead of "No results"; Esc closes the dialog; its buttons are styled.
- **Web fetch** checks each redirect target before requesting it.
- The composer toolbar stays on one row in narrow panels: the approval policy and web labels turn into icons with tooltips, so the model name stays readable.
- `make js-check` skipped every inline script; it now checks them.

### Added
- Fast hover tooltips that work in IDE webviews.

## [0.2.124] — 2026-12-23 — app 0.3.70

### Changed
- **Official provider SVG icons (`index.html`).** Replaced placeholder provider glyphs with official `lobe-icons` SVGs for oMLX (bird logo), Gemini, OpenAI, Anthropic, OpenRouter, Groq, DeepSeek, Mistral, xAI, NVIDIA, Moonshot, Qwen, MiniMax, Zhipu/Z.AI, Together, Fireworks, and Ollama.

## [0.2.123] — 2026-12-23 — app 0.3.69

### Added
- **Step checklist card, numbered approval UI & provider icons (`index.html`).** Upgraded `.step-checklist` with a surface card and 4-dot animated spinner for active steps, upgraded `.approval-card` with numbered options (`1`–`3` + `Enter` submit), and added inline SVG provider icons (`providerIconHtml()`) to the Model Picker sidebar and composer model pill.

## [0.2.122] — 2026-12-23 — app 0.3.68

### Changed
- **Chat UI/UX polish (`index.html`).** Added `@status` and `@tree` with descriptions to `@mention` autocomplete and `/help`, added `ArrowUp`/`ArrowDown`/`Enter`/`Tab`/`Esc` keyboard navigation for `/` and `@` menus, centered wide-screen chat content (`max-width: 860px`) including `.live-status` and `.approval-card`, and added horizontal scroll for wide `.md-table` tables.

## [0.2.121] — 2026-12-23 — app 0.3.67

### Added
- **Workspace awareness & `@status` / `@tree` mentions (`context_builder.py`, `sdk_client.py`).** Added `load_workspace_overview()` (injected in normal-context paid mode), `.gitignore`-aware `list_workspace_files()`, workspace file discipline in `SYSTEM_PROMPT`, and `@status` / `@tree` prompt mentions.

## [0.2.120] — 2026-12-23 — app 0.3.66

### Added
- **Quality gates, UI smoke test & provider fallback warning.** Added `make js-check` / `make check` (`Makefile`), Python/JS syntax checks in CI (`.github/workflows/tests.yml`), `.githooks/pre-commit`, `smoke` mode in `scripts/cdp_ui_check.py`, and a fallback warning in Studio Settings when live model discovery fails.

## [0.2.119] — 2026-12-23 — app 0.3.65

### Fixed
- **`skills_paths` + `inline_skills` conflict (`sdk_client.py`).** Skip `skills_paths` when `inline_skills` is provided so `LocalAgentConfig` never fails validation with both set.

## [0.2.118] — 2026-12-23 — app 0.3.64

### Added
- **Token-aware global skill discovery (`context_builder.py`, `sdk_client.py`).** Added `discover_skill_dirs()` to load project-local skills first and include global skill directories (`~/.poplolli/skills`, `~/.gemini/skills`, `~/.claude/skills`, `~/.agents/skills`) when not in small-model or free-tier token-saving mode.

## [0.2.117] — 2026-12-23 — app 0.3.63

### Added
- **Expanded project rule & skill discovery (`context_builder.py`, `sdk_client.py`).** `load_project_rules()` now also reads `.md`, `.mdc`, and `.sh` files from `.poplolli/rules`, `.poplolli/guidelines`, `.poplolli/hooks`, `.gemini/rules`, `.claude/rules`, `.agents/rules`, `.agent/rules`, and `.cursor/rules`, indexes `.sh` scripts inside project skill directories, and adds `.gemini/skills` and `.poplolli/skills` to `skills_paths`.

## [0.2.116] — 2026-12-22 — app 0.3.62

### Added
- **Apple Silicon (`M1`–`M6`) hardware detection & oMLX memory tuning.** Detects chip family/tier and unified RAM (`detect_apple_silicon()`), computes safe GPU/resident model budgets and SSD-safe oMLX settings (`recommend_omlx_profile()`), exposes `GET /api/omlx/hardware` and `POST /api/omlx/hardware/apply`, and adds **Tune for this Mac** in Settings → oMLX server.

## [0.2.115] — 2026-12-22 — app 0.3.61

### Fixed
- **Studio `get_or_create()` `service_tier` parameter (`web_ui.py`).** Added `service_tier` to `StudioSessionManager.get_or_create()`, its session cache key, and `build_client()` kwargs so chat turns no longer raise `unexpected keyword argument 'service_tier'`.

## [0.2.114] — 2026-12-22 — app 0.3.60

### Added
- **Gemini / Vertex `ServiceTier` support.** Settings → Agent Behavior now exposes *Service Tier (Gemini / Vertex)* (`Default`, `Standard`, `Priority`, `Flex`), wired through `settings_store.py`, `web_ui.py`, and `sdk_client.py` (`GeminiModelOptions` on `GeminiAPIEndpoint` and `VertexEndpoint`).

## [0.2.113] — 2026-12-22 — app 0.3.59

### Fixed
- **OpenCode & gateway model filtering (`providers.py`).** `fetch_remote_models()` now filters out non-chat modalities (`type != "chat"`) and models whose `api` / `recommended_api` metadata excludes `chat-completions` (such as Anthropic Messages, Gemini Interactions, OpenAI Responses-only, video, image, embedding, and speech models).
- **Cloudflare User-Agent in auth proxy (`openai_auth_proxy.py`).** `_build_forward_headers()` sets `User-Agent: poplolli-agent/<version>` when missing or `Python-urllib/*` to avoid Cloudflare `403 error 1010` blocks.

## [0.2.112] — 2026-12-22 — app 0.3.58

### Added
- **Appearance settings in Studio.** Settings → Appearance now exposes *Theme mode* (`Auto`, `Dark`, `Light`) and *Theme color* (`Default`, `Ocean`, `Grape`, `Forest`, `Sunset`, `Rose`, `Mono`, `Candy`) directly in the modal.

### Fixed
- **Web Studio UI (`index.html`)**: defined missing `newConversation()` and `addLog()` helpers; fixed dead `"right-collapsed"` / `"left-collapsed"` / `inspectorFilesTab` panel & tab reveal selectors; preserved active conversation selection when deleting another session; guarded `sendTask()`'s `finally` cleanup against overlapping turns; awaited `ensureConvLoaded()` before exporting unopened sessions.
- **VS Code Extension (`extension.js`)**: cleared `serverStarting` in `stopServer()` and guarded superseded startup promises; relayed `ideTheme` on `studioReady` and in standalone `openStudio` panels; disposed `_themeSub` on webview disposal.
- **Python Backend**: prevented `AgentRun.run()` from treating non-content `StreamEvent`s (`error`, `status`, etc.) as `final_text`; preserved pre-existing staged git changes in `create_checkpoint()` using `git write-tree` / `git read-tree` and returned `ok: False` on unborn repos; added deadline-aware `selectors` polling and post-handshake `notifications/initialized` in `_probe_stdio_discovery()`; added thread-safe locking and unique temp files in `settings_store.py` and `sessions_store.py`; fixed cross-thread streaming state tracking in `gui.py`; made `RateLimiter.acquire()` atomic under `_file_lock()`; allowed `BACKEND_LITERT` without `GEMINI_API_KEY` in `check_credential_for_backend()`.

## [0.2.111] — 2026-12-21 — app 0.3.57

### Changed
- **A nicer walking cat, same design.** Only the side view is redrawn, at twice the detail (32×28) in the original style: flat body colour, belly tint, pink ear and nose, 1×2 eye, far limbs dimmed, no outline. It has the front view's head turned sideways with two ears and a short snout, a loaf-shaped body, and an S-curved tail with a light tip. The legs step in diagonal pairs (back, lift, forward, plant) instead of bobbing, and the body dips with each step. The front view is unchanged.

## [0.2.110] — 2026-12-21 — app 0.3.56

### Changed
- **The original Lolli cat is back.** The first 16×14 pixel cat (48×42 on screen) returns, with its own walk and its original alert, food bowl, yarn ball and confetti; the 32×28 chibi tabby redraw is retired. The cat colour setting (yellow default), peekaboo and the idle tricks stay, now on the original drawing.

## [0.2.109] — 2026-12-21 — app 0.3.55

### Added
- **Lolli cat colour setting.** Settings → Agent Behavior → *Lolli cat colour*: yellow (new default), orange, purple, gray, black (with yellow eyes), white, pink, or follow the accent palette.
- **Peekaboo.** After a quiet spell the perched cat sinks behind the composer's top edge and peeks out with just its head, looking around (and later dozes off there). A click, or a run starting, pops the whole cat back out with a hop and a heart.

### Changed
- **A cuter cat.** Chibi proportions (big round head, round eyes with two catchlights, soft blush, "w" mouth, stubby legs), an outline in a darker shade of the body colour, tabby stripes, and a candy-pink collar with a little charm. The cat is now 64×56 (was 48×42), so each sprite pixel is exactly 2 CSS px and stays crisp on 1× screens.
- **Alert, food bowl, yarn ball and confetti** are redrawn at the same 32×28 resolution as the cat.

## [0.2.108] — 2026-12-21 — app 0.3.54

### Changed
- **The Lolli cat is redrawn at twice the detail (32×28).** Same on-screen size, half-size pixels, so every animation still lines up. The walking cat is a real side-view cat now: round head with two ears, muzzle and bigger eye, arched back, white bib and toes, near legs thick and far legs shaded behind, and an S-curved tail with a light tip. Its legs step in diagonal pairs (back, lift, forward, plant) instead of bobbing in place. The sitting cat gets a round head with fluffy cheeks, 3×3 eyes with catchlights, a white muzzle with a little "w" mouth, a pear-shaped body with a white belly, and white toes. The heart and sleep z's are redrawn at the same resolution.

## [0.2.107] — 2026-12-21 — app 0.3.53

### Added
- **Nine new cat tricks.** The idle Lolli cat now also yawns (mouth opens, eyes squeeze shut), stretches long and low, kneads ("making biscuits"), scratches behind its ear with a hind paw, bats a rolling ball of yarn, sneezes (with little puffs), tucks into a bread loaf, does the butt-wiggle-then-pounce, and gives a slow "I love you" blink.
- **Eyes follow the pointer.** The cat glances one pixel toward your mouse (and up when it's well above); off while asleep, sad, busy or walking.

### Changed
- **Existing animations polished.** A soft ground shadow shrinks and fades as the cat leaves the floor (hop, jump, zoomies, pounce, party, stretch); the idle tail sways through five held poses instead of two; blinks now mix a single blink with a quick double blink; ears perk when hovered; the sad cat's ears actually flatten; the sleeping cat breathes; petting adds pink cheek blush; the finish party throws pixel confetti with happy eyes. Reduced-motion users still get a still cat.

## [0.2.106] — 2026-12-21 — app 0.3.52

### Fixed
- **Ctrl-C during a run now aborts cleanly.** Pressing Ctrl-C mid-run raised `NameError` because `UserAbort` wasn't imported in `agent.py`; the abort handlers in the GUI/CLI never saw a proper abort. Fixed the import and added a regression test. Also removed some dead code in `providers.py` / `web_ui.py`.

## [0.2.105] — 2026-12-21 — app 0.3.51

### Added
- **Model-switch confirm dialog.** Pressing Done in the model picker now snapshots the provider/model that was active when the picker opened. If you changed provider or model, a confirmation dialog asks before the switch is applied; Cancel (or Escape / clicking the backdrop) reverts the picker to the previous selection. With no change, Done still just closes the picker as before.

## [0.2.104] — 2026-12-21 — app 0.3.50

### Changed
- **The side-profile cat got a full redraw.** New S-curved tail with a light tip, a raised high-chest back line with a tucked belly, a taller far ear for depth, and a rounded haunch with a raised knee line — so the walking cat reads as an elegant real cat instead of a blocky loaf.

## [0.2.103] — 2026-12-21 — app 0.3.49

### Changed
- **The cat parades in side profile much more often.** The idle fidget cadence drops from 45s to 25s, and idle fidgets are now biased toward the side-profile stroll/sprint walks (~1 in 3 idle fidgets is a side walk instead of the old ~1 in 6).
- **Click-to-stroll.** Patting the mascot now triggers a proud side-profile stroll ~80% of the time (the rest still get the pounce + hop), so the side-view walk is easy to see on demand.

## [0.2.102] — 2026-12-21 — app 0.3.48

### Changed
- **The composer bot is a pixel cat now.** The Lolli bot (and its lollipop candy fuel gauge) is replaced by a pixel-art cat mascot with a swaying tail, candy-colored ear insides, whiskers, and a belly patch. It walks around in side profile (dash + pounce animations) while the agent works.
- **Eating fidget while tools run.** A food bowl and kibble crumbs appear next to the mascot during tool activity, and a heart pops on completion, replacing the old candy fuel drain and the compaction burp animation.
- **Reduced motion respected.** With `prefers-reduced-motion`, the mascot stays still: no walk cycle, tail sway, or fidget animations.

## [0.2.98] — 2026-12-20 — app 0.3.47

### Added
- **Per-turn cost limit (Budget tier).** A new **$ / turn cap** field stops a single task once it has cost that much. The check runs before each tool step and stops the turn cleanly with a message. The SDK token budget is set as a backstop for a turn with no tool steps (`BudgetConfig(max_total_tokens=...)`, the cap at the input price).
- **Cached input has its own price.** Providers bill repeated prompt prefixes (cached input) at a discount, and the SDK reports them, but spend counted them at the full input price. A new **$ / 1M cached** field holds that price. Left empty, it is OpenRouter's listed cache price when there is one, 10% of the input price for Gemini and Vertex, and otherwise the input price, which can only overstate the spend.

### Changed
- **Spend is counted at each model call.** Spend and daily tokens were added when a turn ended, so a long turn could go well past the daily $ cap before anything stopped it. They are now counted from the running usage at each model call, and the final usage only adds what is left. The daily cap now stops a turn in the middle, like the daily request limit.
- **The usage line shows cost.** With prices set, it shows this turn's cost and today's spend against the caps (for example "$0.042 this turn of $0.50 · $0.31 of $1.00 today"), and the cached share of the input ("8.1K cached (58%)").
- **Budget keeps your small-model mode.** Save tokens switched small-model mode to Middle on the Budget tier too, which turned off subagents and some tools for paid users. Middle is now automatic only on the Free tier. Budget still gets the other Save tokens settings (lower thinking, 4k tool output, compaction at 32k).
- **No "switch model" button on a Budget stop.** The button that offers a model with its own free quota no longer appears when a Budget dollar cap stops a turn.

## [0.2.97] — 2026-12-20 — app 0.3.46

### Changed
- **Rate limits count every model call, not every turn.** One agent turn makes many model calls (one after each tool step), and providers count each of them against requests per minute and per day. Poplolli counted one per turn, so a free-tier turn could run past the limit and end in a 429. Each model call after the first is now counted, including the summary request of a context compaction.
- **Turns pace themselves before the next step.** When a request-per-minute limit is reached in the middle of a turn, an SDK `PreToolCallDecideHook` waits before the next tool step (with a "🚦 … Waiting Ns" note) instead of letting the provider refuse it. If a daily limit is reached, or the wait would be longer than 3 minutes, the turn stops cleanly with a message, before the provider refuses the request, and no provider cooldown is started.
- **Gemini limits are counted per model.** Gemini's free quotas belong to each model, so the counters (and the Usage panel) are now per model. Counts saved under "gemini" before this version are not carried over.
- **Free tier uses less per turn.** With the Usage tier set to Free, Save tokens now also uses small-model mode Middle (no subagents) unless you chose On, and a turn is capped at a quarter of the daily request limit (at least 10 model calls) unless you set Max model calls yourself.

### Added
- **Switch to a model with its own free quota.** When a Gemini model's daily limit is reached, the error offers a button to switch to the next smaller model (Pro → Flash → Flash-Lite), when that model is in the model list.

## [0.2.96] — 2026-12-20 — app 0.3.45

### Fixed
- **The color theme you choose is kept.** The theme (Light / Dark / Auto) was saved in `settings.json`, but the extension always opens the studio with `theme=auto`, and at startup that forced Auto over the saved choice. The next settings save then wrote "auto" back, so the macOS app, which shares the settings, went back to Auto too. The saved theme is now used at startup everywhere. The IDE or OS appearance still decides the colors while the theme is Auto.

## [0.2.95] — 2026-12-20 — app 0.3.44

### Changed
- **Small-model mode Auto picks Middle for local models with a large context.** Auto used to turn small-model mode On for every local model. It now picks **Middle** when the model reports a context of 48k tokens or more (for example a 131k oMLX model), where Middle's ~2.5k extra tokens are a small share, for the normal prompt, web search and `finish`. Smaller or unknown contexts (and LiteRT) still get On; cloud providers still get Off. The **Switch small-model mode to Auto** button on the "threshold raised" note now appears only when Auto would pick a smaller set than the current one.
- **MCP results scale with the room left.** An MCP tool result larger than the SDK's limit (4 KB by default) is saved to a file that the model opens with `view_file`, instead of going into the context. When MCP servers are attached, the limit is now 40% of the room left, the same share as `run_command` and `view_file`, at 3 characters per token, between 4 KB and 32 KB (`CapabilitiesConfig(mcp_max_output_bytes=...)`). A value you set yourself is kept. In small-model mode Middle at a 32k threshold it is about 22 KB.

## [0.2.94] — 2026-12-20 — app 0.3.43

### Added
- **`view_file` fits the room left.** One `view_file` call showed up to 800 lines (the harness limit, which the SDK has no setting for), which could take most of a small context. Before each call, an SDK `PreToolCallDecideHook` now reads the file and narrows `StartLine` / `EndLine` (`HookResult(modified_args=...)`) to the lines that fit 40% of the room left, the same share `run_command` output gets, at 3 characters per token. The harness still tells the model how many lines the file has, so it reads the rest with a line range. With small-model mode Off at a 32k threshold that is about 10,900 characters (about 120 lines of 90 characters); Middle about 22,000; On about 28,700. With large contexts (cloud at 64k, or a 131k oMLX model) it stays 800 lines. A smaller range the model asks for is kept, and the call is never denied: missing, binary or unreadable files are left as they are. In a live run on oMLX (Off, 32k), reading a 4,000-line file without a range showed 265 lines instead of 800.
- **Measured tool and instruction sizes are saved.** The compaction guard learns the size of the tools and instructions from the first model call of a new chat. It used to keep it only in memory, so after each restart the first chat used the estimate (17k / 10k / 6k). It is now saved in `~/.poplolli-agent/fixed_prompt_sizes.json` (shared by the app and the extension), per provider, model, small-model mode and Lolipop toolset. The file is tagged with the SDK version and ignored after an SDK update, because the tool schemas change. A broken file is ignored.

## [0.2.93] — 2026-12-20 — app 0.3.42

### Added
- **Small-model mode "Middle".** Settings → Small-model mode now has a middle step between On and Off. It keeps the normal system prompt (On uses the SDK's shorter MINIMAL prompt) and the tools a coding chat uses: run command, view / create / edit file, code search (`search_directory`, `find_file`, `list_directory`), web search (`search_web` / `read_url_content`, or the oMLX web tools when oMLX is running) and `finish`. It turns off subagents, `run_workflow`, `schedule` and `generate_image`, which together take about 8k tokens of tool schemas and instructions. `ask_question` stays when Interactive is on. Measured on oMLX (first model call, model tokens): On 5,389, **Middle 7,993**, Off 14,705; with Lolipop `code` attached: 5,944 / **9,895** / 16,606. It uses the SDK's `CapabilitiesConfig(enabled_tools=..., enable_subagents=False)`, not `config.lightweight()`.
- Auto is unchanged: On for local providers, Off for cloud providers.
- The compaction guard has its own estimate for Middle (10k model tokens, then learned from the first model call), so its minimum threshold is 22k instead of 32k with small-model mode off. Its note suggests setting small-model mode to On to go lower. `GET /api/context-budget` also returns `tool_set` (`small` / `middle` / `full`).

## [0.2.92] — 2026-12-20 — app 0.3.41

### Added
- **One click to small-model Auto from the "threshold raised" note.** When the compaction guard raises the threshold for a local model while small-model mode is off, the note now has a **Switch small-model mode to Auto** button. It sets small-model mode to Auto in Settings (on for local models), saves it, and your next message uses it, with about 6k tokens of tools and instructions instead of about 17k. It is not offered when small-model mode is already on, or for cloud providers, where Auto keeps it off.

## [0.2.91] — 2026-12-20 — app 0.3.40

### Added
- **The context meter shows the fixed part and the chat separately**, for example "16.6k fixed · 9.1k chat / 32.0k". The bar has two segments: tools and instructions (muted), which are sent with every request and do not shrink when the chat is compacted, and the conversation (accent colour). The fixed size is the compaction guard's measurement from the first model call of a new chat; until then it is an estimate, shown with "~". The tooltip explains both parts.

## [0.2.90] — 2026-12-20 — app 0.3.39

### Fixed
- **Compaction notes still showed one per compaction during a turn.** The merge added in 0.2.89 looked at the last row of the chat, but while a turn runs that row is the live status line (dots and phase), so every compaction added a new note. It now looks past the live status line and the typing indicator, so back-to-back compactions show one "Context compacted ×N" note.

## [0.2.89] — 2026-12-20 — app 0.3.38

### Changed
- **Command output scaled to the room left.** One `run_command` result could take up to 8,000 tokens (a quarter of the model's context, at most 8,000). It is now also capped at 40% of the room left once the tools and instructions are in (compaction threshold minus the fixed prompt), with a floor of 1,024 tokens. With small-model mode off at a 32k threshold that is about 3,600 tokens; with small-model mode on, or on cloud models, it stays 8,000. In a live run, `cat` of a 108k-character file now adds about 2.8k tokens to the context instead of 5.8k. This uses the SDK's `ToolOutputTruncationConfig`, which applies to `run_command`; `view_file` keeps its own 800-line limit and MCP tools their 4 KB output limit.
- **Back-to-back compactions share one note** in the chat, with a count ("Context compacted ×6 — …"), instead of one note each.

## [0.2.88] — 2026-12-20 — app 0.3.37

### Fixed
- **Context meter adding two model calls together.** The meter could show more than the threshold without any compaction (for example "38.3k / 32k"). It took a reading only when a tool call or tool result arrived, and the SDK reports one running token total per turn, so a model call with no tool chunk before the next one (thinking, then a tool call) was added to the next call's reading. It now reads at every chunk, so each model call is shown on its own (the same run now shows 19.0k and 19.3k).

## [0.2.87] — 2026-12-20 — app 0.3.36

### Changed
- **Project rules, `@` mentions and resumed-chat history now scale with the model's context.** They used to have fixed caps (rules 8,000 characters, `@file` / `@diff` / `@selection` 12,000 together, `@terminal` 6,000, resumed history 8,000). Each now gets a share of the room left once the tools and instructions are in (compaction threshold minus the fixed prompt, as the compaction guard measures it): rules 15%, mentions 25%, resumed history 15%, `@terminal` half the mention cap. Bounds: rules 1,000–16,000, mentions 2,000–48,000, `@terminal` 1,000–24,000, history 1,000–16,000 characters. For example, with small-model mode off at a 32k threshold, `@` mentions get about 7,000 characters; with it on, about 18,000; large cloud contexts get up to 48,000.
- Text cut to fit now says so, for example "[truncated: 6787 of 108031 characters shown; use view_file on web_ui.py for the rest]", so the model knows to read the rest. `@diff` and project rules say so too, and `@selection` now shares the mention budget with files and the diff.

## [0.2.86] — 2026-12-19 — app 0.3.35

### Fixed
- **Context meter after a compaction.** Right after the chat was compacted, the meter could show more than the threshold (for example "46.5k / 32k"). The SDK reports one running token total per turn, and the compaction's own summary request (which carries the whole old history) is part of it. Readings above the threshold right after a compaction are now skipped, and the meter is hidden until the next model call reports the new, smaller context.

## [0.2.85] — 2026-12-19 — app 0.3.34

### Fixed
- **"Agent max token limit error" with a low compaction threshold.** When the chat is compacted, the SDK harness sends the tools and instructions plus the newest step to the summary model, and refuses the request if that is larger than the threshold. With small-model mode off, the tools and instructions alone take about 22k tokens as the harness counts them, so a threshold of 16k could never compact. The threshold is now raised to what compaction needs (tools and instructions + 8k for the newest step), and the chat shows a note once, for example "Compaction threshold raised from 16k to 32k". Your saved setting is not changed.
- The size of the tools and instructions starts from a measured estimate (about 17k model tokens with small-model mode off, 6k on) and is then learned from the first model call of a new chat, per provider, model, small-model mode and Lolipop toolset. If it turns out bigger, the next turn uses a higher threshold.
- The threshold is never raised past the model's own context window: for such a model the chat says the model is too small for these tools instead.
- If the error still happens, the chat explains it ("Context limit too small": the size of the tools and instructions, the limit, and the two fixes) instead of "Model backend error".

### Added
- Settings → **Compaction**: shows the minimum for the current setup (provider, model, small-model mode, Lolipop toolset). `GET /api/context-budget`.

## [0.2.84] — 2026-12-19 — app 0.3.33

### Added
- **Verify loop: the agent checks its own work.** Set a **Verify command** for the project in Settings (for example `pytest -q` or `npm test`; **Detect** suggests one from `pyproject.toml`, `package.json`, `Makefile`, `Cargo.toml` or `go.mod`, and **Save** keeps it). When the agent finishes a turn in which it created or edited files, the command runs in the project folder. If it fails, the agent gets the output and keeps working in the same turn to fix it, up to **Max check rounds per turn** (default 2, up to 5). The chat shows each round (⏳ running, ✓ passed, ✗ failed with the output). This uses the SDK's `StopHook`.
- The command is saved for that project in your settings only, never read from the repository or the chat request, because it runs without asking. It runs outside the OS sandbox. It does not run after a turn that stopped on an error, a budget or quota limit, or Stop; Stop also ends a running check. A check that runs longer than 10 minutes is stopped and reported, without another round.

## [0.2.83] — 2026-12-19 — app 0.3.32

### Added
- **`@selection`, `@current` and `@problems` in the IDE.** In VS Code (and Cursor / Antigravity IDE), type `@selection` to send the code selected in the editor (with its file and line range), `@current` to attach the file you are working in, or `@problems` to send the errors and warnings the IDE reports for the workspace (up to 50, errors first). The selection is remembered after you click into the chat. They show in the `@` menu inside the IDE only. `@current` reads only files inside the project.
- **Poplolli Agent: Add Selection to Chat.** Right-click in the editor, or press `Cmd+Alt+L` (`Ctrl+Alt+L` on Windows/Linux), to put `@selection` (or `@current` when nothing is selected) into the chat box.
- **Diff of the agent's turn in the IDE's diff editor.** Click a file name in a turn's "files changed" list, or Review, to compare the file with how it was before that turn (the turn's checkpoint), not with the last commit. A file the turn created shows as new. Without a checkpoint it opens the git change as before.

### Fixed
- **Reading the IDE clipboard.** The extension's clipboard reply never reached the chat page (it was posted to the iframe element, not its window), so that path always timed out after 2 seconds.

## [0.2.82] — 2026-12-19 — app 0.3.31

### Added
- **Code search without approvals.** The SDK's `search_directory` (grep), `find_file` and `list_directory` are now on for every provider, also in small-model mode. The SDK keeps them off by default, so the agent used to search with `run_command`, and in Ask mode each `grep` or `ls` waited for your OK. They only read, so a search inside the project runs without asking. A search outside the project (for example `/etc` or `~`, also through a symlink) still asks in Ask mode and is refused in Read-only mode, because the SDK's workspace confinement covers only the file tools.

## [0.2.81] — 2026-12-19 — app 0.3.30

### Added
- **Web search for every model through oMLX.** When oMLX is running, agent runs with any provider (LM Studio, Ollama, LiteRT, NVIDIA NIM, OpenAI, Claude, OpenRouter and the rest) get `omlx_web_search` and `omlx_web_fetch`, which use the search provider set in oMLX. Before, only the oMLX provider had them. They only read, so they run without an approval prompt. Gemini and Vertex keep the SDK's own `search_web` unless small-model mode is on. Where the oMLX tools are attached, the SDK's `search_web` / `read_url_content` are hidden so the model sees one search tool.
- **Settings → Web search via oMLX.** Auto (on when oMLX answers) or Off, plus an optional oMLX URL for a server that is not on `http://127.0.0.1:8000/v1`.

## [0.2.80] — 2026-12-19 — app 0.3.29

### Fixed
- **Deleting sessions in Session Manager.** The 🗑️ button did nothing in the VS Code extension: it asked for confirmation with a browser dialog, which the IDE's webview blocks without showing it. Click it twice instead (the first click shows "Click again"). Sessions saved in the old global folder are now deleted too, so they no longer come back after a refresh. A running turn no longer blocks deleting *other* sessions.
- **Renaming sessions.** Rename (✏️ in Session Manager, ✎ or double-click in the sidebar) used a browser prompt that the IDE also blocks. The title now turns into a text field: Enter or clicking away saves, Escape cancels.
- **Revert to checkpoint.** The ↺ button used a blocked confirmation dialog too, so it never reverted in the IDE. Click it twice instead.

## [0.2.79] — 2026-12-19 — app 0.3.28

### Added
- **Recovery when an oMLX model stalls.** If an oMLX run produces no output for 10 minutes, the app stops the run, unloads and reloads the model in oMLX, and continues the conversation with a prompt to pick up where it stopped and check what was already done. This happens once per turn, and the chat shows each step. It also applies to the Local provider when its server is oMLX.
- **Turn time limit setting.** **Settings → Turn time limit (min)** stops a chat turn after the number of minutes you choose. A limit you set is never retried.

### Changed
- **No 30-minute cap on a turn by default.** Turns used to stop after 30 minutes (server and browser) even while the agent was still working. Now there is no limit unless you set one. A run with no output for 10 minutes is still stopped (or recovered, with oMLX). A run that only sends small status events is stopped after 30 minutes with no real output.

### Fixed
- Runs longer than 30 minutes no longer stop showing as busy.

## [0.2.78] — 2026-12-19 — app 0.3.27

### Fixed
- **Long turns no longer time out at 15 minutes.** The chat page's stall watchdog stopped any turn 15 minutes after it *started*, even while the agent was still producing output, and always blamed "no data for over 11 minutes". It now stops a turn only after 11 minutes with no real agent progress (thought, token, tool call or result, usage, compaction), or after 31 minutes in total, matching the server's own 600 s / 1800 s limits. Time spent waiting on an approval or a question no longer counts, and the banner says which limit was hit.
- **Context meter after compaction.** After a context compaction the meter could show the turn's whole cumulative prompt total (e.g. `1226.3k / 32.0k`) instead of the current context size. The compaction hook no longer resets the prompt-token baseline, so the next reading is the size of the next (smaller) request.

## [0.2.77] — 2026-12-19 — app 0.3.26

### Added
- **oMLX provider.** A new **oMLX (Apple silicon)** provider sits at the top of the list and uses oMLX's own APIs as well as the OpenAI-compatible chat API. Chat still runs through the SDK's `LocalOpenAIAgentConfig`.
  - The model list comes from `/v1/models/status`. Speculative-decoding drafts (DFlash) and hidden models are left out, the model in memory is marked `● loaded`, and the Reasoning filter follows the reasoning levels the server reports.
  - Context size uses the window the server actually serves (`max_context_window`).
  - Before a run, an unloaded model is loaded with `POST /v1/models/{id}/load`. The call waits until the model is in memory and says why a load fails: not enough memory, server busy, unknown model or API key needed.
  - **Test** shows the server version, loaded models, tokens per second and the prompt-cache hit rate (`/api/status`).
  - Optional API key: `OMLX_API_KEY` or the provider settings.
- **oMLX server panel in Settings.** It shows the memory used and the memory pressure, speeds, running and waiting requests, and the selected model's state. **Load model** and **Unload model** buttons act on the selected model. **Unload the previous model when switching** (off by default) frees the last model's memory before a different one loads.
- **Exact token count in the composer.** With oMLX, the composer shows how many tokens your message is (`47 tokens`), counted by the selected model's tokenizer (`/v1/tokenize`).
- **Web search for local models.** Agent runs with oMLX get `omlx_web_search` and `omlx_web_fetch`, which use the search provider set in oMLX. They also work in small-model mode, and because they only read, they run without an approval prompt.
- A warning before a run when oMLX reports memory pressure.

### Changed
- Local servers are labelled by what they report instead of by port. A server counts as oMLX only when every model it lists is `owned_by: omlx`. A listing that mixes oMLX models with cloud models (such as lolipop-mcp's proxy on :8001) is labelled **Proxy** and stays under the generic Local provider.

## [0.2.76] — 2026-12-19 — app 0.3.25

### Added
- **Click the idle Lolli bot to see this chat's token use.** It shows the session total (`Σ 37.3K`), and the tooltip adds how full the context is (`Σ 37.3K tokens this session · context 6%`). A chat with no tokens yet still gets the hello heart.

### Fixed
- **Token use survives a reload.** Saved chats now keep the session token total and the last context report, so after reloading (or reopening the app) the context meter, Lolli bot's candy gauge and its Σ note come back. Chats saved before this version pick them up after their next run.

## [0.2.75] — 2026-12-19 — app 0.3.24

### Added
- **Lolli bot's candy is a context fuel gauge.** The candy shows how much context is left before compaction: full for a new chat, one row used up per quarter of the compaction threshold, the last row blinks from 80%, and an empty candy flashes dark red.
- **Lolli bot burps when the context is compacted.** It squashes and stretches with its eyes shut, little pixel puffs rise, and the candy refills row by row. The candy stays full until the next model call reports the new context size.
- **Token and context notes from Lolli bot.** At 80% of the compaction threshold it warns once (`! ctx 85%`), near the daily token cap (90%) it warns once (`! TPD 92%`), and after a run it shows the session total (`Σ 12.3K`). Each warning re-arms when usage drops again.

### Changed
- **Compact bubbles show the icon alone.** Steps, approvals, questions, errors and run time show only their pixel icon; only token and context numbers keep a small badge. Hover the bot for the full text, which it now keeps in its tooltip. Turn **Compact bubbles** off in Settings for the icon plus full text.

### Fixed
- Lolli bot no longer vanishes when its saved position is corrupt (missing or non-numeric coordinates); it perches on the composer instead. Double-clicking the bot to send it home also wakes it.

## [0.2.74] — 2026-12-19 — app 0.3.23

### Changed
- **Lolli bot bubbles use pixel icons.** Each step now has a small 7×7 pixel icon drawn in the bubble's glow colour: dots that light up in turn for thinking, a pencil for writing, ▶ for preparing the next action, an hourglass while waiting for the model, a gear for tools, ! and ? when the agent needs you, ✕ for errors, ✓ when done and a heart for hello. Frequent steps (thinking, writing, preparing, waiting) show the icon alone; tool runs, approvals, errors and run time keep short text (`⚙ read_file`, `! OK? write_file`, `✓ 12s`), with file paths shortened to the file name. The full status stays in the bot's hover tooltip and in the status bar.
- **New setting "Compact bubbles"** (on by default). Turn it off to show the icon with the full status text.

## [0.2.73] — 2026-12-19 — app 0.3.22

### Added
- **More Lolli bot animations.** After ~45s of quiet it falls asleep: eyes shut, slow bob, desaturated candy, and floating pixel z's. It wakes instantly on any interaction (click, drag, mood or busy changes). It does a 2-second party dance (wiggling candy, tapping feet, rocking side to side) right after the "Done in Xs!" hop, and its candy catches a sparkle glint every few seconds. The happy hop now squashes and stretches. All of it respects the system "reduce motion" setting.
- **Shift-click hides Lolli bot.** A small "Lolli" pill appears where she perched; click it (or re-enable the bot in Settings) to bring her back. The choice survives reloads.

### Changed
- **Chat replies report only what the UI cannot show.** The system instructions now tell the agent not to repeat tool calls, file diffs, approvals or status that the chat UI already displays, and instead surface design reasoning, verification results (tests, lint), risks and recommended next steps. The guidance is appended even when a custom system prompt is used.

## [0.2.72] — 2026-12-19 — app 0.3.21

### Added
- **Pixel font for the Lolli bot speech bubble:** [Departure Mono](https://github.com/rektdeckard/departure-mono) by Helena Zhang (SIL Open Font License 1.1, licence bundled next to the font). The font is served by the app itself, so it works offline in the Mac app and in the IDE extension.
- **Drag Lolli bot anywhere in the window.** It floats where it is dropped (above the chat, below menus, dialogs and side panels) and keeps its place relative to the window size. Dropping it near the composer's top edge, which lights up while dragging, perches it on the box again. Double-click sends it home. Near the top of the window the bubble opens below the bot.

## [0.2.71] — 2026-12-19 — app 0.3.20

### Added
- **Lolli bot speech bubble.** A small see-through bubble above the bot shows the current step ("Running: read_file", "Thinking"), "Need your OK: <tool>" or "I have a question for you" while it waits for you, "Oops: <reason>" when a run fails, and "Done in 42s!" when a run finishes. Clicking the bot shows the current status. Styled as glowing mono text on a tinted, blurred grid panel (neon on dark, deeper ink on a frosted panel in the light theme). It can be turned off with **Lolli bot speech bubbles** in Settings.
- **Drag Lolli bot** left or right along the top edge of the composer. The position is remembered; double-click returns it to the default spot. Near the left edge the bubble opens to the right.

## [0.2.70] — 2026-12-19 — app 0.3.19

### Added
- **Lolli bot reacts to what needs you.** While an approval or question is waiting, it waves an arm and shows a blinking "!". When a run fails, it greys out, droops its candy, squints and sheds a tear for a few seconds instead of the happy hop.

### Fixed
- Lolli bot no longer covers the context-usage meter at the right end of the composer's context bar.

## [0.2.69] — 2026-12-19 — app 0.3.18

### Added
- **Lolli bot**, an animated pixel mascot perched on the composer: it bobs and blinks when idle, walks with a wobbling lollipop while a run is in progress (also for runs in another window), and hops when a run finishes or when clicked. Its body follows the selected accent palette (brand purple on the default palette), and it stays still under reduced-motion. It can be hidden with the new **Lolli bot** switch in Settings → Agent Behavior.

## [0.2.68] — 2026-12-19 — app 0.3.17

### Added
- **LiteRT backend settings** in the Web Studio/IDE settings: backend selector (`auto` / `gpu` / `cpu` / `npu`) and a speculative-decoding toggle. The choices are persisted per session (they participate in the session cache key) and passed to the SDK LiteRT backend. LiteRT model discovery (`discover_litert_models`) lists on-device models, and `litert-lm>=0.19.1` is available as the optional `litert` extra.

### Changed
- LiteRT compaction threshold now follows the SDK value derived from the model's KV cache (40960).
- Flatter UI styling (rounded corners and shadows removed) and a simplified logo.

## [0.2.67] — 2026-12-18 — app 0.3.16

### Added
- **Meta Model API (Muse)** provider ([dev.meta.ai](https://dev.meta.ai/)): OpenAI-compatible `https://api.meta.ai/v1` with key `MODEL_API_KEY`. Models: `muse-spark-1.3` (default, coding and agents), `muse-wonder-1.0` (preview), `muse-ember-1.1`, `muse-spark-1.2`, `muse-ember-1.0`. The SDK's requests use only parameters the API accepts (`tool_choice: "auto"`, `max_completion_tokens`, no `stop` or penalties). Meta has no free tier; the Budget tier fills in Meta's published prices.

## [0.2.66] — 2026-12-18 — app 0.3.15

### Fixed
- The model picker opened behind the Settings dialog when opened from its Model field. It now stacks on top (the MCP dialog too).
- The model picker no longer overflows narrow IDE panels (`min-width` now uses `min()`, and the restored size is clamped to the window). On narrow screens the keyboard hint is hidden so the title stays on one line.
- **Refresh** (and the automatic model-list fetch) failed for every cloud provider with `NameError: app` (since 0.2.63). Live model lists and OpenRouter prices load again.
- Rate-limit counters are shared between backends: each IDE window and the app reload `rate_limits.json` under a file lock, instead of overwriting each other's counts.

### Changed
- Providers are grouped **Ready** first (key set or local server up), then **Needs setup**, in both the Settings dropdown and the picker. When the picker opens, it scrolls to the active provider and model.
- The API key field says when a key is required or that the environment key is used. A new key is saved when you leave the field, not on every keystroke. It updates the Ready status and loads the provider's model list right away.
- **Custom Model ID** in Settings only appears when the provider has no model list or a custom ID is in use; otherwise use the picker's custom box. It is saved on Enter/blur, not on every keystroke.
- Removed the ⚡ suggested-limits button from each model row; Usage tier presets replace it.

## [0.2.65] — 2026-12-18 — app 0.3.14

### Added
- Free-tier rate limits: today's request/token counters and 429 cooldowns are saved to `~/.poplolli-agent/rate_limits.json`, so a restart no longer resets them. The day resets at midnight Pacific time for Gemini, midnight UTC for OpenRouter, and local midnight for other providers.
- After a 429, the provider's retry hint (Gemini `retryDelay`, OpenRouter `X-RateLimit-Reset`) is read and the next turn waits until then. Waits of up to 90s are sat out automatically, with a countdown. A used-up daily quota (`PerDay`, `free-models-per-day`) is reported with its reset time instead.
- Settings show today's usage for the selected provider and have a **Reset counters** button (`GET /api/rate-limits`, `POST /api/rate-limits/reset`).
- **Usage tier** for each cloud provider: Off / Free / Budget (`POST /api/provider/tier-preset`).
  - **Free** fills RPM/RPD/TPD from a preset: OpenRouter 20/50; Gemini by model (Flash-Lite 15/1000, Flash 10/250, Pro 5/100). It opens the model picker on the Free filter and warns when the selected model isn't free. For Gemini it also notes that Google may use free-tier prompts.
  - **Budget** stops sending once the day's estimated spend reaches a $ cap. Spend is counted from token usage × the model's price per 1M tokens. OpenRouter prices fill in from its `/models` list; for other providers you enter them.
  - **Save tokens** (on by default for Free/Budget): Low thinking, 4k tool output cap, compaction at 32k, and the Lolipop `code` toolset. A setting you already chose that is cheaper is kept.
- OpenRouter models priced at $0 are marked Free even without a `:free` suffix.

### Changed
- RPM/RPD/TPD limits are saved per provider in its settings profile instead of once for all providers. The provider that was active keeps the old global values.
- When a provider has rate limits set, the SDK retries 429s with a longer backoff (`ModelAPIRetryConfig`: 4 retries starting at 5s, ~75s in total), long enough to outlast a per-minute quota window.

## [0.2.64] — 2026-12-18 — app 0.3.13

### Changed
- Default `enable_lolipop_mcp` to `false` in settings and UI toggle so single-machine setups don't auto-launch `lolipop serve` unless enabled.
- Sync Antigravity / VS Code host font family and size (`ideFont` relay) into the embedded studio iframe and tune chat typography (`15px` body, `14px` composer, `13px` code blocks).

### Performance
- `preflight_local_model` now probes `/models` and `/models/status` in parallel and caches only healthy/loaded results (10s TTL), never caching errors or unloaded states.
- Auto-compaction threshold for local models now respects oMLX memory headroom (`ceiling - estimated_size`), capping to `32000` (`< 4 GB` free) or `48000` (`< 8 GB` free) to prevent KV-cache swap thrashing.

## [0.2.63] — 2026-12-18 — app 0.3.12

### Added
- LiteRT (on-device) provider: new `litert` backend wiring the SDK's
  `LiteRTAgentConfig` (CPU/GPU backend select, Gemma 3 model defaults),
  exposed in the provider picker with local-compaction thresholds.
- SDK client now forwards subagents, inline skills, `DebugConfig`, and
  triggers from settings; new `sdk_logging_level` setting.
- Tool-error hook: SDK `on_tool_error` events are surfaced to the stream as
  `tool_error` side events; the compaction hook resets cached prompt-token
  usage and reports the compaction detail.

### Performance
- Cached settings, custom MCP store (mtime-indexed), `lolipop` binary lookup,
  and local-server discovery (TTL) so repeated API calls skip re-parsing and
  re-probing; remote model lists cached for 60 s per provider/key.
- Settings load/save and session creation moved off the event loop
  (`asyncio.to_thread`) to keep the Web Studio responsive.

### UI
- MCP Servers modal reworked: marketplace and configured-server counts,
  status dots, endpoint chips, filter box for configured servers, and the
  custom-server form collapsed into a `<details>` disclosure.

## [0.2.62] — 2026-12-18 — app 0.3.11

### Fixed
- MCP Servers modal now scrolls: the dialog is capped at 86vh with a pinned
  header and a scrollable body, so tall forms (custom server fields below
  the marketplace list) stay fully reachable on short viewports.

## [0.2.61] — 2026-12-18 — app 0.3.10

### Added
- MCP Server feature pass: entry validation & normalization before save
  (SDK-safe names, dropped junk keys, timeout clamping, duplicate warnings),
  Claude-Desktop-style import (`{"mcpServers": ...}`) and export endpoints
  (`/api/mcp/servers/import`, `/api/mcp/servers/export`) with UI buttons,
  HTTP custom headers and `force_all_tools_eager` support, a richer probe
  (server info, protocol version, prompts, resources, cursor pagination,
  SSE parsing), and per-entry failure isolation so one bad MCP definition
  can never break agent sessions.
- Expanded the provider registry to 32 providers: Z.AI (GLM), OpenCode Zen,
  Moonshot AI (Kimi), Kimi China endpoint, MiniMax, Baidu Qianfan (ERNIE),
  Alibaba DashScope (Qwen), Xiaomi MiMo, 01.AI (Yi), DeepInfra, GitHub Models,
  Hyperbolic, Inception Labs, Novita AI, SiliconFlow, and StepFun join
  Cerebras, Fireworks AI, and Cohere. All appear automatically in the web UI
  picker and CLI `--provider`.
- A→Z sorted provider list with a provider search box in the model picker
  sidebar; the settings provider dropdown is also sorted A→Z.
- Refreshed default model lists to current generations: Gemini 3 preview,
  GPT-5 family, Claude 4.5, DeepSeek V3.2, Llama 4, Qwen3-Coder, Grok 4.

## [0.2.57] — 2026-12-18 — app 0.3.7

### Added
- User-configurable compaction threshold: a "Compaction (tokens)" field in the
  web UI settings (Budget Limits) overrides the SDK `CompactionConfig`
  token threshold. `0` keeps the auto default (32k local / 64k cloud); the
  value persists in `~/.poplolli-agent/settings.json` and is sent with each
  run request, rebuilding the agent client when it changes. The context meter
  now reports the effective threshold (#69).

## [0.2.55] — 2026-12-18 — app 0.3.6

### Added
- Changelog support: `CHANGELOG.md` at the repo root, linked from the README
  and the Marketplace/registry listing via the new `changelog` manifest field;
  the file is now bundled inside the VSIX by `make vsix`.

## [0.2.54] — 2026-12-18 — app 0.3.6

### Fixed
- Style number inputs in the settings dialog (`poplolliAgent.port` etc.) so they
  match the redesigned dialog instead of rendering with default UA styles (#64).

## [0.2.53] — 2026-12-18 — app 0.3.5

### Changed
- Settings dialog redesign: grouped section cards with sticky header/footer (#62).
- Switching to Auto-Approve mid-run now stops further approval prompts (#61).

## [0.2.52] — 2026-12-18

### Added
- Phase 4 UI: checkpoint restore, keyboard shortcuts, in-chat find, accessibility
  pass, and session index (#59).

### Changed
- Small-model mode for local providers via the SDK `config.lightweight()` preset,
  plus context meter and server model facts (#60).
- SDK feature wave: interactive questions, `/plan` slash command, command
  sandbox/timeout config, and usage breakdown (#58).

### Fixed
- Working Stop button and local AI quick wins: per-provider toolset, model
  preflight, no duplicate history, batched rendering (#56).

## [0.2.51] — 2026-12-18

### Added
- Budget limits, stop reason, structured output, interactive mode, and MCP
  tool filtering (#48).

### Changed
- Vertical drag-resize of the provider panel in the stacked picker layout (#47).

### Fixed
- Narrow-window drawer, no duplicate session list, warn on non-chat models (#54).
- Stuck busy/timeout-banner loop: server-verified busy flag, live status, 32k
  compaction for local models (#52, #50).
- Reset send button state immediately on the `done` SSE event (#46).
- Classify model errors and surface friendly error banners in the UI (#49).
- Clear stale busy flag with server-side heartbeat; richer busy status display
  (activity, elapsed time, steps, tokens) (#49).

## [0.2.50] — 2026-12-17

### Added
- Resizable provider picker with sidebar splitter and composer textarea
  autosize fixes (#41); SSE keepalive + stall watchdog, per-provider rate
  limits, and model capability browser (#39).
- `www.poploli.net` homepage and issue tracker in the manifest (#38).

### Changed
- Extension and app now ship independent version lines (`ext-v0.2.x` /
  `app-v0.3.x`) (#34).

### Fixed
- Amber waiting state for the send button while the agent awaits tool approval
  (#44); persistent splitter grip and width persistence in the picker (#45, #43).
- Remove forced background session sync between app and VSIX (#36).

## [0.2.42] — 2026-12-17 — app 0.3.0

### Added
- Multi-root workspace support and session management API; redesigned session
  history list with date grouping, hover actions, and search highlight (#28).
- Optional API key field for Local AI (oMLX / LM Studio / Ollama) (#26).
- Antigravity-style header with kebab menu; right panel hidden by default (#24).
- About button opening the memorial page (#18).

### Fixed
- Native app copy/paste (pywebview Cmd+C/V/X) via NSPasteboard `js_api` bridge;
  terminal copy/paste in WKWebView via server clipboard relay (#29–#31, #30).
- Theme palette applied to all panes; theme toggle cycle repaired (#21, #22);
  topbar breadcrumb shows the active project name (#33); model picker list
  scrolls instead of overflowing (#32).

## [0.2.25] — 2026-12-16

### Added
- Bundle the Python backend in the VSIX so Marketplace installs work (#16).
- In-memoriam page served at `/memorial` (#12); colorful accent palettes with
  dark/light bases (#10) and per-palette background tinting (#11); Auto theme
  mode following IDE/OS appearance (#8).

### Fixed
- Memorial photos load from public https URLs (#14, #15); theme toggle visible
  in the embedded IDE view (#9); provider-aware model filters with capability
  counts and auto-reset (#7).

### Earlier
- Pre-0.2.25 development (Dec 15–16, 2026) was unreleased; see git history from
  the initial commit (`a3b3e5e`).

[Unreleased]: https://github.com/BlacMeW/poplolli-agent/compare/ext-v0.2.55...HEAD
[0.2.55]: https://github.com/BlacMeW/poplolli-agent/releases/tag/ext-v0.2.55
[0.2.54]: https://github.com/BlacMeW/poplolli-agent/releases/tag/ext-v0.2.54
[0.2.53]: https://github.com/BlacMeW/poplolli-agent/releases/tag/ext-v0.2.53
[0.2.52]: https://github.com/BlacMeW/poplolli-agent/releases/tag/ext-v0.2.52
[0.2.51]: https://github.com/BlacMeW/poplolli-agent/releases/tag/ext-v0.2.51
[0.2.50]: https://github.com/BlacMeW/poplolli-agent/releases/tag/ext-v0.2.50
[0.2.42]: https://github.com/BlacMeW/poplolli-agent/releases/tag/ext-v0.2.42
[0.2.25]: https://github.com/BlacMeW/poplolli-agent/releases/tag/ext-v0.2.25
