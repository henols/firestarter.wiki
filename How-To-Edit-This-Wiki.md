# How To Edit This Wiki

This page describes the mechanics behind this wiki, not the Firestarter project itself. If you are looking for reference documentation on chips, protocols, or hardware, start from [Home](Home) instead.

## The wiki is the source

This wiki is edited directly, here, through the web interface. There is no in-repo copy of these pages anywhere in `firestarter_prom`, `firestarter`, or `firestarter_app`, and no publish step that overwrites or replaces what you save. An edit you make here is the change — nothing later replays over it, and there is no separate source directory to keep in step with what you are reading.

## How page names are derived

A wiki page's name comes directly from its filename, with no separate list to keep in step. A file named `Shield-Revisions.md` becomes the page "Shield Revisions", reachable at the URL path `/wiki/Shield-Revisions`. Hyphens in the filename render as spaces in the page title, which is why a page title can never contain a literal hyphen — a hyphen in a name is always read as a word separator.

## Linking between pages

The only link form recognized between pages on this wiki is a plain markdown link with no file extension, for example:

```
[Link text](Page-Name)
```

A link that ends in `.md`, a double-bracketed link such as `[[Page Name]]`, or a reference-style link such as `[text][ref]` will fail this wiki's link check and will not be accepted. Link by the exact page name, with the correct case.

## Claim stamps on chip and protocol pages

Any page making per-chip or per-protocol claims — a supported part number, an algorithm value, a voltage — carries an invisible stamp comment naming a database hash and a verification date, in this form:

```
<!-- firestarter-claim-stamp: db-sha256-16=<16hex> verified=<YYYY-MM-DD> -->
```

A page whose claims are scoped to one clearly delimited table may also mark that table with a pair of sentinel comments so a scheduled check can resolve exactly the claims inside it against the current database, rather than scraping the whole page:

```
<!-- firestarter-claims-begin -->
...
<!-- firestarter-claims-end -->
```

Copy both forms verbatim when you add or extend a claim-bearing page; a scheduled check reads them to confirm the claims still resolve against the current chip database and flags the stamp as stale when the database has moved on since `verified=`.
