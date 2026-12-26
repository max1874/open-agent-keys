# open-agent-keys 🔑

Give AI coding agents the API keys they need, without the values ever entering the conversation.

<img src="docs/demo.svg" width="860" alt="An agent lists keys by name and note, runs eval.py with OPENAI_SCRIPTS, and reports the result; the key's value appears nowhere">

The agent sees **names and notes**. The value goes from your password manager straight into the environment of the one command that needs it, so it never lands in the transcript, the model provider's logs, your shell history, or a stray `.env` file.

Works with **1Password** service accounts and **Bitwarden Secrets Manager** machine accounts, and with any agent that can run a shell command: Claude Code, Codex, Cursor, Aider and the rest. It ships as a single Rust binary.

## Why

An agent that needs a key usually gets it one of three ways, and each one leaks:

| How the agent gets the key | What goes wrong |
|---|---|
| You paste it into the chat | The value lives on in the transcript, on disk and at the model provider |
| It reads `.env` files | Copies spread across repositories, and the agent learns to grep your disk for keys |
| Your password manager's CLI, signed in as you | The agent can read every password you own |

`open-agent-keys` closes all three:

- **Separate identity.** It signs in as a machine identity that sees only the vaults or projects you grant it.
- **No values in its output.** It never prints a value.
- **Stops on failure.** When something fails, it tells the agent to stop and report instead of searching elsewhere.

## How it works

```mermaid
flowchart LR
    agent["🤖 Agent"] -- "list · run NAME" --> oak["open-agent-keys"]
    oak -- "scoped token" --> granted[("Vaults or projects<br/>you granted")]
    oak -- "value, as an env var" --> cmd["python3 eval.py"]
    oak -. "no access" .-x personal[("Everything else<br/>you store")]
```

- **Scopes.** Each vault or project you list in the config is a scope. A scope can carry a name prefix, so `WORK_GEMINI` can only be a company key.
- **Names.** A key's name comes from its title: "OpenAI Scripts" becomes `OPENAI_SCRIPTS`. Agents find keys with `list` and pick by note.
- **Values.** `run` puts the value in a child process's environment. `env` writes it to a mode-600 dotenv file for tools that only read files.
- **Cache.** Names and notes are cached, so a 1Password service account's request quota goes on reads that matter. Values are kept only if you [turn that on](#keeping-values).

## Quick start

**1. Install** it (macOS on Apple silicon or Intel, Linux on x86_64 or ARM64), plus your store's CLI (`op` or `bws`):

```sh
curl -fsSL https://raw.githubusercontent.com/max1874/open-agent-keys/main/install.sh | sh
```

[`install.sh`](install.sh) takes the latest release: it checks the binary against its `.sha256`, puts it in `~/.local/bin`, and puts [the skill](skills/open-agent-keys/SKILL.md) from the same release into `~/.claude/skills` (Claude Code) and `~/.agents/skills` (Codex and other agents) when they exist. Rerun it to update; `open-agent-keys --version` shows what you have, and `| sh -s -- v0.3.0` installs a given release. Or install it with npm, `npm install -g open-agent-keys` (update with `npm update -g open-agent-keys`), and the skill with `npx skills add max1874/open-agent-keys`. With a Rust toolchain you can build it instead: `cargo install --git https://github.com/max1874/open-agent-keys`.

**2. Connect a store.** Expand yours:

<details>
<summary><b>1Password</b>: service account</summary>

1. Create a vault for agent keys, e.g. `Agents`. Keep personal passwords out of it.
2. Create a [service account](https://developer.1password.com/docs/service-accounts/get-started/) with read and write access to that vault only.
3. Save its token and look up the vault ID:

   ```sh
   mkdir -p -m 700 ~/.config/open-agent-keys && cd ~/.config/open-agent-keys
   pbpaste > token && chmod 600 token
   OP_SERVICE_ACCOUNT_TOKEN=$(cat token) op vault list
   ```

4. Write `~/.config/open-agent-keys/config.ini`:

   ```ini
   [store]
   type = 1password

   [scope Personal]
   id = <vault id>
   ```

Each key is an API Credential item: the value goes in `credential` and the note in the item's notes. Login items work too, with `password` as the value.

</details>

<details>
<summary><b>Bitwarden Secrets Manager</b>: machine account</summary>

1. In the Bitwarden web app, turn on Secrets Manager for an organization and create a project, e.g. `agents`. The free plan is enough for one person.
2. Create a machine account with read and write access to that project only, then create an access token for it.
3. Install [`bws`](https://bitwarden.com/help/secrets-manager-cli/), save the token and look up the project ID:

   ```sh
   mkdir -p -m 700 ~/.config/open-agent-keys && cd ~/.config/open-agent-keys
   pbpaste > token && chmod 600 token
   BWS_ACCESS_TOKEN=$(cat token) bws project list
   ```

4. Write `~/.config/open-agent-keys/config.ini`:

   ```ini
   [store]
   type = bitwarden

   [scope Personal]
   id = <project id>
   ```

For EU or self-hosted servers, set `BWS_SERVER_URL` in your environment.

</details>

On Linux, use `wl-paste` or `xclip -o` in place of `pbpaste`.

**3. Tell your agents.** Copy [`AGENTS.snippet.md`](AGENTS.snippet.md) into your global agent instructions (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, …). The tool keeps values out of the transcript; the instructions keep the agent from going around the tool.

The skill that `install.sh` put in place carries the rules, sends the agent to `open-agent-keys --help` for the commands (so they always match the installed version), and makes `/open-agent-keys` (or `@` in Codex) available. Keep both. A skill loads only when the agent reaches for it, so the snippet is what stops an agent from going around the tool when it never thought to use it. `install.sh` copies `SKILL.md` rather than linking it, because Claude Code and Codex skip a skill whose `SKILL.md` is a symlink.

**4. Add a key:**

```sh
pbpaste | open-agent-keys add "OpenAI Scripts" --tag OpenAI \
  --note "Scripts and evals; platform.openai.com, project scripts"
```

## Commands

Each is a subcommand of `open-agent-keys`:

- `list [WORD]`: names, tags and notes, filtered by WORD; never values
- `run NAME[=SECRET]... -- CMD`: run CMD with only those secrets as env vars. Its stdout and stderr pass through `open-agent-keys`, which replaces each value, its percent-encoded and base64 forms, and any 12 bytes in a row of them with `***` (values shorter than six characters are left alone). The child therefore writes to pipes, not a terminal, and output whose end could be the start of a value waits for the next write or for the child to exit.
- `env FILE NAME[=SECRET]...`: update those lines in a mode-600 dotenv file. The replacement is written in the target directory and published atomically. Symbolic links keep pointing to their target. Files with multiple hard links are refused so their aliases stay consistent.
- `add "Title" --note TEXT [--scope S] [--tag T]...`: create a key from one line on stdin
- `note NAME TEXT`: replace a key's note
- `rm NAME`: remove a key

Details:

- **Renaming.** `NAME=SECRET` exposes secret SECRET under env name NAME: `run OPENAI_API_KEY=OPENAI_SCRIPTS -- …`.
- **`env` output.** `env` keeps `export` prefixes and single-quotes values with spaces or `$`. It refuses values containing quotes or line breaks; use `run` for those.
- **Where `add` goes.** `add` uses the first scope unless `--scope` says otherwise.

## Scopes

List several scopes to keep keys apart, for instance your own and your employer's:

```ini
[store]
type = 1password
; token_file defaults to ~/.config/open-agent-keys/token

[scope Personal]
id = <vault id>

[scope Work]
id = <vault id>
prefix = WORK_
```

- **Names show the scope.** A key's name is its scope's prefix plus its title in upper case, with spaces as underscores: "Gemini Prod" in `Work` is `WORK_GEMINI_PROD`. The name alone tells an agent which side a key belongs to, so a personal script cannot pick up a company key by accident.
- **No guessing on clashes.** If two items map to the same name (say "API Key" and "API-Key"), every command stops and asks you to rename one.
- **Tags stay grouped (1Password).** Tags nest under the scope (`Work/Gemini`), so the 1Password sidebar never mixes the two.

## Keeping values

1Password allows a service account 1,000 requests a day on personal and Families plans ([limits](https://developer.1password.com/docs/service-accounts/rate-limits/)). A script that reads one key on every call can use that up, and then no key can be read until the day is over. To avoid it, let `open-agent-keys` keep the values it has read:

```ini
[store]
type = 1password
cache_values = 24h
```

- **Within that time** (`h` or `d`), a key read before comes from the `kept-values` folder in the config directory and costs no request.
- **While the store is rate-limiting**, an older kept value is used as well, with a line on stderr saying how old it is. `list` shows the names it last saw. Any other failure still stops the command.
- **When you replace a key** in the store, run `open-agent-keys list`: it drops the values of items that changed or went away. Until then, the old value can be used for as long as you set.
- **Turning it off** (removing the line) deletes them at the next command.

It is off by default because the values then sit on your disk, unencrypted, in files only you can read (mode 600). The token file beside it already opens the same keys, with one difference: revoking the token does not take back values already kept. Delete `kept-values` too.

## 1Password and Bitwarden compared

| | 1Password | Bitwarden Secrets Manager |
|---|---|---|
| Machine identity | Service account | Machine account |
| Scope | Vault | Project |
| Tags | Yes, nested under the scope | No |
| `rm` | Moves to Archive (restorable) | Deletes permanently |
| `add` passes the value | On stdin | As a `bws` argument, visible to `ps` while `bws` runs |
| Request quota | Daily, per account (`op service-account ratelimit`) | General API rate limits only |

Bitwarden's regular password manager CLI (`bw`) is not supported, on purpose. It unlocks with your master password and then sees your whole vault, which is exactly what `open-agent-keys` exists to prevent.

## Security model

**It guarantees:**

- The agent's credential sees only the scopes you granted, never your personal vault.
- No value passes through `open-agent-keys`'s own output, and none is kept on disk unless you set `cache_values`.
- A value a `run` child prints as is, percent-encoded or in base64, whole or 12 bytes or more of it, reaches the screen as `***`. A command that echoes a bad argument, such as `psql` given a value that is not a connection string, no longer puts the value in the transcript.

**It does not protect against:**

- **A child command that prints or logs a value in another form.** `run` masks the value as is, percent-encoded and in base64. Fewer than 12 bytes of it, a value the child derives from it (a password decoded out of a JSON bundle), or a value written to a file or sent over the network gets through.
- **An agent that reads the token file**, or the `kept-values` folder with `cache_values` on. The agent runs as you, and `open-agent-keys` needs those files, so the agent can read them, or call `op` or `bws` directly. The instructions forbid it, and the token's grant limits what it reaches. Keep them at mode 600, and revoke the service account or machine account if the machine is compromised.
- **An agent that ignores its instructions** and runs `env` into a file it then reads. The instructions and the transcript make that visible, not impossible.

## FAQ

<details>
<summary><b>Why not just <code>op run</code> or <code>bws run</code>?</b></summary>

If you use one store and are happy writing `op://` references, a service account with `op run` gets you most of the way. `open-agent-keys` adds what agents need on top:

- one interface across both stores
- keys an agent can find by name and note
- scope prefixes that keep work and personal keys apart
- a fixed rule for what to do on failure
- a cache that keeps 1Password's request quota for reads that matter

</details>

<details>
<summary><b>Does it work inside agent sandboxes?</b></summary>

Yes, as long as the sandbox allows network access and lets the agent read `~/.config/open-agent-keys`. Set `OPEN_AGENT_KEYS_CONFIG_DIR` to keep the config somewhere else.

If that directory is read-only, the cache cannot be refreshed. A lookup the cache cannot answer then lists the store again, and on 1Password it also re-fetches every note, which costs one request per item against the quota.

</details>

## License

[MIT](LICENSE)
