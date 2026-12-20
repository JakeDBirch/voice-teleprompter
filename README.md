# Voice Teleprompter

A single-page teleprompter that scrolls as you speak, loads its script from a Google Doc, and writes edits back to that doc.

## Run it

The page needs a real web address for the microphone and Google sign-in, so serve the folder instead of double-clicking the file:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome (Edge and Safari also work; Firefox has no speech recognition).

To try it without Google, click **Paste text**, paste a script, and press **Start listening**.

## Link it to Google Docs (one-time, about 15 minutes)

1. Go to <https://console.cloud.google.com> and create a project.
2. In **APIs & Services > Library**, find **Google Docs API** and enable it.
3. Set up the **OAuth consent screen**: user type External, any app name, your email as the contact. Add the Google account of every person who will operate the prompter as a **test user**.
4. In **Credentials**, create an **OAuth client ID** of type **Web application**. Under **Authorized JavaScript origins** add `http://localhost:8000` (or wherever you host the page; the origin must match exactly).
5. Copy the client ID, open **Settings** in the teleprompter, and paste it into **OAuth client ID**.

After that, paste a Google Doc link into the bar and press **Open**. The first time, Google shows a "Google hasn't verified this app" screen; choose Advanced and continue. The account you sign in with needs edit access to the doc.

## Using it

| Action | How |
| --- | --- |
| Start or stop voice tracking | **Start listening** or `Space` |
| Freeze the script in place | Clicking into the text pauses automatically and leaving it resumes. **Pause** or `Tab` does it by hand |
| Full screen | **Full screen** or `F` (`Esc` exits) |
| Jump to a word | `Option`+click it (`Alt`+click on Windows) |
| Find a word or phrase and jump to it | **Find** or `Cmd`+`F`, then `Enter` for the next match, `Shift`+`Enter` for the previous, `Esc` to close |
| Go back a sentence | Say "back", "go back", "back up", "up" or "go up" (say it again for the sentence before) |
| Step back a phrase | Say "sorry", "oops" or "again" |
| Recover from a stumble | Automatic: a stumble followed by a short pause steps back to the start of the phrase. Wherever the reader actually restarts, the prompter follows within a couple of words |
| Edit the script | Click anywhere in the text and type. `Esc` or a click outside the text finishes |
| Add a paragraph | While editing, press `Enter` (splits at the cursor) |
| Remove or join paragraphs | While editing, `Backspace` at the start of a paragraph joins it to the one above; `Delete` at the end joins the one below |
| Move between paragraphs while editing | Arrow keys, or click another paragraph |
| Nudge the position | `↑` / `↓`, `PgUp` / `PgDn`, `Home`, or the mouse wheel |
| Pull in changes made in Google Docs, or retry a save | Click the status pill |

The toolbar hides while listening and comes back when the mouse moves. The dot in the bottom-right corner is green while the microphone is live. The thin bar along the bottom edge shows how far through the script you are.

## How saving works

- Edits are written to the doc when you finish editing or move to another paragraph, and also after 2.5 seconds without typing. That includes added, split, joined and removed paragraphs.
- Only the changed words are replaced, so formatting and comments elsewhere in the doc are untouched.
- Before each save the page re-reads the doc. Changes made in Google Docs are pulled into the prompter. If the same paragraph was changed in both places, the doc's version wins and your wording is kept in a panel at the bottom so you can copy it.
- The status pill shows **Saved to doc**, **Unsaved edits**, **Saving…**, or an error. Closing the tab with unsaved edits triggers a warning.
- Google sign-in lasts one hour. After that the pill shows **Sign in again to save**; click it to reconnect. Edits are held on screen until you do.

## If tracking stops

- Use Chrome or Edge on a computer. Safari works less reliably, Firefox has no speech recognition, and phones tend to cut recognition off after each sentence.
- The dot in the bottom-right corner shows the microphone: green is listening, orange means it hears you but cannot find those words near the current spot, red is a recognition error, grey is off.
- If you skip ahead or ad-lib for a while, it picks the place up again once it hears five words in a row that appear in only one spot in the script. You can also Option/Alt+click a word, or use Find, to put it back yourself.
- Settings shows the last words it heard, so you can check the microphone is being understood.
- To report a problem, open Settings and press **Copy diagnostics** right after it happens, then paste the text into a message. It contains the browser version, the settings and a log of the last few hundred things it heard and did (which includes the words spoken), but not your Google account or client ID.

## Limits

- Paragraphs added here take the formatting of the paragraph above them (a paragraph added after a heading becomes normal text). Bold, italics and other formatting can only be applied in Google Docs.
- A paragraph that holds an image or footnote cannot be removed from here.
- Only the first tab of a doc is used. Headers, footers and footnotes are ignored.
- An edit that would cross an inline image or footnote is not written; make that change in Google Docs.
- Soft line breaks (Shift+Enter in Docs) are shown as spaces.
- Speech recognition is done by the browser, which sends the audio to its speech service (Google's in Chrome).
