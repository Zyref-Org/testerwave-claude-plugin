# TesterWave

Find testers for your Android app's Google Play closed test, from a conversation with Claude.

Google Play asks new personal developer accounts to run a closed test with at least 12 testers opted in for 14 days in a row before an app can go to production. [TesterWave](https://testerwave.com) finds those testers, checks every day that they are still opted in and replaces anyone who leaves. This plugin connects Claude to your TesterWave account and teaches it the steps, so you can send an app for testing and follow its progress without leaving the conversation.

## What's in the plugin

- **A connector** to TesterWave's MCP server at `https://app.testerwave.com/mcp`. You sign in on TesterWave's own page and choose what Claude may do.
- **Three skills** that teach Claude how TesterWave works:
  - `send-app-for-testing` takes an app from its package name to a submitted test. It creates a draft, tells you which Google Group to add in Play Console, checks that testers can reach your test build and submits once you agree to the cost.
  - `track-testing-progress` reports how many testers are opted in, how many days are done and when you can apply for production access.
  - `manage-app-testing` adds tester slots, pauses or resumes finding testers, cancels a test, edits or deletes a draft, and marks an app as done after you've applied.

The plugin is Markdown and JSON only, plus its icon. It has no scripts, hooks or local server, and it runs nothing on your computer.

## What you need

- A TesterWave account. Sign in once at [app.testerwave.com](https://app.testerwave.com) before you connect.
- An Android app of your own that is in closed testing in Play Console and isn't public on Google Play yet. TesterWave can't take an app that already has a public store page.
- Credits to submit a test. A draft costs nothing. You buy credits, or earn them by testing other developers' apps, in the TesterWave portal and not through Claude.

## Set it up

1. Add the plugin.
2. Connect the TesterWave connector. In Claude and Cowork, open the plugin's page and connect it under Connectors. In Claude Code, run `/mcp` and sign in to `testerwave`.
3. On the TesterWave sign-in page, choose the permissions to give Claude.

## Use it

Ask in your own words:

- "I need testers for my app com.example.app. Set it up on TesterWave."
- "Which of my apps still need testers, and when can each one apply for production?"
- "How many credits do I have, and is that enough for 14 testers on an Extended test?"
- "Add two spare testers to my app."
- "I've applied for production access. Mark the app as done."

One step stays with you. Before a test can be submitted, you add TesterWave's tester group to your closed testing track in Play Console. Claude tells you the group's address and then checks that testers can reach your build.

The skills have Claude ask you first before it submits an app, adds testers, cancels a test, deletes a draft or marks an app as done, because those reserve credits or can't be undone.

TesterWave provides the testers and keeps them opted in. Google still reviews your app and makes its own decision.

## Permissions

You choose one or both when you sign in:

| Permission | Lets Claude |
| --- | --- |
| `apps:read` | See your apps, their testers and your credits |
| `apps:write` | Add apps, and edit, check, submit, pause, resume, cancel, complete or delete them |

Choose `apps:read` alone if you only want progress reports.

Some things can't be done through the plugin and stay in the TesterWave portal: buying credits and your payment history, earning credits by testing other apps, messages and reviewing what Extended testers sent, and your profile.

## Data and privacy

- **Where data goes.** The connector sends requests to `app.testerwave.com`, and you sign in at `auth.testerwave.com`. The plugin contacts no other service.
- **What is sent.** Only what you ask Claude to do with your apps: an app's package name, the test type, the number of testers, any instructions for testers, and the id of the app an action applies to.
- **What comes back.** Your apps with their status and progress, their testers, your credit balance and what testers cost. Testers appear by a handle. Their Google accounts are never shown.
- **What is stored.** The plugin stores nothing itself. TesterWave keeps your apps and tests in your account, as its privacy policy describes.
- **Disconnecting.** Remove Claude's access at any time under [connected apps](https://auth.testerwave.com/account/apps) on your TesterWave account page. Access stops within 10 minutes.

Read the [Privacy Policy](https://testerwave.com/privacy) and the [Terms of Service](https://testerwave.com/terms).

## Help

- How the connector works: [testerwave.com/mcp](https://testerwave.com/mcp)
- How TesterWave works: [testerwave.com/how-it-works](https://testerwave.com/how-it-works)
- Support: [support@testerwave.com](mailto:support@testerwave.com) or [testerwave.com/contact](https://testerwave.com/contact)

## License

MIT. See [LICENSE](LICENSE).

TesterWave is a product of Zyref, LLC. It is an independent service and isn't affiliated with Google. Google Play and Android are trademarks of Google LLC.
