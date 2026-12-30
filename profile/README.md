<a href="https://aronce.ai">
  <img src="https://aronce.ai/images/og-proves-its-work.png" alt="Aronce: the engineering team that proves its work" width="640">
</a>

Aronce fixes bugs, turns CI green, reviews pull requests and builds apps. It works in your repository, runs your own checks, and brings every change back with the evidence for you to approve.

**[Start in the web app](https://app.aronce.ai)** · [Quickstart](https://aronce.ai/docs/quickstart/) · [Docs](https://aronce.ai/docs/) · [Pricing](https://aronce.ai/pricing/) · [Website](https://aronce.ai)

## Install the CLI

macOS and Linux:

```bash
curl -fsSL https://app.aronce.ai/cli | sh
```

Windows (PowerShell):

```powershell
irm https://app.aronce.ai/cli.ps1 | iex
```

Then run `aronce` inside any project.

## How a change is verified

1. Each run works in a fresh sandbox.
2. It runs your repository's own install, lint and test commands, and scans for secrets.
3. For a bug fix, it tries to write a test that fails before the fix and passes after, and tells you when it couldn't.
4. A second model reviews the change independently.
5. By default, nothing is delivered until you approve it.

More in [Verification](https://aronce.ai/docs/platform/verification/).

## Where you can use it

| | |
|---|---|
| **Web app** | [Start sessions and review changes](https://aronce.ai/docs/web-app/sessions/) |
| **CLI** | [Install](https://aronce.ai/docs/cli/install/) and [use it](https://aronce.ai/docs/cli/using-the-cli/) in your terminal |
| **GitHub Actions** | [`aronce/action`](https://github.com/aronce/action): review pull requests, fix failing CI, run any task |
| **Slack, Linear, Jira** | [Start work where your team talks](https://aronce.ai/docs/integrations/slack-linear-jira/) |
| **SDKs** | TypeScript: [`@aronce/sdk`](https://www.npmjs.com/package/@aronce/sdk) · Python: [`aronce-sdk`](https://pypi.org/project/aronce-sdk/) |
| **Automations** | [Run on a schedule, a GitHub event or a webhook](https://aronce.ai/docs/automations/overview/) |

## Help

[FAQ](https://aronce.ai/docs/reference/faq/) · [Troubleshooting](https://aronce.ai/docs/reference/troubleshooting/) · [Security](https://aronce.ai/security/) · [support@aronce.ai](mailto:support@aronce.ai)
