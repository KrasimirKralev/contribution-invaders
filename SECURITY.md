# Security policy

The action receives a GitHub token, so security reports are welcome.

## Reporting a vulnerability

Report it privately through GitHub: **Security → Report a vulnerability** on this repository. If
there is no such button, open an issue that says only that you have a security report, without
details, and you will be given a private way to send it.

Never paste a token.

## What the action does with your token

It sends it to `https://api.github.com/graphql` to read the contribution calendar, and nowhere else.

## Supported versions

Only the latest release gets fixes.
