# Contributing to Rustmium-open

Pull requests are welcome. Good fits:

- turning off another Google background request, ad API or data-sharing default
- cutting memory or CPU in a way that holds for any Chromium-based browser
- switching a part to one of Chromium's Rust implementations, or making one the default
- fixing a bug in one of the patches here

Not a fit: product UI, branding, or anything that only makes sense for one browser.

## How to send a change

1. For anything bigger than a few lines, open an issue first so we can agree on the approach.
2. Branch from the default branch (the newest `rustmium-<version>`) and open the pull request against it.
3. One change per pull request. Touch only the files the change needs.
4. Mark each change with a comment saying why, in the style the patches use:
   `// Rustmium: no request to accounts.google.com/ListAccounts. ...`
5. In the description, say what changes for a person using the browser, and how you checked it (built it? on
   which platform? which test?). It's fine if you could not build Chromium; say so.

## How a change lands

This repository is generated from the patch set the Halo browser builds, so that what is published here is always
what was built. A pull request is therefore not merged with the GitHub button. Instead:

1. A maintainer reviews it. Every change here ends up in a shipped browser, so review is careful and can take a
   few days.
2. The maintainer brings it into the patch set and builds it.
3. The next publish adds it to the branch with you as co-author (`Co-authored-by`, so it counts on your profile),
   and closes the pull request with a link to the commit.

If the build or review turns up a problem, we'll say so on the pull request.

## License

By opening a pull request you agree that your contribution is licensed under this repository's license (the
BSD-style Chromium license in [LICENSE](../LICENSE)), and that you have the right to license it. It may be used in
the Halo browser like the rest of this repository.

## Security

Please don't open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).
