---
name: manage-app-testing
description: Change an app that is already on TesterWave. Use when the user asks to add more testers or spare testers, pause or resume finding testers, cancel or stop a test, edit or delete a draft, or mark an app as done after applying for production access on Google Play.
---

# Manage an app's testing

Use the TesterWave connector's tools to change an app the user has already added to TesterWave.

## Find the app and its status

Call `list_apps` and match the app the user names against `title` and `packageId`. If more than one fits, ask which they mean. Read the app's `status` before you act, because each action works only in some statuses.

## Choose the action

| The user wants to | Tool | Works when `status` is |
| --- | --- | --- |
| Change a draft | `update_app` | `draft` |
| Delete a draft | `delete_app` | `draft` |
| Add tester slots | `add_testers` | `open`, `filled` or `running` |
| Stop taking new testers for now | `pause_app` | `open` |
| Take new testers again | `resume_app` | `paused` |
| Stop the test for good | `cancel_app` | `open`, `filled`, `running` or `paused` |
| Mark the app as done | `complete_app` | `eligible` |

If the action doesn't fit the status, say why and offer the one that does. For example, a submitted app is cancelled rather than deleted, and an app that is `eligible` is marked as done rather than cancelled.

## How each action works

### Change a draft

`update_app` replaces the whole draft, so send every field. Call `get_app` first, take `packageId`, `mode`, `testersWanted` and `instructions` from `campaign`, and change only what the user asked for. A new package name means the access check has to be run again before the app can be submitted.

### Delete a draft

`delete_app` removes a draft for good. Ask the user to confirm, naming the app.

### Add tester slots

`add_testers` takes the number of slots to add, as `add`. The credits for them are reserved at once, at the price per tester the app was submitted at (`creditsPerTester`).

1. Call `get_credits`. The app's total can't go above `maxTesters`.
2. Work out the cost, which is `add` times `creditsPerTester`. If the user's `available` credits don't cover it, tell them how many are missing and give them `buyUrl`. Credits can only be bought in the TesterWave portal.
3. Tell the user the cost and call `add_testers` when they agree.

A paused app has to be resumed first.

### Pause and resume

`pause_app` stops new testers from joining. Testers already in the test carry on. `resume_app` starts taking testers again.

### Cancel a test

`cancel_app` can't be undone. Before you call it, tell the user:

- Credits for slots nobody took come back at once.
- Testers already in the test finish and are still paid, so the credits for their slots don't come back.

If they only want to stop new testers for a while, offer to pause the app instead. Call `cancel_app` once they confirm, naming the app.

### Mark an app as done

`complete_app` is for an app that has met Google's requirement, after the user has applied for production access in Play Console. Ask whether they have applied, and call it only when they say yes. Testers then stay opted in until `holdUntil`, in case Google asks for more testing, and credits for slots nobody filled come back.

## Ask first

Ask the user to confirm before `delete_app`, `cancel_app`, `add_testers` and `complete_app`. The first two can't be undone, the third reserves credits, and the last one closes the test. `update_app`, `pause_app` and `resume_app` need no confirmation when the user has asked for them plainly.

## Afterwards

Each tool answers with the app as it now stands. Tell the user the new status in a sentence, along with any credits that were reserved or returned. Don't paste the answer in full.

## When a tool call is refused

The message in a refusal is written for the user, so pass it on. The common ones:

- **Not signed in, or the sign-in expired:** ask the user to connect the TesterWave connector again.
- **Missing permission:** the user connected without letting the app make changes. They connect again and allow `apps:write`.
- **Not enough credits:** say how many are missing and give `buyUrl`.
- **Too many requests:** wait a moment before trying again.

Some things can't be done from here and stay in the TesterWave portal at https://app.testerwave.com: buying credits, reviewing what Extended testers sent, messages and the user's profile.
