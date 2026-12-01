# portfolio.sterniotis.com

The published portfolio site of Nick Sterniotis: infrastructure and platform engineering, with the
evidence behind each claim, and the CV.

Live: https://portfolio.sterniotis.com/

## What lives in this repository

- `main` holds this `README.md` and `LICENSE`, and nothing else. It is the repository's creation
  commit and it is not edited by hand.
- `gh-pages` holds the Hugo build artifact that GitHub Pages serves. It is rewritten in full by CI on
  every deploy and is kept at one commit.

## Built from a private source: please do not open PRs here

Every page on the site is authored in a private repository and published to `gh-pages` by a workflow,
so anything committed in this repository is discarded by the next deploy. Issues and pull requests
are disabled here for that reason.

If you found an error on the site, write to nick@sterniotis.com and it will be fixed at the source.

## Licence

Copyright (c) 2026 Nick Sterniotis. All rights reserved. See [LICENSE](LICENSE).
