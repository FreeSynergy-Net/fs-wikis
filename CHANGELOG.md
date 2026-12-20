# Changelog

Version = tag.

## 0.0.1

Working version, only lightly tested, may change. Not released yet.

- The wiki is a list of documents shown as pages (documents of the module `document`, the same module as fs-writers). The page editor is locked by the host and says so; there is no page tree, no links, no search and no history yet.
- This replaces the earlier branch plan, which named a module `text` that does not exist: the branch had four forms (tree, search, page, history) over sample data of that module; they are not kept, the cards are in `CHECKLIST.md`.
- Data package: two forms descriptions with sample data and words in English and German, generated packaging and CI callers pinned at fs-tool-release 7c8d7706 (the release caller builds the noarch RPM and the Windows x86_64 MSI), `starter_min` 0.14.0.
- Written with the help of Claude Sonnet 5.5 (Anthropic).
