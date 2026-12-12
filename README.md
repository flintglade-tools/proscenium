# Proscenium

Proscenium tests how a Windows application handles webhooks. Send a synthetic event to a local endpoint, inspect the redacted request and replay it to a receiver on the same computer. You can set a sequence of responses and repeat the test after changing your code.

## Install on Windows x64

1. [Download the release ZIP and its matching `.sha256` file](https://github.com/flintglade-tools/proscenium/releases/latest).
2. [Check the ZIP's SHA-256 hash](docs/INSTALL.md) against the value in the `.sha256` file. The initial release has no Authenticode signature, so Windows may show an unknown-publisher warning.
3. Extract the verified ZIP to a folder you control. Start `proscenium.exe` there. The local interface opens in your browser.

Flintglade builds the archive reproducibly and checks its hash before release. Each release includes a CycloneDX software bill of materials and third-party notices.

## What stays on your computer

Proscenium listens only on `127.0.0.1`. It generates a new bearer token at launch and requires it for control requests. Replays can reach only validated HTTP or HTTPS addresses on the same computer.

Before saving an event, Proscenium redacts the headers and JSON fields you selected. Captured data stays local unless you export it. Scenario files cannot run scripts, load remote schemas or contain signing secrets.

See [Security](SECURITY.md), [Privacy](docs/PRIVACY.md) and [Data removal](docs/DATA-REMOVAL.md).

## Free and Pro

The free edition provides two endpoints and keeps the latest 100 redacted events.

[Pro costs $49 through Stripe](https://licenses.flintglade.com/buy/proscenium). The one-time purchase licenses one user for the 0.x releases. Pro adds unlimited endpoints, longer local retention, advanced signature fixtures, schema checks, mutation matrices and hash-chained evidence exports. It can run scenarios in continuous integration and write JUnit results.

Activation periodically renews a signed license lease. During a network outage, access lasts until that lease expires, up to 14 days. Refunds and payment disputes revoke access.

## License and support

This repository contains customer documentation and verified releases. The source code is proprietary. The [application license](LICENSE.txt) applies to the compiled software.

For product, billing, refund, accessibility, privacy or security questions, email [support@flintglade.com](mailto:support@flintglade.com). Leave out full card numbers, passwords, tokens, private keys, license keys and real customer payloads.
