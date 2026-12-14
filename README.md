# SR tests

Small test pages that check how screen readers actually behave, published with GitHub Pages.

Each test lives in its own folder with an `index.html`, and is listed on the root `index.html`.

## Tests

| Folder | What it checks |
| --- | --- |
| [`message-with-role-alert/`](message-with-role-alert/) | Is a status message announced, without a focus move, when its `role="alert"` element is (1) already in the DOM before the text arrives, or (2) inserted together with the text? |
| [`message-with-role-status/`](message-with-role-status/) | The same check for a `role="status"` region. |
| [`message-with-aria-live-polite/`](message-with-aria-live-polite/) | The same check for an `aria-live="polite"` region. |

## Screen reader combinations

Unless a test says otherwise, test on:

| OS | Browser | Screen reader |
| --- | --- | --- |
| Windows | Firefox | NVDA |
| Windows | Chrome | NVDA |
| Windows | Chrome | JAWS |
| Windows | Firefox | JAWS |
| macOS | Safari | VoiceOver |
| macOS | Chrome | VoiceOver |
| iOS | Safari | VoiceOver |
| iOS | Chrome | VoiceOver |
| Android | Chrome | TalkBack |

## Add a test

1. Create a folder with an `index.html`. Keep it plain HTML, CSS and JavaScript, with no build step.
2. Add a link to it in the root `index.html` and a row to the table above.
3. Keep the page's results table as plain text. Results are reported and the table is updated in the repo.
