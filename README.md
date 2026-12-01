# portfolio.sterniotis.com

The published portfolio site of Nick Sterniotis: infrastructure and site reliability engineering, with the
evidence behind each claim, and the CV.

Live: https://portfolio.sterniotis.com/

## What lives in this repository

- `main` holds this `README.md` and `LICENSE`, and nothing else. It is not an authoring surface: what it
  carries is the repository's creation commit and, since then, the occasional wording fix to this file,
  merged through a pull request. Nothing the site shows is read from this branch.
- `gh-pages` holds the Hugo build artifact that GitHub Pages serves. CI replaces that branch in full on
  every deploy and keeps it at one commit.

## Built from a private source: please do not open PRs here

Every page on the site is authored in a private repository and published to `gh-pages` by a workflow. The
site's text, layout and assets have exactly one source, and it is not here. Pull requests are not accepted
here; anything committed is discarded by the next deploy. Issues are disabled here.

If you found an error on the site, write to nick@sterniotis.com and it will be corrected at the source.

## Licence

Copyright (c) 2026 Nick Sterniotis. All rights reserved. See [LICENSE](LICENSE).
