# FreeSynergy Wikis - data package

fs-wikis is a **data package**: it holds no program code. The pages of a wiki are documents of the module `document` (repo `fs-module-document`, owner of the Document kind, ActivityStreams `Document`); the same module serves fs-writers. The program is the description of how to show them as pages.

- `scaffold.toml` - the blueprint: program `wikis`, capability `document`, module `document`, type `Document`, two frontends.
- `forms/` - W-F1 the list of pages, W-F2 one page (CommonMark). The words are the `[[message]]` entries of the forms (English and German).
- Opens as `fs-wikis`.

Dual licensed `MIT OR Apache-2.0`. Written with the help of an AI assistant (Claude).

## State

Working version 0.0.1, only lightly tested, may change. It is a list of documents shown as pages. Opening a page is locked: the editor block cannot draw the AI mark yet, so the page does not show its document. There is no page tree, no links, no search and no history yet. Open items: `CHECKLIST.md`.
