# todo

A backlog in the terminal. One command, plain text, a JSON file in your home directory.

```bash
todo /add I have to close this ticket a, b, c by EOD
todo
todo /search ticket
todo /update 1 close tickets a and b by EOD
todo /done 1
```

`todo` with no arguments lists open items. The slash is optional: `todo add` and `todo /add` are the same command. Each `/add` is one item, so commas stay part of the text.

## Install

Python 3.9 or newer. The script uses only the standard library, and it needs a Unix-like system for file locking.

```bash
git clone https://github.com/jinwolf/todo.git
cd todo
ln -sfn "$PWD/todo" ~/.local/bin/todo
```

`~/.local/bin` needs to be on your `PATH`. You can also run `./todo` from this directory.

## Commands

| Command | What it does |
|---|---|
| `todo` | List open items |
| `todo /add <text>` | Add an item |
| `todo /list [open\|done\|all]` | List items |
| `todo /search <text>` | Find items, ignoring case |
| `todo /update <id> <text>` | Replace an item's text |
| `todo /done <id> [id...]` | Mark done |
| `todo /undo <id> [id...]` | Mark open again |
| `todo /rm <id> [id...]` | Remove items |
| `todo /help` | Show the same list |

`/list` and `/ls` are the same. `/rm` and `/remove` are the same.

Done items stay in the file. They show up in `todo /list done` and `todo /list all`, and they still match `todo /search`.

Text can also come from stdin:

```bash
echo "buy milk" | todo /add
```

## Storage

Items are stored in `~/.todo/backlog.json`. Set `TODO_FILE` to use a different file.

```json
{
  "items": [
    {
      "id": 1,
      "text": "I have to close this ticket a, b, c by EOD",
      "status": "open",
      "created": "2026-12-22T22:38:23-08:00",
      "updated": "2026-12-22T22:38:23-08:00"
    }
  ]
}
```

Ids start at 1 and are not reused. A missing id is an error, and a broken file is left as it is instead of being overwritten.
