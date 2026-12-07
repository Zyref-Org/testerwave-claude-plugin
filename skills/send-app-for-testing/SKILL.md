---
name: send-app-for-testing
description: Send an Android app to TesterWave to get testers for its Google Play closed test. Use when the user wants testers for an Android app, has to meet Google Play's closed testing requirement of 12 testers for 14 days before production access, or asks to add, set up, check or submit an app on TesterWave.
---

# Send an app for testing

TesterWave finds testers for Android apps that have to pass Google Play's closed test before they can be published. Use the TesterWave connector's tools to take one app from a package name to a submitted test.

## Check that the app qualifies

TesterWave only takes an app that belongs to the user, is in closed testing in Play Console, and has no public page on Google Play yet.

If the user says the app is already live on Google Play, tell them TesterWave can't take it and stop. Don't create a draft for it.

## Steps

### 1. Read the prices and limits

Call `get_credits`. It returns the credits the user can spend (`available`), the cost per tester (`quickCost` and `extendedCost`), how many testers an app may ask for (`minTesters` to `maxTesters`) and where credits are bought (`buyUrl`).

### 2. Settle the choices

Ask only for what the user hasn't already said:

- **Package name**, such as `com.example.app`.
- **Test type.** With `quick`, testers opt in to the closed test and stay opted in. It suits an app the developer has already tested. With `extended`, testers also install the app, use it and send written feedback with screenshots, and each tester costs more. Use `quick` unless the user wants feedback.
- **Number of testers.** Suggest a couple more than `minTesters`, so that one tester leaving doesn't push the date back.
- **Instructions**, for `extended` only: what testers should try, up to 4,000 characters.

Tell the user the total in credits, which is the number of testers times the cost per tester, next to their balance.

### 3. Create the draft

Call `create_app` with `packageId`, `mode`, `testersWanted` and, for an Extended test, `instructions`. A draft costs nothing. Keep `app.id` for the steps that follow.

If the answer says the user is already testing this app, find it with `list_apps` and offer to add testers to it instead.

### 4. Have the user add the tester group

Call `get_app` and read `group`. It is the Google Group that TesterWave's testers belong to. Only the user can do this step, in Play Console:

1. Open the app's closed testing track.
2. On the Testers tab, choose Google Groups and add the address from `group`.
3. Save, and make sure a release is rolled out on that track.

Give the user the exact address, then wait until they say it is done. Google can take a few minutes to apply the change.

### 5. Check tester access

Call `check_app_access`. The check runs in the background and usually takes under a minute. Then call `get_app` and read `campaign.verification`.

While `state` is `running`, call `get_app` again after a short pause. If it is still running after a few tries, say so and offer to look again later.

### 6. Act on the result

Pass on `verification.message`, which is written for the developer. Then:

| Result | Meaning | Next |
| --- | --- | --- |
| `state` is `passed` | Testers can reach the test build | Go to step 7 |
| `published` is `yes` | The app is already public on Google Play | It can't be submitted. Offer to delete the draft with `delete_app` |
| `access` is `not_visible` | Testers can't see the app | The group isn't on the track yet, or no release is rolled out. The user fixes it in Play Console, then run step 5 again |
| `access` is `no_build` | The closed test has no build | The user rolls out a release on the closed testing track, then run step 5 again |
| `access` is `other_country` | The test isn't offered in the countries testers are in | The user adds more countries, or all of them, under Countries / regions on the track, then run step 5 again |
| `state` is `unavailable` | The check couldn't be run | Run step 5 again in a few minutes |

A check can pass and still say the test is offered in only some countries. Then only testers in those countries can join. `campaign.reach` lists the countries.

### 7. Confirm, then submit

Submitting reserves credits, so ask before you call `submit_app`. Read `toSubmit` in the answer from `get_app`:

- If `creditsMissing` is above 0, don't submit. Tell the user how many credits are missing and give them `buyUrl`. Credits can only be bought in the TesterWave portal. Carry on once they say they have them.
- Otherwise tell them what it costs (`creditsNeeded`) and what they have (`creditsAvailable`), and call `submit_app` when they agree.

A passed check is good until `campaign.verifiedUntil`. If `submit_app` says the check is too old, run step 5 again.

### 8. Say what happens next

After `submit_app` the app's `status` is `open`: TesterWave is finding testers. Tell the user:

- On a Quick test testers are matched automatically, usually within minutes. An Extended test takes longer to fill because testers choose the apps they work on.
- The days Google asks for start counting once enough testers are opted in. `progress.requiredTesters` and `progress.requiredDays` in the answer give both numbers.
- TesterWave checks every day that each tester is still opted in and replaces anyone who leaves.
- Credits for slots nobody fills go back to their balance.

Offer to check on the app later.

## When a tool call is refused

The message in a refusal is written for the user, so pass it on. The common ones:

- **Not signed in, or the sign-in expired:** ask the user to connect the TesterWave connector again.
- **Missing permission:** the user connected without letting the app make changes. They connect again and allow `apps:write`.
- **No TesterWave account yet:** the user signs in once at https://app.testerwave.com, then tries again.
- **Not enough credits:** say how many are missing and give `buyUrl`.
- **Too many requests:** wait a moment before trying again.

## Keep in mind

- Use the numbers the tools return for testers, days and prices. Don't assume them.
- TesterWave provides the testers and keeps them opted in. Google still reviews the app and decides, so don't promise that the app will be approved.
- Summarise a tool's answer in a sentence or two. Don't paste it in full.
