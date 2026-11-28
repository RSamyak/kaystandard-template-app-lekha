# Lekha

The template for a lekha: a page whose records are a log of events, kept in a repo the owner controls.  The example is a list.  It is at [rsamyak.github.io/kaystandard-template-app-lekha](https://rsamyak.github.io/kaystandard-template-app-lekha/).

```
index.html   the page and its tabs
sw.js        keeps the app's files for offline use
app/         the app: its book and its page
lib/         the frame, the books, sync, the remotes, and the parts
```

The frame is the header, the tabs, Settings last, and the phone and desktop layout.  The app draws only inside its own tabs.

## Start an app

1. On GitHub, use this template.  Turn on Pages, from `main`, at the root.
2. Make the app's data template, `<app>-template-data`, from [kaystandard-template-app-lekha-data](https://github.com/RSamyak/kaystandard-template-app-lekha-data), with the app's own sample.
3. Replace `app/`, the sections and title in `index.html`, and `icon.svg`.  Change `lib/` as the app needs.

## The app

```js
open({ name: "Fuel", noun: "vehicle", reduce, initial, render, snapshot });
```

- `reduce(state, event)` folds one of the app's events into state.  Pure.  `initial()` is an empty book.
- `render(lekha)` draws `lekha.state` into the app's sections, and calls `lekha.append(event)` for a change.
- `snapshot(state)` returns `{ columns, rows }`, the book as it stands.  Settings downloads it as CSV and as JSON.  Export downloads the log, which Import reads back.
- `settings(lekha)` returns the app's own controls for the open book.  They sit in the book's card in Settings.
- Each `<section id="…" data-tab="…">` in `<main>` is a tab.  Two to four, one word each.  Settings is added last.
- `books: "one"` for an app with a single book.
- An event is `{ kind, … }`.  The time and device are added.  Kinds starting `lekha.` are the frame's.
- `lib/entries.js` keeps versioned entries; `lib/money.js` exact amounts; `lib/dates.js` dates; `lib/ui.js` the parts.

## Records

```
<book>/log/<device>/<yyyy-mm>.jsonl
```

One event to a line.  A device writes only its own files, so devices never collide, and a bulk import is one commit.  A book's name and lock are events too.  The repo is the truth; each device keeps a copy and what it has not sent.

The remote is an interface: `files()`, `read(id)`, `write(path, text, message, id)`.  GitHub and a folder are its adapters, and the host is a transport, never the data model.  A server of your own would be a third.

## Connect

1. Make a private repo from the app's data template.
2. Make a [fine-grained token](https://github.com/settings/personal-access-tokens/new) for that repo only, with Contents read and write.
3. Settings, Sync: paste `owner/repo` and the token, then Connect.  Or, in Chrome, Edge, or Arc, choose a folder holding the books.
4. Share link sends the repo and token to another device, after `#`, so the token never reaches a server.  On iPhone, open the link in Safari and add it to the Home Screen.  The icon keeps the link.

Revoke the token when it is no longer needed.

## Test

```sh
node --test
python3 -m http.server -b 127.0.0.1
```
