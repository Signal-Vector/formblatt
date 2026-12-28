<a href="https://formblatt.com"><img src="assets/header.png" alt="Formblatt. Your tables, in your assistant. Address: https://formblatt.com/mcp. Sign in with your account, no key. Opens one workspace, to read." width="880"></a>

[Formblatt](https://formblatt.com) keeps orders, contacts and projects in linked tables that a team edits at once.
Connect it to Claude, ChatGPT or your editor, and ask about your tables in your own words.

**[Connect](#connect)** · **[What it can do](#what-it-can-do)** · **[Security](#security)** · **[Help](#help)**

## For example

<img src="assets/example.png" alt="Example. You ask: which shipments are held, and what do they weigh? Your assistant reads the table Shipments and finds two rows: SH-4821 with 1,240 kg and SH-4809 with 300 kg." width="880">

The data is invented. More to try:

- *Summarize the orders that came in this week, by customer.*
- *Is there already a contact at this company? If not, add one.*
- *Mark these three shipments as arrived.*

## Connect

You need a [Formblatt account](https://formblatt.com). The free plan is enough. There is nothing to install or run, and no key to copy.

### Claude, on the web and desktop

Add a custom connector under **Settings, Connectors**, with this address:

```
https://formblatt.com/mcp
```

### Claude Code

The connection and the skill together:

```sh
claude plugin marketplace add Signal-Vector/formblatt
claude plugin install formblatt@formblatt
```

Or only the connection:

```sh
claude mcp add --transport http formblatt https://formblatt.com/mcp
```

Then type `/mcp` to sign in.

### ChatGPT and Codex

In ChatGPT, add the address above as a connector. For Codex, add this repository, then install Formblatt in the ChatGPT desktop app:

```sh
codex plugin marketplace add Signal-Vector/formblatt
```

### Other products

Any product that speaks [MCP](https://modelcontextprotocol.io) over HTTP and signs in with a Client ID Metadata Document, as its
documentation will say. Products that register themselves do not work yet:

```json
{
  "mcpServers": {
    "formblatt": { "url": "https://formblatt.com/mcp" }
  }
}
```

If yours does not work, [tell us which one it is](#help).

## What it can do

| Tool | What it does | Access |
|:--|:--|:--|
| `list_tables` | Lists your projects and tables | Read |
| `describe_table` | Shows the columns of a table and their options | Read |
| `find_rows` | Finds rows with filters, and sorts them. 25 at a time | Read |
| `get_row` | Reads one row, with the names of the rows it links to | Read |
| `create_rows` | Adds up to 50 rows at a time | Write |
| `update_rows` | Changes up to 50 rows at a time | Write |
| `create_project` | Creates a project with its tables and columns | Create |
| `create_table` | Adds a table to a project | Create |
| `create_columns` | Adds columns to a table | Create |

**It cannot** delete anything, change or rename the tables and columns you have, invite people or touch your plan. There are no tools for that.

## Security

**You choose what it opens.** One workspace, or one project in it. Read is chosen at first. Writing is up to you, and so is creating, which only owners of a workspace can allow.

**It never does more than you can.** If you can only view a table, so can your assistant. This is checked on every request.

**You can end it at any time.** Under **Settings, Assistants**. It works at once. A new password ends all of them, and
owners can see and end the connections to their workspace.

**We never see your chat.** We get what your assistant asks for, such as "held shipments". What it reads goes to the company that runs your
assistant, under the terms you have with them.

**Check before you allow.** Signing in starts at `https://formblatt.com`, and leads to Google or Apple only if you choose them. Neither we nor your assistant will ask for your password in a chat.

> [!IMPORTANT]
> Assistants can be misled by text that they read, also by text in a table. If other people can write in your tables, keep the
> connection on Read, or look at each change before you allow it.

Found a problem? Please report it privately: [SECURITY.md](SECURITY.md).

## What is in this repository

| File | What it is |
|:--|:--|
| [`skills/formblatt`](skills/formblatt/SKILL.md) | The skill: how an assistant should work with your tables. Two minutes to read, and no code |
| [`.claude-plugin`](.claude-plugin), [`.mcp.json`](.mcp.json) | The package for Claude Code |
| [`plugin.json`](plugin.json), [`mcp.json`](mcp.json) | The package for Codex and ChatGPT |

The server is part of Formblatt and runs at formblatt.com. Its code is not here.

**Writing a program instead?** Use the [API](https://formblatt.com/docs/api/), with a key of its own.

## Help

- Something does not work: [open an issue](https://github.com/Signal-Vector/formblatt/issues). Please leave out what is in your tables.
- Anything else: [info@signalvector.xyz](mailto:info@signalvector.xyz)

---

Made by SignalVector, who run [formblatt.com](https://formblatt.com) · [Privacy](https://formblatt.com/privacy/) · [Terms](https://formblatt.com/terms/) · [MIT licence](LICENSE), except for the name and logo
