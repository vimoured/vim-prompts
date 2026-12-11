# Getting started

Each section adds one thing to the one before. Stop at whichever is enough.

## Ask about some code

Select the lines and ask:

```vim
:'<,'>Ai why is this loop reversed
```

The agent opens with your question and the lines, in a Vim terminal tab (a
tmux window under tmux). Keep talking to it there. Only this first message
comes from Vim.

- `:Ai` alone takes you back to it.
- `/exit` or Ctrl-D leaves it.

## Get a quick answer instead

Add a `!`:

```vim
:'<,'>Ai! what does this return on an empty list
```

The agent answers once, into a buffer below, while you keep working. The
statusline says when it's done. Every command that asks works this way:
without `!` you get a session, with `!` a one-off
([usage](usage.md#ai)).

## Show it more

Add files with `@`, and other things with `#`
([all of them](sources/)):

```vim
:Ai @src/api.py @~/notes/design.md how do these fit together
:Ai #repo:tpope/vim-dispatch how does :Start pick a handler
```

A selection, if you made one, always goes too. `:Ai` refuses when there's
nothing to send. `<Tab>` completes everything.

## Let a persona ask for you

A persona is a saved prompt, named with `/`. Without one you get `/default`,
which adds only your rules to your question.

`/review` reviews what you give it, a selection or `@files`:

```vim
:'<,'>Ai /review
:'<,'>Ai! /review
```

With `!`, its comments on your lines also land in `:AiComments`, a
quickfix list to step through.

## Review your branch

With [fugitive-extras](#optional-plugins), `/review:pr` brings in the diffs
you have open, else your branch, committed or not. `#changes:staged` narrows
it to what's staged, `#changes:unstaged` to what isn't yet:

```vim
:Ai /review:pr is the error handling consistent
:Ai! /review:pr #changes:staged
```

## Pick the agent's mode

`=plan`, `=ask`, `=agent` or `=auto` picks the mode the agent starts in
([modes](agent.md#modes)):

```vim
:Ai =plan @src/retry.py add a backoff
```

Put together, an ask reads:

```
:Ai /persona #context @files =mode your question
```

## Reply to the agent's comments

With [vim-review](#optional-plugins): in the `:AiComments` list,
`:AiReplyDraft` on a comment writes a reply and opens a session with it.
`:AiReplyDraft!` has the agent answer as a one-off into that comment's
thread instead, and `=` shows the thread
([replying](sources/agent_comments.md#replying)).

## Write a longer ask

With [vim-draft](#optional-plugins), `:AiDraft` opens the ask in a buffer.
The first line takes the same words as `:Ai`, and your question goes below,
over as many lines as you like. `:w` saves it and `:wq` sends it
([usage](usage.md#aidraft)).

## See what an ask would send

`:AiPreview` takes the same words as `:Ai` and shows the whole prompt,
rules included, without sending it ([usage](usage.md#aipreview)).

## Brief every ask the same way

Rules are files sent with every ask: how you test, how you commit. Name them
in git config, so they layer the way git config does: yours, then a group of
repositories' (with `includeIf`), then one repository's, which wins.

```ini
[vim-prompts]
	rules = ~/work/handbook/testing.md         # every ask follows these
	personas = ~/work/handbook/personas        # /tests, your team's /review
```

```sh
# in one repository: what it is, how its tests differ
git config vim-prompts.repository .vim-prompts/repository.md
```

Nothing is picked up for being in some directory
([why not AGENTS.md](faq.md#why-not-agentsmd-or-claudemd)).

- `:AiRules` lists which rules apply here and where each is set.
- A rules file hides an earlier one of the same file name, so a group's
  `git.md` replaces yours.
- `:AiRule git.md <text>` adds to a rules file. `:AiRule --local` starts one
  for this repository, kept outside it ([usage](usage.md#airule)).
- `:AiUnset` removes a setting.
- `--bare` leaves the rules and the description out of one ask:
  `:Ai --bare is this idiomatic`.

The details are in [configuration](config.md).

## Rules for one kind of task

Rules you only want sometimes go in a `vim-prompts.task-rules` directory,
and are sent when you name them:

```vim
:Ai +testing add a case for the empty list
```

`<Tab>` lists them. A repository's `testing.md` replaces the group's
([rules for a task](config.md#rules-for-a-task)).

A repository's persona can build on its group's with `{base}`
([personas](personas.md)).

## Optional plugins

The core needs vim-fugitive, vim-dispatch, vim-place and vim-lists, as in
the [install](../README.md#install). Each row adds a module, and **Needs**
is every plugin it takes besides the core:

| Needs | Module | Adds |
| --- | --- | --- |
| [vim-draft](https://github.com/vimoured/vim-draft) | Drafts | `:AiDraft`, an ask written in a buffer |
| [fugitive-extras](https://github.com/vimoured/fugitive-extras) | Your branch and your review | `#changes`, diffed against your default branch, and with it `/review:pr`; `#diff_pairs`, which names `:BranchDiff`'s comparisons; `#comments`, your `:Comment`s |
| [vim-review](https://github.com/vimoured/vim-review) | The agent's comments | `#agent_comments`: `:AiComments` steps through them, `:AiReply` and `:AiThread` go back and forth on one, `:AiReviews` lists the reviews here, `:AiCommentsClear` clears them |
| vim-review + [qf-tools](https://github.com/vimoured/qf-tools) | Marking comments done | `dd` in the `:AiComments` list marks a comment done, `u` puts it back |
| vim-review + vim-draft | Replies in a draft | `:AiReplyDraft` |
| vim-review + fugitive-extras | The agent's comments as yours | `:AiCommentsLoad`, which puts them in fugitive-extras' Review list, to change and post as your own |

All of it:

```vim
Plug 'tpope/vim-fugitive'
Plug 'tpope/vim-dispatch'
Plug 'vimoured/vim-place'
Plug 'vimoured/vim-lists'
Plug 'vimoured/vim-draft'
Plug 'vimoured/fugitive-extras'
Plug 'vimoured/vim-review'
Plug 'vimoured/vim-prompts'
```

What each of the core plugins does:

- [vim-fugitive](https://github.com/tpope/vim-fugitive) finds the repository
  and runs git.
- [vim-dispatch](https://github.com/tpope/vim-dispatch) starts the agent
  (`:Start`), in a Vim terminal or a tmux window.
- [vim-place](https://github.com/vimoured/vim-place) decides where settings
  are read from and prompts are kept, for each repository and work tree.
- [vim-lists](https://github.com/vimoured/vim-lists) draws the lists at the
  bottom: `:AiRules`, `:AiPersonas` and `:AiSources`.
