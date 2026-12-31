# Using tmux

The `terminal` role installs tmux, writes its configuration to `~/.tmux.conf` and starts a new tmux session in every new terminal window or tab. It also turns on "Use Option as Meta key" in Terminal's default profile, so Option works as Alt; when a build turns it on, quit and reopen Terminal to use it. A session holds windows, listed in the status line at the bottom, and each window can be split into panes. Closing a terminal window leaves its session running; `prefix s` gets back to it.

The prefix is tmux's default, `Ctrl-b`: "prefix x" means press `Ctrl-b`, let go, then press `x`, and a capital means Shift, so `prefix S` is `Ctrl-b` then `Shift-s`. `prefix ?` lists the key bindings, and `prefix P` searches them by description and runs the one you pick. `Esc` closes the searches, `q` closes trees, menus and the `prefix ?` list, and `:q` closes the editor.

## Basics

| Keys | Does |
| --- | --- |
| `prefix c` | New window in the current folder |
| `prefix "` / `prefix %` | Split the pane top and bottom / left and right, in the current folder |
| `prefix` arrow key / `prefix n` / `prefix p` | Move to the pane in that direction / the next window / the previous window |
| `prefix s` / `prefix w` | Choose a session / window from a tree |
| `prefix d` | Leave tmux, keeping the session running; `tmux attach` goes back to it |
| `prefix [` | Scroll back and copy (copy mode), with vi keys: `/` and `?` search, `Space` starts a selection, `v` makes it a block, `Enter` copies to the macOS clipboard, `q` leaves |
| `Option-Shift-Minus` / `Option-Minus` / `Option-;` | Type —, – and … as usual |

Each pane keeps 50,000 lines of scrollback. Menus and popups, such as `prefix S` and `prefix O`, are drawn in the terminal's own colours, with the selected item in reverse, so they follow its light or dark appearance.

## Claude Code agents

Claude Code marks its pane as working while it runs, and as waiting when it starts, finishes, asks a question or needs permission; a working pane that prints nothing for 15 seconds is marked waiting too, not counting time the Mac was asleep. Once you approve a permission request, the pane is marked working again as soon as Claude Code shows it is busy, and an agent suspended with `Ctrl-z` loses its mark until `fg` brings it back. The status line lists the sessions with waiting agents in orange, with ` · ` between their names, and counts the working ones; it counts the waiting agents instead when their names would take more than 60 columns or leave less than 100 columns of the terminal for the rest of the line, as in any terminal narrower than 100 columns. A waiting agent's window name says so, and the `prefix s` and `prefix w` trees show each agent's state and for how long, listing the working agents after the waiting ones. When an agent finishes, asks or needs permission, tmux shows a message, which says how many other agents are waiting, and rings the bell unless that pane is on screen in the app you are using. The message and the `prefix S` menu also name what an agent left running in the background when its last turn ended, such as `1 shell` or `2 agents, 1 shell`, so you can tell an agent that may carry on by itself from one that needs you. A question or a permission request names none. A shell or monitor you stop from Claude Code's `/tasks` still shows until the agent's next turn starts.

The marks come from [tamed](https://github.com/svo/tmux-tamed), a tmux plugin the `terminal` role installs, and so do `prefix P`, the Option keys that type —, – and …, the keys under Finding things, Workspaces, Notes and Bookmarks, and the watch over Access to Documents; its README describes their options and known limitations.

| Keys | Does |
| --- | --- |
| `prefix a` | Go to the next waiting agent, longest waiting first, keeping a zoomed window zoomed |
| `prefix S` | Choose a session from a menu, which opens on your own session: waiting agents first, then working ones, with each of a session's agents on a row of its own; picking a row with an agent goes to its pane |

## Finding things

| Keys | Does |
| --- | --- |
| `prefix F` | Search the text and scrollback of every pane; `Enter` jumps to the line in copy mode |
| `prefix O` | Switch to a session or a project: a git repository one or two folders below `~/Documents/workspace` |

In these searches, and in `prefix P`, every word you type must match (case matters only if you type a capital), and `!word` leaves out matches containing it.

In `prefix O`, picking a project creates a session for it named after its path, such as `svo-my-macos-setup`. `Enter` on a name that matches nothing creates a session with that name in the current folder, and `Option-Enter` does so even when something matches.

## Workspaces

`prefix W` opens a menu to save the open sessions under a name, and to restore or delete saved ones. A workspace keeps the windows, layouts, folders, zoom and bookmarks, and the Claude Code conversations running in its panes. Restoring skips each saved session whose name an open session already has, resumes each conversation in its pane with `claude --resume` unless it is already running somewhere, and does not restart other programs. A session named only by a number, as new terminal windows name theirs `0`, `1` and so on, comes back under its own number, or under the lowest free number when an open session has it, unless all it held was a shell in your home folder.

A conversation in a project's Vagrant container is resumed there: the pane runs `vagrant up` and `vagrant ssh`, then `claude --resume` in the container, and leaves you in the container's shell when Claude Code exits. That needs a container whose hook script sends the `tamed resume` title, and a Vagrantfile whose `config.ssh.extra_args` ends in a login shell, as `cd /vagrant; bash --login` does; in a project with several machines, the one the agent runs in is marked `primary: true`. The conversation lives in the container, so it is gone after `vagrant destroy`; a container that was destroyed is not created again, unless another machine of the project still exists, in which case `vagrant up` creates it afresh, without the conversation.

The open sessions are also saved automatically when sessions, windows or panes open, close or are renamed, when you bookmark a pane, zoom one with `prefix z` or detach, and when Claude Code starts a conversation, so after tmux restarts, for example after a reboot, the menu offers **Restore from before tmux restarted** for as long as it would bring back a session that is not open. If only one pane was open before the restart, that save is kept for the offer only when the pane held a bookmark or a conversation; otherwise the offer brings back what was open before an earlier restart, as its date shows, or is not made.

## Notes

Notes live in `~/Notes`, which tamed creates as a git repository of its own when it first writes a note there. When a note you opened with `prefix N`, `prefix J` or `O` closes, and after each clip, every change in the folder is committed there, apart from files and folders whose names start with a dot. So `git -C ~/Notes log -p` shows what changed and when, and any earlier version can be brought back; it also keeps what you later delete from a note. The repository stays on this Mac: nothing pushes it anywhere. If `~/Notes` was there before tamed created it, nothing is committed to it until it is a git repository and you run `git -C ~/Notes config tamed-notes.commit true`. A repository that an earlier build made there is still committed to, with nothing to run.

| Keys | Does |
| --- | --- |
| `prefix N` | Open today's note, `Daily/YYYY-MM-DD.md`, in your editor in a pane floating over the window, where tmux's keys and `O` and `C` in copy mode keep working |
| `prefix J` | Find a note by its name or by a line in it, or create one |
| `C` in copy mode | Add the selection, or the current line, to today's note as a code block, with the time and where it came from |
| `O` in copy mode | Open the link or path under the cursor, or the selection |

A new daily note is made from `Templates/Daily.md` when that exists, filling in `{{title}}`, `{{date}}` and `{{time}}`.

`prefix J` lists the notes, the most recently changed first, and then every line in them, leaving out folders whose names start with a dot, such as `.obsidian`. Typing narrows the list as in the searches under Finding things, with the matching names first. `Enter` opens the note in your editor, at the line when you picked one in vi, vim or nvim. `Enter` on a name that matches nothing creates that note, and `Option-Enter` creates it even when something matches. A name can include folders, such as `Projects/tamed`; it cannot start a folder or file with a dot, have a space next to a `/`, or contain any of `[ ] \ : * ? " < > | # ^`, which other notes apps refuse or cannot link to.

`Ctrl-T` in `prefix J` adds the Markdown files of the projects `prefix O` offers, hidden folders such as `.specs` included, but not what git ignores, nor `.claude/skills`, which repeats across projects. Their names show in cyan, and they take a few seconds to load, during which `Enter` opens a match already listed, or else waits for the rest and creates the note only if nothing matches. Project files open in your editor the same way, and are never committed.

`O` opens:

- web links (`https://`, `http://`, `www.`) in the browser, and `mailto:` links in your mail app
- files in the editor, at the line given by `file:42`, `file:42:7` or `file#L42` in vi, vim or nvim; relative paths are tried from the pane's folder, then from the root of its git repository
- folders in a new window
- `[[Note]]` wikilinks, found anywhere in `~/Notes` with `A` to `Z` in either case, as Obsidian finds them, leaving out folders whose names start with a dot, and creating the note if it is missing and `prefix J` would accept its name; otherwise tmux says why and creates nothing. A link to a file of another kind, such as `![[diagram.png]]`, opens that file when the notes hold it
- markdown links, `[text](target)`, terminal hyperlinks and `file://` links

Files that are not text open in their default app, unless they are executable. A terminal hyperlink to such a file opens it only when the file is in `~/Notes`, or is a picture, a sound, a film or a PDF by both its name and its content, since the link's target need not be what the screen shows. Other kinds of links are not opened.

Clicking a terminal hyperlink, such as an underlined link in Claude Code, opens it the same way, once even if you double-click. Terminal can't open these links itself, because tmux doesn't pass them on to it.

## Bookmarks

| Keys | Does |
| --- | --- |
| `prefix B` | Bookmark the current pane, or remove its bookmark |
| `prefix b` | Choose a bookmarked pane from a menu, with keys `1` to `9` |

Bookmarked panes, and the windows and sessions holding them, get a ★ in the `prefix s` and `prefix w` trees.

## Access to Documents

macOS sometimes blocks everything started from Terminal from reading `~/Documents`, including tmux, every pane and the Colima VM. This can happen even when Terminal has Full Disk Access. After the Mac has been asleep or locked, macOS can recheck Terminal's access using a program that has since exited. The check fails, and macOS keeps treating that failure as a refusal until a privacy permission changes.

While a pane works inside `~/Documents`, tmux checks every 30 seconds. When the folder is blocked, it runs `tccutil reset SystemPolicyDocumentsFolder` for the app tmux was started from, `com.apple.Terminal` here, and shows a message. It resets once per lockout and tries again only after access has come back. If Terminal has Full Disk Access, the reset doesn't ask you anything. Without it, macOS asks again whether Terminal may open Documents. Each reset is written to the system log; `log show --last 1d --predicate 'eventMessage CONTAINS "tamed-macos"'` lists them.

## Settings

Change these in `roles/terminal/defaults/main.yml`, then run `./build.sh`:

| Variable | Default |
| --- | --- |
| `terminal_notes_path` | `~/Notes` |
| `terminal_project_roots` | `[~/Documents/workspace]` |
| `terminal_tamed_repository` | `https://github.com/svo/tmux-tamed.git` |
| `terminal_tamed_version` | `v0.7.0` |
| `terminal_tamed_path` | `~/.local/share/tmux/plugins/tmux-tamed` |

The editor is `$VISUAL`, else `$EDITOR`, else `vi`. Named workspaces are kept in `~/.local/share/tmux/workspaces`.
