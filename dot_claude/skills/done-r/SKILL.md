---
name: done-r
description: Finish with this session for good — exit Claude or Cursor, delete its session files and prompt history, kill the tmux session and every process left in it, and close the Ghostty tab. Use only when the user explicitly says "done-r", "kill it all", "close out this session", or "tear everything down". Destructive and irreversible.
allowed-tools: Bash
disable-model-invocation: true
---

# done-r

Tears down everything `tab-start` set up for this session, leaving no orphans or leftover files. Works in both Claude Code (`CLAUDE_CODE_SESSION_ID`) and Cursor CLI (`CURSOR_CONVERSATION_ID`).

First ask the user, in one line and without running anything: "Tear down this session for good? Type y to
confirm." Then stop and wait for their reply. Only a reply of `y` (or `yes`, any case) counts; anything else
cancels — say "Cancelled." and do nothing.

On `y`, run it, then stop — don't start more work, because the agent exits a few seconds after this turn ends:

```bash
~/.claude/skills/done-r/done-r.sh
```

Reply with one line saying what it announced. The deletion can't be undone, which is why the `y` is required.

What the detached worker does, in order:
1. Types `/exit` into this pane and waits for the shell prompt. If the agent doesn't exit, it stops and deletes
   **nothing** (tmux shows "done-r: claude/cursor did not exit").
2. Snapshots every process in the tmux session: pane process trees, plus anything daemonized that still carries
   the tmux pane in its environment (Linux; elsewhere the process trees only).
3. Deletes this session's files:
   - Claude: transcript, subagent/tool-result dir, `session-env`, `file-history`, `/tmp/claude-<uid>` scratch
     dir, and its `history.jsonl` lines, then removes the project dir if that left it empty.
   - Cursor: chat store dir (`~/.cursor/chats/*/<id>`) and transcript (`~/.cursor/projects/*/agent-transcripts/<id>`),
     then removes the chat workspace dir if that left it empty.
4. Kills the tmux session, so tab-start's outer shell exits and the tab closes. Survivors of the hangup get
   SIGTERM, then SIGKILL 3s later.

Outside tmux the script exits 1 and does nothing; use `/exit`. `DONE_R_DELAY=<s>` changes the wait before
`/exit` is typed (default 3). Earlier sessions in the same tmux session (before a `/clear` or `/resume`) keep
their files; only the current session id is deleted.
