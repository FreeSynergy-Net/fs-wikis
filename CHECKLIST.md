# Checklist fs-wikis

- [x] 2026-12-20 First version 0.0.1 as a description over the released module `document` (v0.0.1): list of pages, locked page view, blueprint check clean with `--drift`
- [ ] First landing: `main` is empty (licence files only); the branch `unreviewed/wiki-first-version` needs a review row, then it becomes `main`; no tag before that
- [ ] Run `fs-starter --sample-data --picture` on both descriptions (not run yet)
- [ ] W-F2 page view is locked by the host (`mark-not-drawn`, block `code-editor` cannot draw the AI mark): needs the mark in the block (fs-kernel-components, same card as fs-writers)
- [ ] Subtype Page in the module `document` (AS2 `Page` extends `Document`), so the wiki lists only pages, not every document
- [ ] Page tree (parent of a page, a reference between records), links `[[Page]]`, backlinks, search and history of a page: commands in the module `document`, then forms; the four forms of the earlier branch (tree, search, page, history) are in the git history of `unreviewed/programm-grundversion`
- [ ] Reading mode and editing mode (editing needs a right on the page or group): a command `page.edit` and a right in the module
- [ ] Delete and restore of a page: no command in `fs-module-document` yet
- [ ] Shared texts: `menu-new` ("New") is a program text; move to the shared set `common.new` when the shared text catalog exists
- [ ] Frontend names: the forms say `extends = "net.freesynergy.Wikis"`; revisit when frontends become their own packages
- [ ] Icon missing: the generated desktop file has no `Icon=` (icon set card)
- [ ] Release only through CI from a tag, after the first landing and a review
