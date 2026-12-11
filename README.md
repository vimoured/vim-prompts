# vim-prompts

Ask your coding agent ([Claude Code](https://claude.com/claude-code) or
[Copilot CLI](https://github.com/github/copilot-cli)) about your code without
leaving Vim.

```vim
:'<,'>Ai why is this loop reversed
```

The agent opens next to your code with your question and the selected lines.
Keep talking to it there, and type `:Ai` to get back to it later.

Vim 9.1 or newer. It doesn't run on Neovim.

## Install

You need the agent's CLI installed and logged in. Then add these plugins:

```vim
Plug 'tpope/vim-fugitive'
Plug 'tpope/vim-dispatch'
Plug 'vimoured/vim-place'
Plug 'vimoured/vim-lists'
Plug 'vimoured/vim-prompts'
```

Some features need more plugins: reviewing your branch, the agent's comments
on your lines, and asks written in a buffer. See
[optional plugins](docs/getting-started.md#optional-plugins).

## Everyday asks

| You want to | Type |
| --- | --- |
| Talk to the agent about some lines | `:'<,'>Ai why is this loop reversed` |
| Get a quick answer in a buffer, and keep working | `:'<,'>Ai! what does this return` |
| Go back to the agent | `:Ai` |
| Show it some files | `:Ai @src/api.py how is this called` |
| Review your branch (with fugitive-extras) | `:Ai /review:pr` |
| See what would be sent, without sending it | `:AiPreview` with the same words |

`<Tab>` completes everything after `:Ai`.

## Next

- [Getting started](docs/getting-started.md): one step at a time, from a
  first ask to rules that brief every ask
- [Usage](docs/usage.md): every command and mapping
- [Sources](docs/sources/): what `#changes`, `@files` and the others send
- [Configuration](docs/config.md): rules, personas and a repository's
  description
- [Personas](docs/personas.md): `/review` and writing your own
- [The agent](docs/agent.md): which CLI runs, where it opens, modes
- [FAQ](docs/faq.md)

## Tests

The specs in [vim-suite](https://github.com/vimoured/vim-suite) define what it
does: `test/vim-prompts.vim`, `test/vim-prompts-outside-a-repository.vim` and
`test/vim-prompts-copilot.vim`.
