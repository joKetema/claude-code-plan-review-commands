# How these runs were captured

The Claude Code CLI in the build environment was not signed in, so no command was typed as a
live slash command. Instead, each command's exact prompt was given to Claude in a session (a
subagent of the build session, same model), which then ran it on the demo repo.

For every command:
1. The command file from `.claude/commands/` was expanded the way Claude Code expands it:
   frontmatter removed, `$ARGUMENTS` replaced with the argument. Saved as `NN-<name>.prompt.md`.
2. A subagent was started with only this wrapper text, then followed the prompt file:

   > You are executing a Claude Code slash command inside a project. The project root is
   > <demo-repo>. Start every shell command with
   > `cd <demo-repo> &&`. Read the file
   > <prompt file> and follow it exactly as your instructions, as if the user had typed the
   > slash command. Only create or change files inside the project root (and temporary
   > directories the instructions name). Your final message is the command's output shown
   > to the user; write it as Claude Code would in the terminal.

3. The subagent's final message was saved unedited as `NN-<name>.output.md`.
4. The repo state after the run (git log, status, diff, test results) was captured by a
   script into `NN-<name>.repo-state.txt`.

Nothing in the output files was written or edited by hand.

## Notes on this run (run 2, final commands)

- The wrapper hands over the command body only. The frontmatter (description, argument-hint,
  allowed-tools) is not exercised by these runs, because a subagent has no permission prompts.
- Commit 6613d36 was made by hand, not by a command: /bugfix declined to change Claude Code's
  permission settings and left the review's permissions finding to a human, so the
  `allowed-tools` lines were narrowed to read-only git commands and the test runner.
- The /release run found a bug in its own command: git stripped the `###` changelog headings
  from the tag message. After the run, step 6 of `release.md` gained `--cleanup=verbatim`
  (checked by hand in a scratch repo), committed as the last commit in the demo repo. The tag
  v0.2.0 itself was left as the run made it.
- Run 1 (first drafts of the 5 core commands) is archived in `notes/run1/` and is not part of the kit.


## One change made to these files

The folder path of the demo repo on the build machine appeared in a few of these files. A
script replaced it with `<demo-repo>` everywhere in this folder, so no local path ships with
the kit. Nothing else in the output files was changed.
