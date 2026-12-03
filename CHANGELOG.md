# Changelog

All notable changes to this project. Versions before 2.0 were private builds.

## 2.1.1 (2026-12-03)

- Every row of a menu can now be sent together. Many users press Insert all and send every row in one message
  (about half of all menus with two or more rows in one real store), so a menu that offered both "approve it" and
  "skip it" forced the user to resolve the contradiction by hand. The rules now ask for one row per open decision: the
  recommended option, or a row asking Claude to choose and carry out the best one.
- README line 3 states the current version again (it still said 2.0.9).

## 2.1.0 (2026-11-21)

- `/fu no 2` (or `/fu no 1 3`) removes rows you do not want from the band and keeps them out of later menus: the model
  is told about the last 10 dismissed rows, and one that comes back word for word is dropped anyway.
  `/fu no clear` forgets them, and `/fu forget` deletes them with the stored menus. The rows left on the band keep their
  check marks.
- `/fu style <text>` adds a standing preference to every menu request, for example
  `/fu style prefer checks that only read files`. The rules still win over it. `/fu style` shows it, `/fu style off`
  removes it.
- `/fu manual` stops the model call after each answer; `/fu now` asks for a menu for the last finished answer when you
  want one, and also works in automatic mode to ask again; while a menu is still being written it does not ask a second
  time. `/fu auto` switches back. `/fu stats` says when manual mode is on.
- The chip of a row that answers Claude's question reads **answer** (Vietnamese **trả lời**) instead of **needs input**
  (**cần thông tin**). Since 2.0.9 such a row is your reply, for example choosing one of the options Claude offered, so
  the old label read as if the row still asked you for something.
- CI runs on Claude Code 2.1.326 and 2.1.330.
- Not done, measured on the stored history: skipping rows you already sent. Of 58 rows that repeated a row sent earlier
  in the same session, 39 were sent again.

## 2.0.9 (2026-11-21)

- Every row is written in your voice. The rules described a needs-input row as "ask plainly for the exact missing
  information", so the model often wrote a question back to you ("Which data source…?", "Tell me when…") or a template
  with blanks, which you cannot send as it stands; in the stored history such rows were used about half as often as
  other needs-input rows. A needs-input row is now your answer (for example choosing one of the options Claude offered),
  a step only you can take becomes the message you send after taking it, and a fact only you know gets no row. In 18
  real runs (three prompts that end with Claude asking a question, three times each, old rules against new) 6 of 19
  rows under the old rules were unsendable questions, instructions or templates, and none of 21 under the new rules.
- Sending a skill or prompt command (for example a `/skill …` row you picked) no longer throws the menu away unrecorded.
  Claude Code raises `prompt.submit` with `command` for such a submission; the mod cleared the menu there without moving
  it into the history, so `/fu log` lost that menu and a sent `/skill` row was never recorded as sent.
- `/fu stats` shows what the model calls cost: forks of your session with their average time, output tokens and the
  share of the input read from the prompt cache (from the usage each call reports), and Haiku fallbacks. A call whose
  menu was dropped because you moved on still counts; a fork past the 60-second limit reports nothing and does not.
  Counted from this version on (or since `/fu reset`). Unattended debug runs also print `call_ms` and `usage`.
- A row the input box refuses (`prompt.fill` answers `isFilled: false`, as while a dialog holds the keys) gets no check
  mark, is not counted as used, and a toast says so. Before, the row was checked and counted although nothing reached
  the box. When the editor did not answer (`unanswered`), the box is read back to tell whether the text landed. Idea
  from the next-steps plugin in anthropics/claude-plugins-community.
- All statistics of one event go to the store in one write instead of one write per counter (up to eleven per menu),
  and within a session the writes and `/fu reset` take turns. The store file is shared by every open session, so fewer
  round trips mean fewer counts lost when two sessions write at the same time.
- Headers and tag chips use `weight` instead of the deprecated `bold` prop; the terminal draws them as before.

## 2.0.8 (2026-11-18)

- No model call for the menu when you typed a prompt while the turn was running and that prompt waits to start the
  next turn. Claude Code starts the waiting prompt only after the mod's model call has returned (the fork took a median
  of about 2 s), and that turn clears the menu at once, so the call only held your prompt back. The prompt is seen at
  Enter: `prompt.submit` with the running turn's `turnId`. A prompt the running turn takes in between tool calls (a
  `queued_command` attachment) does not count, nor do slash commands and notifications. Unattended debug runs print
  `[debug] skipped=queued`; statistics are not touched by a skipped turn.

## 2.0.7 (2026-11-18)

- The band steps aside while a survey holds it (`e.props.hasSurvey`). Claude Code's surveys answer bare digits, which
  the band's digit hotkeys would otherwise compete for; the band comes back once the survey is gone.
- No model call after a turn that ended in a refusal or an API error (`e.reason` other than `answer`), as already for
  interrupted turns. Such a turn's "answer" is an error text, and the fork would usually hit the same error before the
  Haiku fallback paid for a second call.
- No model call while a background subagent the main conversation started is still pending, running or waiting
  (`$.agent.list()`): its report starts a new turn, and that turn gets the menu. Teammates, nested agents and agents a
  plugin spawned do not hold the menu back. Idea from the next-steps mod in hamzafer/claude-code-mods.
- Band labels are cut to `bodyColumns` in terminal cells instead of characters. Wide East Asian letters, full-width
  forms and emoji take two cells and no longer make a cut row wrap; combining marks (decomposed Vietnamese) take none
  and no longer cut a row that fits. Idea from the next-steps mod's `displayWidth`.
- Model output is parsed past Markdown noise: emphasis around a tag (`**VERIFY:**`, `- **NEXT**:`) no longer turns the
  row into an untagged "next" row with stray stars, bold words lose their stars (a glob such as `src/**` stays), and a
  code fence with a language name (```` ```text ````) no longer becomes a one-word row.
- Not rows: untagged preamble and closing lines ("Here are some follow-ups:", "No further follow-ups.", "Dưới đây là
  …"), any line ending in a colon, and lines in the assistant's own voice ("I will …", "Would you like …", "Tôi sẽ …",
  "Bạn có muốn …"), which a user would not send as they stand.
- Sanitizing: text with Unicode tag characters is refused instead of only stripped, blank Hangul filler letters are
  removed, and combining marks past three in a row are cut (decomposed Vietnamese needs two). Ideas from the next-steps
  plugin in anthropics/claude-plugins-community.

## 2.0.6 (2026-11-17)

- The band now fits its pane. The title, each row, the insert-all line, the Hide line and the history lines are cut with
  `…` to `e.props.bodyColumns` instead of wrapping, so a narrow terminal pane no longer makes the band grow. Only the
  label is cut: a click still adds the full suggestion. When `e.props.maxRows` is too small, the Hide line, then the
  insert-all line, then the title are dropped, then the last rows. Without these props the band is drawn as before.
- When the band is collapsed (Ctrl+X, then Ctrl+A, read from `e.props.isCollapsed`), a new menu raises a toast
  ("3 suggestions ready (the band is collapsed)") instead of arriving unseen.
- Digit hotkeys on the band: with the input box empty, `1`-`5` adds that row and `0` inserts all rows (Claude Code draws
  `N:` before each row, so the row text no longer carries its own number). Trade-off: while a band is on screen, a bare
  digit typed first in an empty box is consumed by the band instead of starting your prompt; `/fu off` avoids it. The hotkeys are on by default, with no setting to turn them off.
- Pin CI and the documented tested version to Claude Code 2.1.326 (was 2.1.311).

## 2.0.5 (2026-10-27)

- Count a row once per menu independently of its draft check mark. Clearing or editing the draft, reinserting the row,
  and restoring a saved menu no longer inflate used, position or skill counters. Legacy saved check marks seed the
  counted state; the UI still reflects only text currently in the input box.
- `/fu forget` invalidates pending menu work before its first await. Late fork answers, path checks and statistics
  updates cannot recreate the forgotten menu or session record; an invalidated fork does not start a Haiku fallback.
  Band/index writes and forget deletion share a FIFO so already-dispatched writes finish before deletion and
  newer valid menus persist afterwards. Lazy loading and fallback notices also respect the invalidation epoch.
- Requests over the 4000-character history budget retain their beginning, end and constraint clauses instead of
  disappearing entirely. The complete retained latest request anchors both model paths. If detected constraints
  cannot be safely represented or exceed their budget, suggestions stay silent, including after restoration.
- Separate shell content reads (`cat`, `type`, `Get-Content`, `head`, `tail`) from recognized runtime/test-runner
  execution. Simple mixed commands are checked clause by clause; unsupported shell syntax and mere path mentions
  are not execution evidence.
- Apply `/fu rows N` immediately, even before self-tuning has enough usage data.
- Pin CI to Claude Code 2.1.311, the version used for the isolated, stubbed regression suite.

## 2.0.4 (2026-10-23)

- A verify row is dropped when the turn that just finished already checked what it names, so the band no longer offers
  to read back a file the agent just read back. The mod notes the main conversation's tool calls of the turn: a Read of
  a file, or a Bash or PowerShell command naming it, counts as a check until the file is edited or written again later
  in the turn. A row asking to run or test something needs such a command; a Read is not enough. Rows naming no file,
  naming a directory, or naming a file nothing checked are kept, as are next, handoff and needs-input rows.

## 2.0.3 (2026-10-22)

- A force branch delete is marked when a global option has a quoted value with spaces
  (`git -C "C:/my repo" branch -D x`).
- A verify row naming a three-segment route (`/home/settings/profile`, `/v/1/users`) is no longer dropped as a missing
  file: a POSIX path only counts as missing when its first two segments exist.
- README: a screenshot of the band.

## 2.0.2 (2026-10-22)

- Sent rows are recorded as sent again. Since 2.0.0 every row in `/fu log` showed as unused and the folded line read
  "sent 0/N": sending empties the input box first, which took the check marks away before the menu was archived. A row
  that was inserted and then cleared from the box without being sent now shows as inserted.

## 2.0.1 (2026-10-22)

- Notifications, scheduled prompts and messages from other sessions no longer count as your prompts: they do not
  switch the UI language (an English "Background command … completed" notice turned a Vietnamese band English), do not
  take a slot among the recent prompts used to respect what you forbade, and the band stays on screen through the
  turn they start. If that turn writes a new menu, the old one goes into `/fu log`.
- A one-row menu in the input box reads "The suggestion is in the input box" instead of "All 1 suggestions are …".
- CI test stub matches paths the way a Linux host resolves them.

## 2.0.0 (2026-10-22)

- English and Vietnamese UI. English is the default; `auto` follows the language of your latest prompt and remembers it
  for resumed sessions; `/fu lang en|vi|auto` pins or clears the choice. Tag labels: verify, next, handoff, needs input.
- The model rules no longer assume Vietnamese: suggestions follow the language of the latest request.
- Model text is untrusted: terminal escapes (CSI, OSC hyperlinks), control, bidi and invisible characters are stripped
  from new and restored rows.
- Risky rows are no longer dropped: a row naming a destructive, publishing or production action is shown with a ⚠
  mark, so a step you did ask for stays one click away. The check is wider (pipe-to-shell, `rm -fr`,
  `Remove-Item -Recurse`, `git clean -f`, force branch deletes, publishing, `gh pr merge`, `DELETE FROM`,
  `terraform destroy`, `kubectl delete`). Rows with a URL (`http://localhost:3000`) and side-effect skills
  (`/git-pushing`) are no longer filtered in code; the model rules decide when they fit.
- Discarding uncommitted work (`git checkout -- .`, `git restore <path>`, `git stash drop|clear`) is marked too, and
  `/fu log` shows the ⚠ mark on its rows.
- A ✓ mark goes away as soon as its text leaves the input box (cleared, or edited out), not only on the next `/fu` or
  a resume. A one-row menu no longer offers `/fu 1 3 · /fu all` in its footer.
- `/fu forget` deletes every stored session (menus, history, recent prompts); `/fu off` stops recording prompts.
- Older Claude Code: unreadable session surfaces count as unattended, and a missing `model.fork` API switches the mod
  off for the session with one notice instead of paying for a Haiku call every turn.
- POSIX paths under common roots (`/home/me/x`, `/Users`, `/tmp` ...), msys (`/c/Users/x`) and home (`~/x`) paths are
  recognised by the path checks and do not count toward the length limit; API routes (`/api/users/1`, `/v/1`,
  `/home/dashboard`) are not paths.
- The danger check does not mark prose "Delete from ..." or `git branch -d`; force branch deletes in any spelling
  (`-D`, `-d -f`, `-df`, `--delete --force`, `git -C repo branch -D`), upper-case `DELETE FROM` and SQL-like
  `delete from <table> where|;` are marked.
- Plugin manifest 2.0.0 with license, homepage and repository; a single-plugin marketplace manifest for
  `/plugin install`; MIT license; English README and this changelog.

## 1.9

- Menus survive exit + resume. A band of any age (up to 30 days) comes back after `claude --resume`; one older than
  30 minutes is labelled "from last time, N hours ago".
- Unattended sessions (`claude -p`, helper runs) no longer write to the store. They used to fill the 20-session index
  and push real sessions out within a few prompts.
- The index keeps up to 100 sessions that have something to restore, for 30 days, and prunes the rest.

## 1.8

- Coloured tag chips. `/fu rows 1-5|auto` sets the most rows a menu may have.

## 1.7

- Compact one-line header; keyboard hints moved to the footer.

## 1.6

- Skill and slash-command suggestions: the session's command list is read, the ~25 commands that match the request
  are described to the model, and any `/name` row the session does not have is dropped.

## 1.5

- Fixed whitespace normalisation in check marks and a race where a late menu appeared after the next prompt.

## 1.4

- A check mark means "this row is in the input box now"; marks are re-checked against the draft after a resume.

## 1.3

- Menus are no longer lost on Enter: replaced or sent menus go into a per-session history (`/fu log`).

## 1.2

- The insert-all button follows the state of the rows.

## 1.1

- Hiding folds the band into one line instead of discarding it (`/fu show` brings it back).

## 1.0

- The band survives a mod hot reload (state mirrored per session into the plugin store).

## 0.2 to 0.9

- First versions: suggestions from a cached fork of the session model with a Haiku fallback, the band above the
  input box, `/fu` commands, silence for self-contained answers, usage statistics and self-tuning, filters for
  destructive actions, missing paths, repeats of the answer, forbidden actions and off-topic rows.
