---
name: track-testing-progress
description: Report how an Android app's Google Play closed test on TesterWave is going. Use when the user asks about the status or progress of their apps on TesterWave, how many testers have joined, how many days are left, when they can apply for production access, or why testers aren't joining.
---

# Track testing progress

Use the TesterWave connector's read-only tools to tell the user where their apps stand against Google Play's closed-test requirement. Nothing in this skill changes an app.

## Choose the tool

- **Every app, or the user didn't name one:** call `list_apps`. Each app carries its `status` and `progress`.
- **One app in depth:** call `get_app` with the app's `id`. It adds every tester (`roster`), testers who couldn't join (`turnedAway`), where the test is offered (`campaign.reach`) and recent activity (`events`).
- **Credits:** call `get_credits`.

To find an app the user names, match it against `title` and `packageId` in the answer from `list_apps`. If more than one fits, ask which they mean.

## Read the status

| `status` | Meaning |
| --- | --- |
| `draft` | Not submitted yet. If `verification.state` is `passed`, it is ready to submit |
| `verifying` | The check that testers can reach the app is running |
| `open` | Finding testers. `progress.slotsTaken` of `testersWanted` slots are taken |
| `filled` | Every slot is taken and the last testers are still opting in |
| `running` | Every slot is taken and the testers are opted in. The days are counting once `progress.clockStartedAt` is set |
| `eligible` | Google's requirement is met. The user can apply for production access |
| `completed` | Marked as done. Testers stay opted in until `holdUntil` while Google reviews |
| `paused` | Not taking new testers. Testers already in the test carry on |
| `cancelled` | Stopped by the user |
| `expired` | Closed because no testers joined in time. The credits were returned |

If `takenDownAt` is set, TesterWave removed the app, and `takenDownReason` says why.

## Read the progress

- `joined` is how many testers Google counts now, and `requiredTesters` is how many have to stay opted in.
- `clockStartedAt` is when the required number was first reached. While it is empty, the days haven't started.
- `daysDone` of `requiredDays` is how far the count has got.
- `eligibleAt` is when the user can apply for production access, as long as nobody leaves.
- `lost` is testers who couldn't join or left early. TesterWave replaces them.
- `awaitingReview` is finished Extended tests waiting for the user's review.

In `roster`, each tester has a `status`: `queued` or `joining` (not opted in yet), `active` (opted in, with `daysPassed`), `qualified` or `paid` (finished), `in_review` or `disputed` (an Extended test being reviewed), `failed` (couldn't join) and `dropped` (left early). Testers appear by handle only.

## Answer

Lead with what the user asked. For example: "12 of 12 testers are opted in and 6 of the 14 days are done. If nobody leaves, you can apply for production access on 3 January."

- For several apps, give one line each and put the ones that need the user first.
- Write dates in plain words, and say that `eligibleAt` moves if a tester leaves.
- Don't paste a tool's answer in full, and don't list every tester unless the user asks.

## Point out what needs the user

- **`eligible`:** they can apply for production access in Play Console now. Once they have applied, offer to mark the app as done. TesterWave marks it as done by itself if the user leaves it for a while.
- **`draft` with a passed check:** it is ready to submit.
- **Testers turned away over a country:** when `turnedAway` names countries, or `campaign.reach.notOffered` isn't empty, the closed test isn't offered where some testers are. The user can add countries under Countries / regions on the closed testing track in Play Console.
- **`open` for a long time:** recruiting closes at `expiresAt`, and credits for slots nobody filled go back to the user's balance.
- **`awaitingReview` above 0:** the user reviews what Extended testers sent in the TesterWave portal at https://app.testerwave.com. It can't be done from here.
- **Fewer spare testers than they would like:** offer to add tester slots.

## Keep in mind

- Use the numbers the tools return for testers and days. Don't assume them.
- TesterWave keeps testers opted in and counts the days. Google still reviews the app and decides, so don't promise that the app will be approved.
- If a tool call is refused, pass on its message. When the user isn't signed in, ask them to connect the TesterWave connector again.
