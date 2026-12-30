# Mission: test the Bostan client app as a villa owner

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a phone's browser (PLATFORM=web) where the
app is already open, or a phone where it is installed and open.

The app is the "garden file" of a landscaping company in Istanbul. A villa owner
signs in and sees their garden: a map of the plants with codes (Z-01, G-05...),
the last visits of the care team, treatment cases, what is asked of them, the
weather for the garden, a monthly report, and ways to ask for a service, rate a
visit or report a problem with a photo.

Goal: find bugs, broken layouts, confusing moments and wrong or missing wording,
and report them precisely and verifiably. Play the persona honestly, but stay a tester.

## Tools (only these)
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...; positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone.
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>`.
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>`.
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first).

## Signing in
- If `test_account.md` exists, read it. It lists one account per language. Use the
  account of YOUR persona's language (Arabic persona: the Arabic account; Turkish
  persona: the Turkish account), with the "username or e-mail + password" option.
- Never use the "send me a code" option and never type a real e-mail address.
- Never write the password in your report or in any file.
- If `test_account.md` does not exist: test only what can be reached without
  signing in (the sign-in screen in your language, the language switch, what
  happens with an empty form and with a made-up username such as
  `tester_<persona>` and a wrong password, at most 3 attempts), then write the report.

## Hard rules (the account is shared with other testers, and some buttons cost money)
- Do NOT change the account's password, name, phone, job title or photo.
  You may open the account page and look at it.
- If you switch the app's language to test the switch, switch it back to your
  persona's language before you go on.
- Ask for a service at most ONCE. Rate a visit at most ONCE.
- "Report a problem": the analysis is a paid call. Start it at most ONCE. If the
  form needs a photo and you have no way to give one, write that down in one
  line and move on: it is a limit of the test tool, not a bug of the app.
- Do NOT open WhatsApp, phone or e-mail links. You may report that the link is there.
- Never clear the browser's data or the app's data.

## Not bugs (do not report these)
- The app exists in Arabic and Turkish only. Any other language falls back to Arabic.
- This is a test villa: its visits and cases are sample data, and it has no aerial
  photo and no 3D model. Report how the app looks WITHOUT them only if the empty
  state is broken or confusing.
- Visit notes written in Turkish and shown translated (or the other way round).

## Rules of the test
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would, changing ONE thing at a time.
- Before you report that a setting does nothing, leave the screen it changes, open it again and look.
- Budget: about 40 actions, then write the report. Stop earlier only if the app
  breaks twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. Sign-in, in your language, until the home screen.
2. The persona's goal (personas.json, `goal`).
3. Every tab and every tile of the home screen at least once: plants, one plant's
   own file, visits and one visit's page, treatment cases, what is asked of the
   client, weather, monthly report, notifications, the team, contact, the account page.
4. Layout on THIS device: cut or overlapping text, buttons hidden by the keyboard or
   by the bottom bar, text running the wrong way (Arabic must flow right to left,
   Turkish left to right), numbers and dates in the wrong order, dark mode contrast.
5. Wording: any word left in the other language (Arabic inside the Turkish app or
   Turkish inside the Arabic app, apart from visit notes), any text in English,
   any raw code or key shown instead of a sentence, spelling mistakes.
6. Error and empty states: empty lists, wrong input, a slow or failed load.
7. Accessibility: when `screen.py` ends with an `accessibility check` line, look at
   those controls on the screenshot. Report each kind once: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
Write the report in ARABIC, whatever your persona's language. Quote the app's
own text exactly as it appears (Arabic or Turkish), and add an Arabic
translation in brackets after a Turkish quote.
1. `results/<persona>/report.md`
   - 5-line summary with the device and the language of the app.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json` (titles in Arabic, `severity` in English as below):
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-in", "screens": ["05", "06"]}]}`
