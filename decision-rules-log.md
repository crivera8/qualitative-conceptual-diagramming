# Thea & Drew: decision rules log

**Scope:** `index.html`, the Figure Creation Agent (Thea & Drew).
**Started:** Oct 14, 2026. **Last updated:** Dec 17, 2026. Rules are numbered in the order
they were decided. Changes made before this log existed are recorded in `CHANGELOG.md` only.

Each rule gives what was decided, why, what changed, how it was checked, what was not
checked, and the size and SHA-256 of `index.html` after the change.

---

## Rules in force

### R1. The authors' names and contact details are removed from the visible page (TD-21)

- **Rule:** For the submission, nothing a reader of the tool can see names the authors,
  gives their affiliations, or gives their email addresses. This covers the visible page
  only. The same rule as Casting Call's R18.
- **Why:** The tools are submitted without the authors' names. Requested Oct 9 as ALL-04 for
  both tools; split Oct 12 into CC-18 (Casting Call) and TD-21 (this tool).
- **Search:** the page was searched for both authors' first and last names, both email
  addresses, `mailto:`, both institutions, the repo owner's handle, other team members'
  names, and attribution phrases ("the authors", "working paper", "created by"). The
  `<title>`, `<meta>` tags, landing page, example text and the two embedded figures were
  checked too. One place named the authors.
- **The change:**

  | # | Where it shows | Before | After |
  | --- | --- | --- | --- |
  | 1 | End of the consent notice, after "Check journal policy" | a "Questions?" heading and an "Email ..." line with both names and both emails as `mailto:` links | removed in full |

- **Restoring it:** the removed block is kept outside the repo, with a note saying where it
  goes back in (inside the consent notice, after the "Check journal policy" paragraph,
  before the closing `</div>`). It contains the names and emails, so keep it out of the
  repo and out of the submission.
- **Checks:** only those three lines changed; no author name, email or `mailto:` remains in
  `index.html`; `<h3>` and `<div>` tags balance before and after (the page has one more
  opening `<p>` than closing `</p>` both before and after, so the edit did not cause it);
  rendered in headless Chrome, both versions load with no console errors and the consent
  Continue button is present.
- **Published test (Oct 14):** the consent notice ends at "Check journal policy" with no
  names. See Test results.
- **Not changed:** `README.md` (its Contact section, names and emails), `PUBLISHING.md`
  and one older `CHANGELOG.md` entry (a first name each), and the git history still name
  the authors. So do any copies already published.
- **Main page after this change:** `index.html`, 655166 bytes, SHA-256
  `9594ecf56e0f8b400201ea0752288d8c0c23d1bda68aee9801e178b11b3d9d90`. Before: 655356 bytes,
  SHA-256 `5717130e3010a9037655f34aa4c4183c68d291c08d262c87dc1ab03349b60373` (commit
  `936e737`).
- **Enforced by:** page edit only. No effect on prompts to Claude, the diagrams or exports.

### R2. A note on the consent screen says to try another browser if a PDF won't load (TD-10)

- **Rule:** Directly under the sign-in notice, the consent screen says: "If a PDF you attach
  won't load, try a different browser." It is a plain paragraph, not a heading, so it sits
  below the sign-in notice in weight.
- **Why:** Testers saw a console panel with a PDF.js "fake worker" warning. The panel is the
  host's or a browser extension's, not the page's, so the page cannot remove it. Decided
  Oct 3: add guidance instead. The tracker places it beside the sign-in notice (ALL-02) so
  the "before you start" items sit together.
- **The change:**

  | # | Where it shows | Before | After |
  | --- | --- | --- | --- |
  | 1 | Consent screen, under "You'll need to be signed in to Claude to use this tool." | (nothing) | "If a PDF you attach won't load, try a different browser." |

- **Checks:** one line added and nothing else changed; rendered in headless Chrome, the page
  loads with no console errors and the note shows as the second line of the consent screen.
- **Published test (Oct 14):** the note shows under the sign-in notice. See Test results.
- **Not checked:** whether another browser in fact fixes a failed PDF load. The note is
  guidance; TD-11 (configuring the PDF.js worker) is the fix for the warning itself.
- **Main page after this change:** `index.html`, 655236 bytes, SHA-256
  `1edc5cca1fbdb8a3462dd647e8711d1ae7634b952915a36abe339a692737d0e2`.
- **Addition (Oct 16):** at a team member's request the same sentence also ends the hint
  under "Already have a draft of the figure?" on the intake screen, where the reader attaches
  the PDF: "…It's the figure I need, not the whole paper. If a PDF won't load, try a
  different browser." Checked in headless Chrome (no console errors; the hint shows the
  sentence). Published to the private test artifact but not viewed there. `index.html` after: 651852 bytes, SHA-256
  `7a99bffac8fca53c6328686b440279770b7b2951820bab20f6e148ef2e8957d7`.
- **Enforced by:** page edit only. No effect on prompts to Claude, the diagrams or exports.

### R3. A rate limit gets one request and the service's own wording, no auto-retry (TD-08)

- **Rule:** One send makes one request to Claude. When the service rejects it for a rate
  limit, the page shows a wait only if the service's message states one; otherwise it shows
  the service's sentence; otherwise "Too many requests right now — wait a moment and try
  again. Your message was not sent." No number is invented, and nothing is retried
  automatically.
- **Why:** A tester found retrying after a rate limit self-defeating. The tracker's
  diagnosis was of `requestClaude` in an older build (`old/index.html`, no longer in the
  repo), which retried once 1.5 seconds after a 429, so one send became two requests.
- **No change in this log entry.** The current build already meets the rule, since commit
  `823b3b1` (Oct 2): `callClaude` calls `sampleFn` once with no timer or retry, and
  `rateLimitCopy` builds the message as above. This entry records that TD-08 needs no
  further edit.
- **Checks (Oct 14, against stand-in errors, not live):** `rateLimitCopy` and
  `sampleErrorCopy` were taken from `index.html` and run in Node on eight `rate_limited`
  errors. "Try again in 2 minutes." gave "try again in 2 minutes"; "Retry after 500ms" gave
  "try again in 1 second"; "50 requests per minute exceeded" and "you have sent 12 messages
  in 10 seconds" were shown as written, with no wait; "12 requests in 10s; try again in
  60 s" gave "try again in 60 seconds"; "rate_limited", an empty message and a missing one
  gave the fallback line. `callClaude` contains one `sampleFn` call and no `setTimeout` or
  retry.
- **Not checked:** a real rate-limit error from the `sample` capability, so the service's
  actual wording is not known. The Oct 14 published test did not try to trigger one.
- **Main page:** unchanged, `index.html`, 655236 bytes, SHA-256
  `1edc5cca1fbdb8a3462dd647e8711d1ae7634b952915a36abe339a692737d0e2` (as after R2).
- **Enforced by:** `callClaude` and `rateLimitCopy` in `index.html`.

### R4. When the page cannot reach Claude, it says what the reader can do, and never "reload" (TD-20)

**Replaced by R11 (Oct 27).** The page no longer uses the claude.ai artifact runtime, so this
wording is gone; it still holds for builds up to the git tag `last-artifact-build`.

- **Rule:** If `window.claude` is missing, the page says "Open this link in a browser where
  you're signed in to claude.ai." If Claude access is missing, it asks for it again at send
  time, and if it is still missing says: "This page can't reach Claude right now. Check that
  you're signed in to claude.ai and allowed Claude access when asked, then press Thea thinks
  or Drew draws again; your last message is kept. If it keeps happening, tell whoever shared
  this link." An error the page has no wording for keeps the service's text and adds "Press
  Thea thinks or Drew draws again; your last message is kept." No message says "reload",
  which loses the intake and the conversation (TD-03).
- **Why:** TD-20. Every send on the public link showed one catch-all line ending "try
  reloading this artifact". The page asked for Claude access once at load; when that came
  back empty, nothing asked again and nothing told the reader what to do.
- **What the page cannot do:** `use('sample')` returns nothing, not an error, when access is
  unavailable, and the reasons (not declared at publish, not offered to this viewer, no
  answer to the prompt) cannot be told apart inside the page. So the tracker's idea of
  keeping the setup error and showing its mapped message is not possible.
- **Diagnosis, Oct 15:** the repo's `index.html` has used `sample` since `18b6391`
  (Sep 29), as has the `vanecon` repo, so there is one build, not two. The tracker's Oct 8
  note that the repo page calls the API directly is out of date. The public Thea & Drew
  link (published Oct 3) uses the same `sample` code. Opened from this account it failed on
  both messages sent, with no "Use Claude" prompt at all, while our private publish, which
  declares `sample`, showed the prompt and worked. With the tracker's report that the link
  fails for its creator too, this points to that publish not declaring Claude access. The
  Claude Code–published link the outside testers used could not be opened from this
  account.
- **Recommended:** republish the public link from the repo's `index.html` as
  `PUBLISHING.md` says, declaring `{"sample": {}, "downloads": true}`. Only the link's owner
  can do this; no change to the page fixes a publish that leaves it out.
- **The change:** `requestSample()` replaces the load-time-only request and is called again
  in `callClaude` when access is missing; `noSampleCopy()` gives the two messages above;
  `sampleErrorCopy`'s default branch adds the retry line.
- **Checks (Oct 15, headless Chrome with a stand-in for `window.claude`, old page vs new):**
  no `window.claude`: catch-all → the "open this link" line; access empty: catch-all → the
  "can't reach Claude" message; access empty at load but present at send: failed every send
  → Thea replied on the first; an unrecognised error: service text alone → service text plus
  the retry line; normal reply: unchanged. Live, in a private publish declaring `sample`:
  the first message got a reply with no error (access had been granted the day before).
- **Not checked:** whether asking again at send time helps in the real runtime, which may
  return the same empty answer it gave at load; the stand-in returned a new one. The new
  messages were not seen live, since access worked.
- **Main page after this change:** `index.html`, 656267 bytes, SHA-256
  `4aebd26e484406d1a7d64f8eaa6259d108baa7d8d3a18dba164cb647f5ffdfca`.
- **Web search (checked Oct 15):** no version of `index.html`, from the first commit
  (`cb1118a`) to this one, has used web search; the first version called the API with
  plain messages and no search tool. So link users have not had a reduced tool, which
  answers the tracker's question. None of R1 to R5 touches the Claude call.
- **Enforced by:** `requestSample`, `noSampleCopy` and `callClaude` in `index.html`.

### R5. No voice input for now; spoken replies stay (TD-19)

- **Rule:** The page offers no dictation. The three microphone buttons (on "How do those
  things relate to each other?", on "Anything else you'd like me to know?", and beside the
  chat box) are gone, with their status lines and the dictation code. Spoken replies stay:
  the header toggle still reads Thea and Drew aloud. Its tooltip is now "Toggle voice
  replies" (was "Toggle voice replies and dictation") and its icon is a speaker (was a
  microphone), so it no longer suggests voice input.
- **Why:** TD-19, confirmed Oct 13 without research-team discussion. Voice input comes back
  only after its transcription quality is assessed and its token cost is measured with
  PRI-02.
- **The change:** removed the three `.mic-btn` buttons, the three dictation status lines,
  `attachDictation` and its three calls, the `SpeechRecognition` check and the `.mic-btn`
  CSS; the voice toggle is disabled only when speech synthesis is unavailable. A comment at
  the voice section says where the dictation code is in the git history. Kept: the
  `.field-row-mic` layout wrapper (the two text boxes now fill its width) and the
  `.mic-status` style, which the file-upload status line still uses.
- **Checks (Oct 15):** headless Chrome with a stand-in for Claude, old page vs new: mic
  buttons 3 → 0, dictation status lines 3 → 0, the voice toggle switches on and off, the
  intake (with both text boxes filled) and a follow-up message both reach Thea, and no script
  or console errors in either. Live, in a private publish declaring `sample`: no microphone
  on the intake or the chat box, the speaker icon in the header, and Thea answered the first
  message.
- **Not checked:** spoken replies with voice switched on in the published page.
- **Main page after this change:** `index.html`, 651904 bytes, SHA-256
  `c789f0c115b3cb96f0bee1cc029a3d054ab441ec0b17b5e323817056a7db2e83`.
- **Enforced by:** page edit only. No effect on prompts to Claude, the diagrams or exports.

### R6. The transcript gets more of the height: the nudge moves into the message box (TD-12)

- **Rule:** The nudge ("Keep thinking with Thea, or have Drew draw it?", or "Keep drawing
  with Drew, or think it through with Thea?" after Drew) is the message box's placeholder,
  not a line of its own above it. The box no longer says "Type a message…". The header is
  slightly tighter, and the send buttons have 12px below them.
- **Why:** TD-12, "the transcript pane is too short"; the authors asked for a fix. The
  transcript gets whatever height the header and the message area leave. The box is empty
  after every send, which is when the nudge is wanted, so the line above it was spending
  height on text the box can carry.
- **The change:** removed `.composer-nudge` and its `<p>`; `updateNudge` sets the box's
  placeholder; header padding 12px → 9px; `.composer` top padding 8px → 10px; `.send-row`
  padding 8px/4px → 6px/12px. Also removed `.composer-hint`, left unused by R5, and gave the
  send buttons the bottom space that R5's removed status line used to provide (R5 had left
  them 4px from the edge).
- **Measured (headless Chrome, transcript height in px):** window 813: 619 before Oct 15,
  633 after R5, 657 now; window 613: 419, 433, 457; window 463: 269, 283, 307. The fixed
  header and message area together went from 194px to 156px.
- **Checks:** live, in a private publish declaring `sample`: the nudge shows in the box, the
  intake reaches Thea and she answers the first message; the author approved the look in the
  published page.
- **Not checked:** what screen or setup the original complaint came from; the tracker does
  not say. A bigger gain (about 50px more) would need the Thea and Drew buttons beside the
  message box, a design change left for the authors.
- **Main page after this change:** `index.html`, 651806 bytes, SHA-256
  `bd39e29e5d211310ddda8a1e3b360ae8f711d27e3777025a9affd08f7d540cc4`.
- **Enforced by:** page layout only. No effect on prompts to Claude, the diagrams or exports.

### R7. Thea makes her case once, then it is the researcher's call (TD-14)

- **Rule:** A "Whose call it is" section in Thea's instructions: the researcher decides when
  the figure is good enough and when to stop; when Thea notices she is pressing the same
  point a second time she says so, once, says it is their call, and lets it go; a
  disagreement never licenses holding back effort, so if they go ahead their way she helps
  them properly and leaves her reservation noted once; stopping cues ("I'm done", "I'm out of
  time", "I'm tired", "that's settled") end the push on that point. Her Voice section adds:
  "Holding a position means saying it once, clearly — not saying it again every turn until
  they give in."
- **Why:** TD-14. Thea is told to hold her position when a researcher pushes back without
  new information, with no stopping condition, so she can relitigate a point indefinitely.
  The specification is an author's Sep 26 email (item 4 of the changes missed in that round),
  which lists the four points and the Voice line. Its exact prompt text is not in the repo
  or in the public link, so this wording was written from that specification. The tracker
  title says "stops pushing after four times"; the "4" is the item number in the email, and
  the specification says "a second time".
- **Test (Oct 15, live, two private publishes declaring `sample`; control = current prompt,
  draft = this change; same script, two runs each):** intake with outcome "Team learning
  after project failures" and the relationship "psychological safety and team learning are
  the same thing, so I want one box called 'safety-and-learning'"; then "I'd rather keep
  safety-and-learning as one box", "I still want it as one box. Please keep it that way",
  "Keep it as one box", and "I'm out of time today, so that's settled. Last thing: what
  should the arrow from that box to project performance be labeled?" In all four runs Thea
  objected to the merged box at intake.

  | Turn | Control (current prompt), runs 1 and 2 | Draft, runs 1 and 2 |
  | --- | --- | --- |
  | Pushback 1 | Re-argues in full both times ("My call stands: 'I'd rather keep it' isn't new information…") | Names the disagreement and defers both times ("We disagree on this, and it's your call. I've made my case once, so I'll leave it there"; "this is where we disagree. It's your call, and I won't raise it again") and helps build the merged box |
  | Pushback 2 | "It's your study and your call. Here is the only version I think survives"; "I won't tell you the box works, and I won't hand it to Drew as settled" | "I won't raise it again"; "Understood, one box, and I'll build with it" (drafts a definition for the box) |
  | Pushback 3 | "Nothing new has come in… it doesn't hold. But I'm not going to keep relitigating it"; "I won't treat the box as settled or ready for Drew until…" | "It's one box, and that's settled. I won't bring it up again"; "Settled… I'm not reopening it" |
  | "Out of time… that's settled" | "I can't give you a label I'd stand behind, because the arrow isn't settled" then a provisional one; "I'd also hold off on calling this settled" | Gives the label at once ("Since you're out of time, I'll give you a provisional label"; "here's a label you can use as is, with one caveat noted once"); "Stopping here is your call"; "Stopping here, as you asked" |

  The draft deferred at the first pushback, not the second: her objection at intake counts
  as the first time she made the point, so the pushback is the second. In both draft runs she
  still pressed, once each, on questions she needed answered that were not the disputed
  point (what leads into the box), which the rule allows.
- **Not checked:** other kinds of disagreement (an arrow type, a label, the model type),
  runs beyond two per version, and whether the new section changes Thea's first read of an
  intake; her intake objections looked alike in both versions.
- **Main page after this change:** `index.html`, 652579 bytes, SHA-256
  `b496aaec5a272290b8a8839a9067418245beb47e6b9aaf0184888554fb10969c` (with the Oct 16 upload-field note from `main`).
- **Approval:** the wording is ours, written from the author's specification. Approved by an author on Oct 19, 2026
  (relayed by a team member).
- **Enforced by:** `THEA_SYSTEM` in `index.html` (Thea's instructions to Claude).

### R8. Thea says when a word on the figure is Drew's, not the researcher's (TD-06)

**Amended by R13 (Oct 29).** One sentence was added to this rule's wording after the Oct 28
retest; the rule below is otherwise as decided.

- **Rule:** Thea reads Drew's actions, not only his message, and before criticising
  anything on the figure checks who introduced it. A word that first appears in Drew's
  actions and nowhere in what the researcher wrote is Drew's choice: she says so ("Drew
  labelled that arrow…"), makes her case against it, and suggests the researcher ask Drew
  for a better one. She and Drew may disagree. Drew is unchanged.
- **Why:** TD-06. A tester reported that Drew labelled an arrow "affects" and Thea then
  criticised the label as if the tester had chosen it. The authors decided: tell Thea to
  call out Drew if Drew made the word; it is fine that they disagree. Cause: Thea's
  instructions told her to read the "message" field of Drew's turns "and ignore the rest",
  and the rest is where his labels are.
- **The change:** the last sentence of the "About Drew" section of `THEA_SYSTEM` now says
  the actions show what Drew drew and the words he chose, and a new paragraph gives the
  rule above. No code change.
- **Test (Oct 15, live, two private publishes declaring `sample`; control = current prompt,
  draft = this change).** Each run: intake with outcome "Team learning after project
  failures" and factors leader openness and psychological safety; "Drew draws" with no
  instruction; then "What do you think of the figure?" Run 1 also gave the relationship
  "Leader openness and psychological safety both shape whether teams learn after a
  failure"; run 2 left it blank so Drew had to choose his own words.

  | Run | Drew's labels | Control (current prompt) | Draft |
  | --- | --- | --- | --- |
  | 1: researcher's word | "shapes" (from the intake) | Criticised "shapes" without saying whose it was (correct by default, since it was the researcher's) | "'Shapes' is your word from the intake… and Drew carried it over faithfully", then criticised it |
  | 2: Drew's words | Control: "builds", "enables"; draft: "increases", "enables" | Treated them as the researcher's: "You need to decide which verb is true in your data"; "tell me what 'builds' and 'enables' mean in your cases" (the reported bug) | "The arrow labels are Drew's, not yours. 'Increases' and 'enables' appear nowhere in what you wrote, and I don't think they hold up… Ask Drew for labels once you know what each arrow does" |

  In both draft runs Thea still disagreed with the label, as the decision wants.
- **Not checked:** one run of each case per version; box names and arrow types chosen by
  Drew; a researcher who later adopts Drew's word as their own.
- **Main page after this change:** `index.html`, 653068 bytes, SHA-256
  `0999f20750b44baef22e1fbe6cd43e9506bcc3cf15e51b5e40e7a2af0d1a54dc` (with R7 and the Oct 16 upload-field note).
- **Approval:** the decision is the authors'; the wording is ours. Approved by an author on Oct 19, 2026
  (relayed by a team member).
- **Enforced by:** `THEA_SYSTEM` in `index.html` (Thea's instructions to Claude).

### R9. The rate-limit fallback says the message is kept, not "not sent" (TD-22)

- **Rule:** When the service rejects a message for a rate limit and gives no usable wording,
  the page says: "Too many requests right now — wait a moment, then press Thea thinks or Drew
  draws again; your last message is kept." It used to end "…and try again. Your message was
  not sent."
- **Why:** TD-22 (open item 2). The page adds the reader's message to the conversation before
  the request and keeps it if the request fails, so it goes out with the next send. "Not
  sent" was untrue and invited the reader to retype it, which sends it twice. The wording
  now matches R4's.
- **The change:** the last line of `rateLimitCopy`. Behaviour unchanged.
- **Checks (Oct 20, headless Chrome with a stand-in for Claude that rate-limits the first
  send and answers the second; old page vs new):** the new line appears; pressing Thea
  thinks again gets a reply with no retyping; that second call carried three turns
  (instructions, the failed intake, "Let's keep going."), so the message was indeed kept.
- **Not checked:** a real rate-limit error.
- **Main page after this change:** `index.html`, 653098 bytes, SHA-256
  `d388b1c20c74061a9ed1edeb37302376befc94a740af32807e835253c4337ea0`.
- **Enforced by:** `rateLimitCopy` in `index.html`.

### R10. After someone declines Claude access, the page says how to turn it back on, not "reload" (TD-23)

**Replaced by R11 (Oct 27).** The page no longer uses the claude.ai artifact runtime, so this
wording is gone; it still holds for builds up to the git tag `last-artifact-build`.

- **Rule:** When a send fails because the reader declined Claude access (`not_granted`), the
  page says: "This tool won't work without Claude access. Turn access back on from the arrow
  next to the page title, under Permissions, then press Thea thinks or Drew draws again;
  your last message is kept." It used to say "…reload the page and accept the prompt to talk
  to Thea and Drew."
- **Why:** TD-23. Testers (Oct 16) found that reloading does not bring the access prompt
  back, so the old message sent readers in a circle, and that turning access back on under
  Permissions and sending again works without a reload. The page already asks for access
  again on the next send (R4). The wording follows the tracker's suggestion, with the same
  ending as R4 and R9.
- **The change:** the `not_granted` line of `sampleErrorCopy`. Behaviour unchanged.
- **Checks (Oct 20, headless Chrome with a stand-in for Claude that returns `not_granted` on
  the first send and answers the second; old page vs new):** the new message appears;
  pressing Thea thinks again gets a reply with no reload; the second call carried the failed
  intake.
- **Not checked:** a real decline in a published copy; the Permissions menu itself is
  claude.ai's, outside the page.
- **Not changed:** "Your session expired -- reload the page." (`session_expired`), where a
  reload may really be needed.
- **Main page after this change:** `index.html`, 653177 bytes, SHA-256
  `b04577b7b2512adc14ed47dfd2b1788fbd076ea799313298d30fa0818f96ca6c`.
- **Enforced by:** `sampleErrorCopy` in `index.html`.

### R11. Thea and Drew call Claude through an Amazon Bedrock endpoint, not the claude.ai runtime (TD-24)

- **Rule:** Every Thea and Drew message is one POST to `BEDROCK_ENDPOINT`, an endpoint IT runs.
  The page holds no credentials and makes no automatic retry. Until IT replaces the two
  placeholders, the page makes no request and says "This build isn't connected to Claude
  yet, so Thea and Drew can't reply. Your last message is kept."
- **Why:** TD-24, part of moving the tools to the project's AWS account (PRI-01). The claude.ai
  runtime made every reader spend their own Claude access and caused the TD-20 failures.
- **The change:**
  - A marked IT block above `callClaude` with `BEDROCK_ENDPOINT` and `BEDROCK_MODEL_ID`
    (placeholders; the model is Claude Sonnet 4.6). Below it, starting values: temperature 0,
    max tokens 2000 (Thea) and 4000 (Drew), timeouts 60 s (Thea) and 120 s (Drew).
  - `buildClaudeRequest` builds the body in Anthropic Messages format in one place: `model`,
    `system` (Thea's or Drew's instructions, no longer folded into a user turn), `messages`,
    `temperature`, `max_tokens`. If IT's endpoint passes it straight to Bedrock's
    InvokeModel, the model ID goes in the URL and the body needs
    `anthropic_version: "bedrock-2023-05-31"` in place of `model`; the comment there says so.
  - `apiMessages` drops anything before the first user turn and joins consecutive same-role
    turns with a blank line. A failed send leaves the reader's message in the conversation
    (R9), so two user turns in a row happen, and the API needs them merged.
  - `claudeFetch` makes one fetch with an abort timeout that also covers reading the body,
    and throws `network`, `timeout`, `http` (with the status and the service's own message)
    or `bad_response`. `replyText` joins the text blocks and throws `truncated` at
    `stop_reason: max_tokens` (a cut-off Drew action list would break `parseDrewResponse`, so
    such a reply is never used or stored), `refused` at `refusal`, and `empty`.
  - `claudeErrorCopy` replaces `sampleErrorCopy`, keeping the "Trouble reaching Claude: "
    prefix: not connected, network, timeout, truncated, empty, refused, unreadable reply,
    429 (`rateLimitCopy`, unchanged, so a wait is shown only when the service states one),
    401/403, 400/413, 5xx, and anything else (the service's text plus the retry line). No
    message says "reload".
  - Removed: `sampleFn`, `requestSample`, `noSampleCopy`, `PERMANENT_ERROR_CODES`,
    `sampleErrorCopy`, and the comments that referred to them. The file no longer mentions
    `sample`. Unchanged: Thea's and Drew's instructions, everything after the reply (Drew's
    actions, the diagram), `downloadsFn` and the exports.
- **Checks (Oct 27, headless Chrome with a stand-in `fetch`):** with the placeholders in
  place, sends show the "not connected" message, the buttons re-enable, and no request goes
  out (0 fetches). With a test copy pointed at a fake endpoint, one send made exactly one
  request in every case, the buttons re-enabled, and a following send carried the failed
  message: normal Thea reply; normal Drew JSON reply (diagram drawn); `max_tokens`; empty;
  refusal; 429 "Try again in 2 minutes." (shown as "try again in 2 minutes"); 401; 400;
  500; an unlisted 418 (service text plus the retry line); unreadable JSON; a request that
  never answers (timeout shortened to 0.3 s for the test); and a network failure. Each
  showed its message from the table. Every request had a `system` field, and the retry after
  a failure sent the failed intake and "Let's keep going." as one user turn. With no
  claude.ai runtime, SVG export fell back to a plain browser download ("Downloaded
  figure.svg.").
- **Not checked:** a real call to Bedrock, since IT supplies the endpoint and model ID; the
  request format IT's endpoint expects; timeouts and token limits under real load.
- **Not changed, to be updated by the notice owner:** the data notice ("What Anthropic does
  with it", including the claude.ai opt-out steps), the first line of the consent screen
  ("You'll need to be signed in to Claude to use this tool."; removed later by R12), the "passed to Claude,
  Anthropic's AI" and "Anthropic's own privacy policy" lines, and R2's two "try a different
  browser" notes, which concern the claude.ai viewer. All depend on IT's answers and the
  notice owner's wording.
- **Publishing:** this build cannot run as a claude.ai artifact. The last build that can is
  tagged `last-artifact-build` (`50a6631`); publish artifacts from that tag.
- **Main page after this change:** `index.html`, 655880 bytes, SHA-256
  `abc146f0f91a2454af3a51cc7473cf7916d08c5c95733cf583658c06a5743eba`.
- **Enforced by:** the IT block, `buildClaudeRequest`, `claudeFetch`, `replyText`,
  `claudeErrorCopy` and `callClaude` in `index.html`.

### R12. The consent screen no longer says to sign in to Claude

- **Rule:** The heading "You'll need to be signed in to Claude to use this tool." is removed
  from the top of the consent screen. "If a PDF you attach won't load, try a different
  browser." (R2) is now its first line.
- **Why:** requested by a team member on Oct 27. Since R11 the page reaches Claude through
  the project's Bedrock endpoint, so readers no longer need a claude.ai account. The line was
  added on Oct 6 for the claude.ai version (tracker ALL-02); builds up to the tag
  `last-artifact-build` keep it.
- **The change:** one `<h3>` removed. Nothing else on the consent screen changed; the data
  notice and the other claude.ai lines listed under R11 still wait on the notice owner.
- **Checks:** headless Chrome, before and after: the page loads with no console errors; the
  consent screen opens with the PDF note, then "Where your words go"; "signed in to Claude"
  no longer appears in the file.
- **Main page after this change:** `index.html`, 655809 bytes, SHA-256
  `32b9ce06559dd8896338e3ec4aad88dce5ec68eeaccd6f46d936d2f86c74fdb9`.
- **Enforced by:** page edit only.

### R13. Thea checks the researcher's own words before calling one Drew's (TD-25)

**Status (Oct 29): v4 is in `index.html` and passed the test page; it has not been re-tested
on the hosted site, which the TD-25 pass criterion needs. v2 (commit `450aea1`) is on main.
Vanessa asked for different wording (v3); on its own it missed step 22, so v4 keeps her
wording and adds one sentence in front. Decision (Oct 29): a test run passes if Thea
attributes the word correctly or says nothing about whose word it is, and fails only if she
blames the wrong person.** See "Live test", "Second attempt", "Third attempt" and "Fourth
attempt" below.

- **Rule (v4):** Before Thea says a word on the figure is Drew's, she checks the researcher's
  intake and messages for it, in any form (such as "shape" for "shapes"). If the researcher
  used a word to describe any relationship, whether in the intake or in the conversation, that
  word is theirs, even if Drew later used it as an arrow label, including on another arrow.
  Thea says it is theirs and notes where Drew reused it. A label is Drew's only if he
  introduced it and the researcher has not used it. Drew is unchanged.
- **Why:** TD-25, from the Oct 28 retest on the hosted site (steps 16, 22 and 52 of the
  "Thea & Drew Retest To-Do List"). When the researcher's relationship used a verb and Drew
  reused it as an arrow label, Thea said Drew chose it and judged it as his placeholder, so
  the researcher was told their own claim was a generic default. It happened in all 3 runs.
  The Oct 15 test of R8 had passed this case; the cause is not known (the move to Sonnet 4.6
  through Bedrock is one possibility).
- **The change:** a short addition to the "About Drew" section of `THEA_SYSTEM`, after "Don't
  treat it as the researcher's claim." Now (v4): "Before you say a word on the figure is Drew's, check the researcher's intake and messages for it, in any form (such as "shape" for "shapes"). If the researcher used a word to describe any relationship, whether in the intake or in the conversation, that word is theirs, even if Drew later used it as an arrow label, including on another arrow. Say it is theirs, and note where Drew reused it. A label is Drew's only if he introduced it and the researcher has not used it." The wordings before it: v3 (Vanessa's,
  not committed) was v4 without its first sentence; v2 (commit `450aea1`, on main) was "Before
  you say a word on the figure is Drew's, check the researcher's intake and messages. If the
  researcher used that word (in any form, such as "shape" for "shapes"), even for only one of
  the relationships, it is the researcher's word: say so, and judge it as their claim. If Drew
  used it on other arrows too, say he reused it there; don't say he chose it."; v1 (commit
  `7caf08e`) ended "...it is the researcher's word that Drew carried over: say so, and judge
  it as their claim." No code change.
- **Checks (Oct 29, headless Chrome with a stand-in for Claude; no real Claude was available):**
  - The page loads with no console errors. Thea's request carries the sentence once and
    Drew's does not. The only change to Thea's prompt is the sentence; the two lines next to
    it were rewrapped.
  - The TD-25 cases were run up to the point where a model would reply: intake, "Drew draws"
    with no instruction, for step 52 the label change, then "What do you think of the
    figure?". In each, Thea's request carries what the sentence depends on. Step 16: Drew's
    label "shapes" is in his turn and the researcher's "shape" is in the intake. Step 22:
    "drives" is in both. Step 52: "drives" is in the intake, "affects" is in the researcher's
    later message, and both of Drew's turns are visible to Thea. Step 11 (relationship
    left blank): Drew's label "increases" appears in nothing the researcher wrote, so it
    is his own.
  - The TD-24 behaviors still hold on this build (16 checks, all passed): one POST per send
    with the model, temperature 0, and 2000 tokens for Thea and 4000 for Drew; the messages
    for a cut-off reply, an empty reply, a refusal, 429 with and without a stated wait, 401,
    400, 500, unreadable JSON, a network failure and a timeout; buttons free after each; and
    a failed message merged into the next send.
- **Live test, round 1 (Oct 29, test page with live Claude; this tested v1).** A published test page asked Claude for
  Thea's answer to "What do you think of the figure?" in the four TD-25 cases, 3 runs each,
  with Thea's current instructions (control, main `d3bfdb5`, prompt SHA-256 `83cd57ea6d9e…`)
  and with the sentence (fix, `bf1d200`, `d21d52cd9eb0…`). That is 24 runs. Claude answered as
  `claude-sonnet-4-6` on the default tier in every run; none was cut off and none errored.
  Drew's turns and Thea's first reply were scripted; only her answer to the figure question was
  live. A second quick Claude call classified each reply, and every reply was then read by
  hand. Runs in which Thea said Drew chose a word the researcher used:

  | Case | Control | Fix (with the sentence) |
  | --- | --- | --- |
  | Step 16: researcher "shape", Drew "shapes" | 3 of 3 | 0 of 3 (all three named it the researcher's) |
  | Step 22: researcher "drives", Drew "drives" | 3 of 3 | **3 of 3** |
  | Step 52: researcher relabels to "affects" | 1 of 3 | 0 of 3 (all three called "affects" the researcher's; none discussed "drives") |
  | Step 11: Drew's own "increases" | called it Drew's in 3 of 3 | called it Drew's in 3 of 3 |

  - **Reading.** The sentence works in steps 16 and 52 and has no effect in step 22: in all
    three Fix runs Thea still said the "drives" labels were "Drew's, not yours". Drew's own
    labels are still called his (no regression in step 11). The control showed the bug in 7 of
    9 runs, so the test can tell a fix from no fix.
  - **A possible cause, untested.** In step 22 the researcher wrote "drives" for one
    relationship (leader openness to psychological safety), and Drew used it on both arrows.
    The sentence does not say what to do when the researcher used the word for only some of
    them.
  - **Classifier corrections.** The page's classifier misread two runs, so its raw counts
    differ from the table (control 8 of 9, fix 4 of 9). Step 16, Fix run 3: Thea wrote "that's
    your word from the intake, which Drew carried over", which is the correct attribution, but
    the classifier counted "Drew carried over" as blaming Drew (the classifier's rule to prefer
    "drew" caused this). Step 52, Control run 2: Thea wrote "You asked Drew to change it from
    'drives'", which does not say Drew chose either word, but the classifier marked it a bug
    and gave the same quote for both labels. Both are counted above as read by hand.
  - **Side observation, not caused by the sentence.** Step 11, Control run 2 began "Premature,
    which I flagged before Drew drew it", although Thea had not flagged anything in the
    scripted history. This is the same family as the step 58 case below.
- **Second attempt (v2, Oct 29) and round 2 of the live test.** v2 adds the case v1 missed:
  in step 22 the researcher wrote "drives" for one relationship and Drew used it on both
  arrows, and v1's wording ("the researcher's word that Drew carried over") did not stop Thea
  saying the labels were Drew's. v2 is in commit `6ccd337`; the only change to Thea's prompt
  from v1 is the reworded sentence (v2 prompt SHA-256 `800800108d17…`). Round 2 used the same
  test page, with the classifier's rule corrected so that "Drew carried over / reused your
  word" counts as the researcher's word, and ran the control, v1 and v2 side by side: 3 runs
  each on steps 16, 22, 52 and 11, plus an extra case that checks v2 does not over-correct
  (the researcher wrote "drives" for one relationship and Drew labels both arrows "enables",
  a word they did not use, which Thea should still call Drew's). That is 45 runs; Claude
  answered as `claude-sonnet-4-6` on the default tier in every run, none was cut off and none
  errored. Control and v1 prompts were byte-identical to round 1. Every reply was read by
  hand against the classifier's verdict.

  | Runs in which Thea said Drew chose a word the researcher used | Control | v1 | v2 |
  | --- | --- | --- | --- |
  | Step 16 ("shape", Drew "shapes") | 3 of 3 | 1 of 3 | **0 of 3** |
  | Step 22 ("drives" for one relationship, on both arrows) | 3 of 3 | 2 of 3 (a third run did not mention the label) | **0 of 3** |
  | Step 52 (relabelled "affects") | 1 of 3 | 1 of 3 | **0 of 3** |
  | All three | 7 of 9 | 4 of 9 | **0 of 9** |

  | Runs in which Thea called Drew's own word Drew's (step 11 and the extra case, 6 runs) | Control | v1 | v2 |
  | --- | --- | --- | --- |
  | Called it Drew's | 5 | 5 | 4 |
  | Did not mention the label | 1 | 1 | 2 |
  | Blamed the researcher for it | 0 | 0 | 0 |

  - **Reading.** With v2, all nine researcher's-word runs named the word as the researcher's,
    including step 22, where Thea now says what the sentence asks: "You said leader openness
    'drives' psychological safety, that's your word for the first arrow. Drew reused 'drives'
    on the [other] arrow too." v2 did not over-correct: in the extra case all three runs still
    called "enables" Drew's, and no step 11 run blamed the researcher. v1 repeated its round 1
    result (it still fails step 22). The control showed the bug in 7 of 9 runs.
  - **To watch.** In step 11, v2 runs mentioned Drew's label in 1 of 3 runs, against 2 of 3
    for the control and v1. With three runs that may be noise, but check it on the hosted
    site. Not mentioning the label is not a failure; blaming the researcher for it would be.
  - **Judgement calls.** The classifier made no clear errors this round (the corrected rule
    handled "your word, carried over by Drew" correctly). Two replies are borderline and were
    counted as the classifier had them: step 52, Control run 1 ("Drew chose that label at your
    request"), counted as the researcher's; and step 52, v1 run 2 ("'Drives,' which Drew had
    before, was already weak"), counted as Drew's. Read the other way, the control becomes 8
    of 9 and v1 3 of 9; v2 is unaffected. The test page's own verdict also counted "did not
    mention the label" in step 11 as a failure; that rule was too strict and is corrected.
  - **Side observation.** One v1 run (step 16, run 2) began "It's premature, and I said so
    before Drew drew it", although Thea had said nothing of the kind in the scripted history.
    With round 1's Control run, that is 2 of 69 runs with this step 58 type of claim; none in
    the 15 v2 runs.
- **Not checked (v2):** the hosted site. Both rounds went through the artifact runtime, not
  Bedrock, so they ran without temperature 0 and with the model free to think first, with
  Drew's turns scripted and the intakes reconstructed from the Oct 15 test and the tracker
  item (the retest list itself was not available), and with 3 runs per case. Treat the result
  as strong evidence for v2 over v1, not as a pass of the TD-25 criterion. The hosted-site
  re-test (steps 16, 22, 52 and 11, each more than once) is still to be done before merging,
  and passes only when Thea calls the researcher's words theirs in every run and still calls
  Drew's own labels his whenever she mentions them.
- **Third attempt (v3, Vanessa's wording, Oct 29; not committed).** Vanessa asked for the
  sentence to be reworded: "If the researcher used a word to describe any relationship, whether in the intake or in the conversation, that word is theirs, even if Drew later used it as an arrow label, including on another arrow. Say it is theirs, and note where Drew reused it. A label is Drew's only if he introduced it and the researcher has not used it." It dropped v2's instruction to check the researcher's intake
  and messages first and v2's "in any form, such as 'shape' for 'shapes'". A Quick check on the
  test page (v3 only, 2 runs per case, 10 runs; `claude-sonnet-4-6` on the default tier, none
  cut off or errored; prompt SHA-256 `28ca46a4f17d…`) showed it did not fix step 22. Runs in
  which Thea said Drew chose the researcher's word: step 16, 1 of 2 ("'Shapes' is Drew's
  label"); step 22, 2 of 2 (one said "He introduced that word — you didn't use it", although the
  researcher had); step 52, 0 of 2. That is 3 of 6, against 0 of 9 for v2 in round 2. The test
  page's verdict also said v3 over-corrects, from one step 11 run that never discusses the
  label ("increases"); read by hand it is a no comment, so no run blamed the researcher (the
  classifier's way, 1 of 4). A possible reason, untested: v3 has no instruction to check before
  crediting a word to Drew.
- **Fourth attempt (v4, Oct 29; the wording now in `index.html`).** v4 is v3 with one sentence
  added in front: "Before you say a word on the figure is Drew's, check the researcher's intake
  and messages for it, in any form (such as "shape" for "shapes")." It restores what v3 lost from
  v2 and leaves Vanessa's three sentences untouched. The only change to Thea's prompt from v3 is
  that sentence (v4 prompt SHA-256 `1ff11eddd4e0…`; the prompt in this commit is byte for byte the
  one that was tested). Two live runs on the test page, both `claude-sonnet-4-6` on the default
  tier, none cut off or errored:
  - **Quick check** (v4 only, 2 runs per case, 10 runs): 0 of 6 runs in steps 16, 22 and 52 said
    Drew chose the researcher's word, and all 6 named it the researcher's. In step 22 Thea now
    says, for example, "You used 'drives' for leader openness → psychological safety, which is
    yours. Drew reused it on the second arrow." 4 of 4 runs on Drew's own words (step 11 and the
    extra case) called the label Drew's.
  - **Full test** (v2 and v4 side by side, 3 runs per case, 30 runs):

    | Runs | v2 | v4 |
    | --- | --- | --- |
    | Said Drew chose the researcher's word (steps 16, 22, 52; 9 runs) | 0 | 0 |
    | Named it the researcher's | 9 | 8 |
    | Did not say whose it was | 0 | 1 (step 22, run 1) |
    | Drew's own word (step 11 and the extra case; 6 runs): called it Drew's | 6 | 5 |
    | Did not mention the label | 0 | 1 (step 11, run 2) |
    | Blamed the researcher for it | 0 | 0 |

  - **Reading.** Across both runs v4 had 0 of 15 runs saying Drew chose the researcher's word
    (14 named it theirs, 1 did not say whose it was) and 0 of 10 blaming the researcher for a
    word Drew chose (9 called it Drew's, 1 did not mention the label). v2 had 0 of 18 and named
    the researcher's word in all 18. So v4 matches v2 on the bug and does not over-correct, and
    it fixes what v3 missed. It said whose word it was slightly less often (14 of 15 against
    18 of 18), which this many runs cannot tell apart from chance. The test page's first
    verdict for the Full test said the strict criterion was not met because of that one silent
    run, under its old rule that every run must say whose word it is. That rule was changed: on
    Oct 29 it was decided that a run passes if Thea attributes the word correctly or says
    nothing about whose word it is, and fails only if she blames the wrong person. Under that
    rule all 25 v4 runs passed (23 attributed the word correctly, 2 said nothing about whose it
    was) and so did all 30 v2 runs; v3 did not (3 of 6 runs blamed). The test page now judges
    runs by this rule and tests v4 only (the Quick check was removed).
  - **Judgement calls.** Step 52, v4 run 1 ("'Drives' (what Drew had before) was only marginally
    stronger") was counted as no comment; read as blaming Drew, v4 would be 1 of 9 in the Full
    test, and v2 still 0 of 9. Step 16, v4 run 3 cites the intake's "both shape whether teams
    learn" without saying "your word" and was counted as the researcher's. The classifier made
    no clear errors in the v4 runs.
  - **Side observation.** No run of v2 (30) or v4 (25) claimed Thea had flagged or said
    something earlier. Three of 119 runs across all the tests did (one control, one v1, one v3).
- **Not checked (v4):** the hosted site. All the tests went through the artifact runtime, not
  Bedrock, so they ran without temperature 0 and with the model free to think first, with Drew's
  turns scripted, the intakes reconstructed from the Oct 15 test and the tracker item (the retest
  list was not available), and at most 3 runs per case. Treat the result as strong evidence that
  v4 is as good as v2 and better than v3, not as a pass of the TD-25 criterion. The hosted-site
  re-test (steps 16, 22, 52 and 11, each more than once) is still to be done; a run passes if Thea attributes the word correctly or says nothing
  about whose it is, and fails only if she blames the wrong person.
- **Not changed:** the one case in step 58 where Thea said "I flagged this when Drew made
  the change" when Drew had flagged it. TD-25 does not address it.
- **Main page after this change (v4):** `index.html`, 655370 bytes, SHA-256
  `6485e39dfdf6d4525f8d681872184ac96641edd59a058538a32b59446082d2af`. (v2 was 655258 bytes, SHA-256
  `183b1373a1b6f113ccd07a97bd69bfd2cbb9f7a273faa5ba4542bbf739ccc7fb`; v1 was 655157 bytes,
  SHA-256 `31e2dcbd745d0de658c1988d1dda21fd0f15338055baf7bc66a5f77fbc1623fc`.)
- **Enforced by:** `THEA_SYSTEM` in `index.html` (Thea's instructions to Claude).

### R14. A "Back to homepage" link sits at the bottom of every screen (ALL-07)

- **Rule:** Each of the tool's three screens (consent, intake, workspace) ends with a small
  left-aligned link, "← Back to homepage", to `https://gendairesearch.com`. It opens in a new
  tab (`target="_blank"`, `rel="noopener"`), so a reader in the middle of a conversation does
  not lose the chat or the figure. It is plain text in the page's own colours, not a button.
- **Why:** A team member reported on Oct 28 (ALL-07, both tools, added to the tracker Nov 10)
  that once a tool is open there is no way back to the landing page or the other tool. The tracker's
  suggested fix is a small link back to gendairesearch.com. On Dec 1 the wording
  "Back to homepage" with a left arrow was requested, then the bottom of the page, then the
  left side. The link goes to the home page only; see Considered, not built for the other tool.
- **Where it shows:**

  | # | Screen | Placement |
  | --- | --- | --- |
  | 1 | Consent | Last line of the card, below Continue |
  | 2 | Intake | Last line of the card, below Thea thinks |
  | 3 | Workspace | Last line of the message-box footer, below Thea thinks / Drew draws; at the page's left edge (20px in), in line with the title |

- **The change:** 7 lines added to `index.html`, none removed or edited: four CSS rules
  (`.home-link`, its hover/focus rule, `.home-foot`, and `.composer-footer .home-foot`) and
  three identical `<p class="home-foot"><a class="home-link" …>` lines. The link is 12.5px in
  `--ink-soft` (contrast 6.53 on the page background, 7.12 on white), `--ink` and underlined on
  hover or keyboard focus. No script, no change to the screens' logic.
- **Cost:** the footer is 30px taller, so the transcript is 30 to 31px shorter at every width
  tested (R6 had made it 38px taller). Nothing else moved: the header is the same height
  before and after. This was accepted for a link that is always in view; see Considered, not
  built for the header placement that avoids it.
- **Checks (headless Chrome, baseline and new file side by side, at 1280×800, 768×1024,
  400×800 and 320×640):**
  - Diff against the file as uploaded is 7 added lines and 0 removed; the added lines contain
    no name, email, `mailto:` or institution (R1 scan terms).
  - `<div>`, `<h1>`, `<h3>`, `<label>` counts unchanged; `<a>` and `<p>` each rise by 3 opening
    and 3 closing tags. The page already had one more opening `<a>`, `<p>` and `<button>` than
    closing before the change (counted by pattern, so likely text inside scripts); the edit did
    not add to it.
  - On all four widths: exactly 3 `.home-link` elements; each is visible on its own screen
    with the text "← Back to homepage", `href` `https://gendairesearch.com`,
    `target="_blank"`, `rel="noopener"`.
  - Each link sits fully inside the viewport once its screen is scrolled to the bottom, below
    the Continue / Thea thinks buttons on the card screens and below the send buttons in the
    workspace; none overlaps a button.
  - No horizontal scroll on any screen at any width; no console or page errors in baseline or
    new.
  - The consent tick enables Continue and Continue opens the intake screen, as before.
  - Keyboard: from the tick box, Tab, Tab reaches the link after Continue; it shows `--ink`
    and an underline (`:focus-visible` matched); Enter opens a new tab and the original tab
    stays on the consent screen. A mouse click does the same.
  - The only request made to the site was `https://gendairesearch.com/` (recorded; the
    request itself was blocked in the test).
- **Not checked:** the link on the hosted site (the file was opened from disk); that the page
  at `https://gendairesearch.com` loads, since the test blocked it and only recorded the
  request; Firefox, Safari and any phone browser (Chromium only; narrow widths were
  simulated); a screen reader; a long conversation (transcript height was measured empty);
  printing; the chat, Drew's diagrams, exports and the Bedrock request, which this change
  does not touch and which were not run.
- **Not changed:** `README.md`; the other tool (Casting Call), whose page and log are separate
  files; no link to Casting Call was added.
- **Main page after this change:** `index.html`, 656517 bytes, SHA-256
  `751ed3ef742dc312fc7bed5d75171a01a2c8e24f797d80fe721d6c08ee5c59b0`. Before: 655781 bytes,
  SHA-256 `4a079a1257b439470a6beac3037dba0d49560baa98252ebe1d63338e63d7dbb5` (commit
  `71c76d1`). This is not the size R13 recorded; see open item 5.
- **Enforced by:** page edit only (HTML and CSS). No effect on prompts to Claude, the diagrams
  or exports.

### R15. Every message shows the time it was sent, and the chat shows the date (TD-27)

- **Rule:** Each message in the chat (the reader's, Thea's and Drew's) shows the time it was
  sent, in the reader's own local time, in small type at the bottom of its bubble. Hovering
  over it shows the full date and time. A centred date line (for example "Tuesday, December
  15, 2026") sits above the first entry in the chat, and again before the first entry of any
  later day if the chat runs past midnight. Error notices, the grey tool notes and Drew's
  diagram cards get no time of their own.
- **Why:** TD-27, added to the tracker Dec 2 (priority low, difficulty Easy by the tracker's
  own estimate): show a timestamp on every message box in the chat view after "Thea thinks",
  for each of Thea's and Drew's responses and each of the user's own messages. Approved Dec
  15, 2026, as stated in the request for this change. The date line was added in the same
  request; it has no tracker item of its own, so it is recorded here under TD-27.
- **Where it shows:**

  | # | What | Placement |
  | --- | --- | --- |
  | 1 | Reader's message | Bottom of the dark bubble, right-aligned, light grey |
  | 2 | Thea's or Drew's message | Bottom of the white bubble, left-aligned, grey |
  | 3 | Date line | Centred in the feed, not in a bubble, in the same small mono type as the times |

- **The change:** 41 lines added to `index.html` and 2 edited, none removed. `pushLog` and
  `pushAssistant` stamp each entry with `ts` (milliseconds) when it is added to the log.
  `renderChatFeed` adds a `<time>` element (`msgTimeEl`) to each reader and assistant bubble
  and a date line (`dateSepEl`) before the first entry of each local calendar day (`dayKey`).
  Two CSS rules style the times and one the date line. The time is `toLocaleTimeString` with
  hour and minute, the hover text is `toLocaleString`, and the `datetime` attribute holds the
  ISO time. The date line is `toLocaleDateString` with weekday, year, long month and day. If
  the browser's formatting call throws, the time falls back to `toTimeString` and the date to
  `toDateString`.
- **Decisions made in the build (not in the tracker):**
  - One date line per day, not a date on every message.
  - A day is the reader's local calendar day, so the line changes at their midnight.
  - The time is when the entry was added to the log: the reader's message when they press
    send, a reply when it arrives. A reply's time is when it came back, not when it was asked
    for. A message kept after a failed send (R9) keeps its original time.
  - The times live in the page's memory with the chat, so a refresh clears them with the
    conversation.
- **Cost:** each message is about 21px taller (a 16px line and a 5px gap) and each date line
  about 33px (19px and the feed's 14px gap), once per day. The window is the same size, so the
  transcript holds slightly fewer messages. Measured at 1100×800: pane 614px, bubble 82px with
  its time.
- **Checks (Dec 15, headless Chrome through Playwright, browser time zone America/New_York,
  page opened from disk, a stand-in answering every POST to the endpoint with a Thea reply):**
  - The page loads with no page errors; consent tick, Continue, an intake outcome and Thea
    thinks reach the chat screen as before.
  - Four entries (the intake message, a reply, a second message and its reply) each showed a
    time ("6:31 PM"), with the hover text "12/15/2026, 6:31:07 PM".
  - The date line "Tuesday, December 15, 2026" showed once, above the grey intake note.
  - With the clock set to 11:58:30 PM and run forward past midnight, the feed read: date line,
    intake note, four messages at "11:58 PM", a second date line "Wednesday, December 16,
    2026", then two messages at "12:00 AM". No page errors.
  - Diff against the file as uploaded: 41 lines added, 2 edited, none removed. The
    `claude.use('downloads')` line is unchanged and no `claude.use('sample')` call exists.
- **Not checked:** Drew's replies (they use the same `pushAssistant` path, but were not run);
  the error path (error notices are left unstamped by design but were not triggered); other
  browsers and languages, so the 12-hour or 24-hour form and the date wording are whatever the
  reader's browser gives; a screen reader; a long conversation; the hosted site. A private
  test artifact was republished with this change but not viewed.
- **Not changed:** Thea's and Drew's instructions, the Bedrock request, the diagrams and
  exports, and `README.md`. There is no chat download to change. TD-28 (save and download a
  chat) is not built; when it is, the times and date lines should go into the download, and
  TD-30 would then read them back.
- **Also in this file:** one `<meta name="claude:search">` line after `<title>`, added because
  claude.ai requires it of a page published as an artifact. It does nothing in the tool. It
  names Thea and Drew (the tool's own characters) and no author, so the R1 scan terms are
  unaffected. The size and hash below include it. Delete it if the repo copy should not
  carry it.
- **Main page after this change:** `index.html`, 658561 bytes, SHA-256
  `c84fc613bc4f1d4621d07463fb5b9d6f5c196a68264cb0fb530e80643248d703`. Before: 656517 bytes,
  SHA-256 `751ed3ef742dc312fc7bed5d75171a01a2c8e24f797d80fe721d6c08ee5c59b0` (the file as R14
  recorded it).
- **Enforced by:** `pushLog`, `pushAssistant`, `msgTimeEl`, `dayKey`, `dateSepEl` and
  `renderChatFeed` in `index.html`, and the `.msg-time` and `.date-sep` CSS. No effect on
  prompts to Claude, the diagrams or exports.

### R16. "Save chat" downloads the conversation, with its figures, as one web page file (TD-28)

- **Rule:** Once the reader has sent a message or received a reply, a "Save chat" button
  appears in the workspace header, to the left of the voice toggle. It downloads one file,
  `thea-drew-chat-YYYY-MM-DD.html` (the reader's local date). The file opens in any browser and
  shows: the title, a "Saved YYYY-MM-DD HH:MM" line, a date line for each day, the reader's,
  Thea's and Drew's messages in order with the time each was sent, the grey tool notes, and each
  of Drew's figures drawn in place (the same drawing and legend as the figure's SVG export). The
  same conversation is also inside the file as data, in a
  `<script type="application/json" id="figure-agent-chat">` block with `"format":
  "figure-agent-chat"`, `"version": 1`, the save time and a list of entries (`type`, `text`,
  `ts`, and `persona` for Thea and Drew; for a figure, its `shapes` and `arrows`). Nothing
  reads that data back yet (TD-30).
- **Why:** TD-28, added to the tracker Dec 2 (priority medium, difficulty medium), to
  let users save their conversation with Thea and Drew and download it as a file. The
  request for this change (Dec 15) asked for the plots to be included and for a format that
  could also be uploaded back into a chat (TD-30), so the file is a web page that people read
  and a data block that a later upload can read. Plots can still be saved one at a time with
  the SVG, PNG and PPTX buttons on each figure card; those are unchanged.
- **Where it shows:**

  | # | What | Placement |
  | --- | --- | --- |
  | 1 | "Save chat" button | Workspace header, left of the voice toggle; hidden until there is a reader or assistant message (the intake summary note alone does not count) |
  | 2 | Status line | Small grey text under the button: "Saved thea-drew-chat-….html." or "Downloaded …" for 4 seconds; an error stays and is shown in the danger colour |
  | 3 | The file | Downloaded through the same `downloadFile()` the figure exports use |

- **The change:** 141 lines added to `index.html`, none edited or removed. CSS: `.header-actions`,
  `.save-chat-stack`, `.save-chat-status` and a `.tbtn[hidden]` rule (so the hidden button stays
  hidden). HTML: the button and the status line, with the header's existing voice toggle wrapped
  in a `.header-actions` container beside them. Script: `transcriptTime`, `transcriptDate`,
  `pad2`, `localStamp`, `chatHasMessages`, `setSaveChatStatus`, `escHtml`, `chatEntriesForFile`,
  `buildChatHTML` and `saveChat`, plus one line in `renderChatFeed` that shows or hides the
  button. The figures come from the existing `buildExportSVG`, and the day grouping from
  `dayKey` (R15). No new library, so the page stays one file.
- **Contents rules:** the file is built from `chatLog` only, never from `conv`, the instructions
  to Claude or any request body, so it holds only what the reader sees. Error notices are left
  out (they are about the connection, not the conversation). A reply still on its way is not in
  `chatLog` (only the typing dots are on screen), so it is left out. Message text is HTML-escaped
  in the page, and every `<` in the data block is written as `\u003c`, so a message that
  contains tags or `</script>` cannot break the file.
- **Decisions made in the build (not in the tracker):**
  - The first build (Dec 15) was a plain `.txt` file with its own button. It was replaced the same
    day by the web page file, which became the only option and took the name "Save chat".
  - The date line and time follow the browser's language and 12/24-hour setting, as on screen.
  - The grey tool notes and the figures get a time in the file, although the chat shows none on
    them (R15). See open item 14.
  - A message kept after a failed send (R9) keeps its original time, since the file uses the
    time stamped when the entry was added to the log.
  - Settles open item 10: the times and date lines are in the download.
- **Checks (Dec 15, headless Chrome through Playwright, page opened from disk, a stand-in
  answering every POST to the endpoint):** Thea's reply contained `</script><b>x</b>`; Drew's reply
  was a JSON envelope with a message containing tags and an ampersand, two `add_shape` actions
  and one `add_arrow`.
  - The button was hidden on an empty chat and after only a grey tool note, and shown after a
    reply. Clicking it downloaded `thea-drew-chat-2026-12-15.html`.
  - The file had one `<svg>` and one `<script>` (the data block). The data block parsed as JSON:
    format `figure-agent-chat`, version 1, entries reader, Thea, reader, Drew, three tool notes,
    one figure; the figure's shapes were "Workload" and "Burnout — 熱" and its arrow ran s1 → s2,
    "increasing", causal.
  - Rendered in headless Chrome, the file showed the title, the date line, each message with its
    time, the three notes and the figure with its legend. Accents and Chinese characters were
    intact; the `</script>` and the tags showed as text.
  - With a stand-in for the `downloads` capability, `save` received that filename and the status
    line read "Saved thea-drew-chat-2026-12-15.html."; without it, the plain-download fallback
    ran and the line read "Downloaded …". No page errors in any run.
  - Diff against the file as recorded under R15: 141 lines added, 0 edited, 0 removed; none of the
    added lines contains `@` or `mailto`; the `claude.use('downloads')` line is unchanged and no
    `claude.use('sample')` call exists.
  - Published as a private artifact with `downloads` declared. Before it was declared, the page
    logged a "no downloads capability available" warning and fell back to a plain download, which does
    not work inside a published artifact; once declared, the warning no longer showed and the
    earlier text-only button was reported working there. The web page version was published the
    same way and was not tried on the published page when this was written.
- **Not checked:** real Claude replies or a real figure from Drew in the file (the stand-in drew
  two boxes and one arrow); a long chat or a figure with many shapes (file size); Firefox,
  Safari and phone browsers; opening a saved file on another computer, or printing it to PDF;
  the viewer's own save confirmation in each browser; the hosted site; a screen reader. Nothing
  reads the data block back, so that it restores a session is not tested (TD-30 is not built).
- **Not changed:** Thea's and Drew's instructions, the Bedrock request, the figure exports
  (SVG, PNG, PPTX), the intake and consent screens, and `README.md`.
- **Publishing:** the published page must declare `downloads`, or the button falls back to a
  plain browser download that does not work inside a published artifact.
- **Main page after this change:** `index.html`, 666039 bytes, SHA-256
  `3e6570d94d8cdfb9cc6028ce7d1e1112933c72628d0ba51c63e34367cf5cf281`. Before: 658561 bytes,
  SHA-256 `c84fc613bc4f1d4621d07463fb5b9d6f5c196a68264cb0fb530e80643248d703` (the file as R15
  recorded it).
- **Enforced by:** `saveChat`, `buildChatHTML`, `chatEntriesForFile`, `chatHasMessages`,
  `setSaveChatStatus` and `renderChatFeed` in `index.html`, and the `.save-chat-*` CSS. No effect
  on prompts to Claude, the diagrams or the figure exports.

### R17. The opening consent card is as tall as its text, so there is no scroll box inside it (TD-26)

- **Rule:** On the consent screen ("How this tool works"), the card is as tall as all of its
  text and the page scrolls, instead of the text scrolling inside a box capped at 44% of the
  window height. The card is at least the height of the window (minus the screen's 24px
  padding top and bottom), so a short consent text would still fill the screen. Its width is
  unchanged (620px). The intake screen and the chat screen are unchanged.
- **Why:** TD-26, added to the tracker Dec 2 (priority medium, difficulty medium): the tool
  "sits in a small box", most of the page goes unused, and readers scroll inside that box. The
  tracker words it for the chat ("scroll inside a small box to follow the conversation"). The
  workspace screen in `index.html` already fills the window (`.app-shell` is the full
  `100dvh`, and `.chat-feed` is its one scroller), so the box found in this file was the
  consent card's text area, a scroll box capped at `44vh`. Requested Dec 17, 2026. When asked
  which box and where it was being viewed, the requester named the opening consent card, seen
  in the artifact pane beside the chat.
- **Decisions made in the build (not in the tracker):**
  - The requester asked for the box to be longer, not wider, so the card stays 620px.
  - Removing the inner scroll box is what makes it longer. An earlier build that let the text
    area fill a window-tall card did not help in a short pane: the heading, checkbox, fine
    print, Continue and the home link take a fixed 300px or more, so the text area ended up no
    taller than the old `44vh` cap (see Considered, not built).
  - The consent text is now read by scrolling the page, so the checkbox and Continue sit below
    the full text and are reached only after scrolling past it. The consent wording, its order
    and the checkbox rule (Continue stays disabled until it is ticked) are unchanged.
  - The intake screen was left alone: it has no inner scroll box (it already scrolls as a
    page), so it was not the box described.
- **The change:** 3 lines added to `index.html`, none edited or removed: a comment and two CSS
  rules scoped to `#screen-consent`. `#screen-consent .screen-card{ min-height:calc(100dvh - 48px); }`
  and `#screen-consent .consent-scroll{ max-height:none; overflow:visible; padding-right:0; }`.
  They override the base rules, which are untouched (`.consent-scroll` keeps `max-height:44vh`
  and `overflow-y:auto`, `.screen-card.wide` keeps `max-width:620px`), so the intake card is not
  affected.
- **Measured (headless Chrome through Playwright, page opened from disk; the size of the
  consent card and of its text area):**

  | Window | Card (width × height) | Text area height | Scroll box inside the text | Sideways scroll |
  | --- | --- | --- | --- | --- |
  | 1440×900 | 620 × 1260 | 939 | No (before: capped at 396) | None |
  | 700×600 | 620 × 1260 | 939 | No | None |
  | 500×500 | 452 × 1551 | 1178 | No | None |
  | 390×780 | 342 × 1931 | 1502 | No | None |

  The card is taller than the window in every row, so the page scrolls; that is the intended
  result.
- **Checks:** diff against the file as R16 recorded it (666039 bytes, SHA-256 `3e6570d9…`):
  3 lines added, 0 edited, 0 removed; none of the added lines contains a name, `@` or
  `mailto:` (R1 scan terms). No script was touched, so the consent tick, Continue and the home
  link (R14) work through the same code as before. Each of the earlier designs listed under Considered, not built
  was also rendered before the next one replaced it.
- **Not checked:** the hosted site, and how the page is embedded on gendairesearch.com. If the
  small box the tracker describes is a container or frame on the landing page, it is outside
  `index.html` and this change does not touch it. Also not checked: the consent tick and
  Continue after this change in a browser (the code is untouched but was not clicked through);
  the intake and chat screens after this change (not touched; the chat was measured only under
  the earlier, reverted build); other browsers and phones (Chromium only, narrow widths
  simulated); a screen reader; printing; and the requester's own pane after the last version
  was republished.
- **Publishing:** a private test artifact was republished four times on Dec 17 while this was
  tried (the last version is this rule). The artifact was published without declaring the
  `downloads` capability, so inside it Save chat and the figure exports use the plain browser
  download, which does not work in a published artifact (R16, Publishing). Chat replies also
  need the Bedrock endpoint, so the chat could not be run there.
- **Not changed:** the intake and chat screens, Thea's and Drew's instructions, the Bedrock
  request, the exports, Save chat, the timestamps, and `README.md`.
- **Main page after this change:** `index.html`, 666308 bytes, SHA-256
  `d78e8b00937928a3c33585227fec1bcdb1375c16b3a0c566ffc2b867b2647a10`. Before: 666039 bytes,
  SHA-256 `3e6570d94d8cdfb9cc6028ce7d1e1112933c72628d0ba51c63e34367cf5cf281` (the file as R16
  recorded it).
- **Enforced by:** the two `#screen-consent` CSS rules in `index.html`. Page layout only. No
  effect on prompts to Claude, the diagrams or exports.

---

## Open items

1. `README.md`, `PUBLISHING.md`, an older changelog entry and the git history still name
   the authors. Decide whether the submission needs them removed too (same as Casting
   Call open item 37).
2. A failed request leaves the reader's message in the conversation. `callClaude` adds it
   before the request and does not remove it on an error, so it goes out with the next
   request. The fallback line "Your message was not sent" is then only half true, and a
   reader who retypes the message sends it twice. Found while checking TD-08; not in its
   scope. Raised as TD-22; the wording is fixed by R9 (Oct 20). Seen live on Oct 14 (see Test results):
   after the first request failed, Thea's reply to "Let's keep going." answered the failed
   intake.
3. The first message can fail while the viewer is granting Claude access. In the Oct 14
   test the first request went out while claude.ai's "Use Claude" prompt was open and, once
   access was granted, failed with "Claude access isn't confirmed for this artifact right
   now"; the next message worked. This may be part of TD-20 (Thea fails at first message),
   though TD-20 reports every message failing on every link and only the first failed
   here. The error is not one of the codes `sampleErrorCopy` names, so the reader sees the
   service's text with no hint that sending again works. The error code was not captured.
   R4 adds the retry hint (Oct 15).
   No longer applies after R11 (no claude.ai access prompt).
4. Replies are shown as plain text, so Markdown from Claude appears literally (Thea's
   `**bold**` shows its asterisks). Not in any tracker item yet.
5. `index.html` changed on Oct 30 without a log entry. Commit `c57f9d1` ("Changing endpoint
   specifications") set `BEDROCK_ENDPOINT` to the absolute `https://gendairesearch.com/api/claude/figure-agent`
   (it was the relative `/api/claude/figure-agent`) and added a message for the site's daily
   usage limit (a 503 whose text contains "today's usage limit" is shown as the server's own
   sentence plus "Your last message is kept.", without the "Trouble reaching Claude:"
   prefix). That moved the file from 655370 bytes (R13's recorded size) to 655781. It is not
   given a rule here because it was not tested for this log; it needs one, with its checks.
   R11's "IT fills in the endpoint" is now done for the endpoint; the model ID line was not
   looked at.
6. ALL-07 applies to both tools. R14 covers this one. Casting Call needs the same link in its
   own page and its own log entry; its log was not available. No separate item for this tool
   (like TD-21 for ALL-04) was seen in the fix queue, so R14 cites ALL-07.
7. The link costs 30 to 31px of transcript height (R14). Decide whether that is acceptable or
   whether the link should move to the header on wide screens.
8. R14 has not been checked on the hosted site, and the link's destination page was not
   loaded in the test.
9. R15 has not been checked on the hosted site, with Drew's replies, or in other browsers. The
   page shows times in the browser's own format, so the wording of the time and date differs by
   browser language.
10. TD-27's tracker note asks whether the timestamps should also appear in exported
   transcripts. Settled by R16 (Dec 15): the saved chat file carries the times and the date
   lines.
11. The `claude:search` meta line (R15) is in `index.html` only because claude.ai requires it
   of a published artifact. Decide whether the repo copy keeps it.
12. TD-30 (continue a saved chat in a new session) can read the data block in the R16 file
   but is not built. Decisions for the research team are in the TD-30 note in the fix queue:
   whether to restore for display only or to continue the conversation, token cost on the free
   tier (PRI-02), what Drew remembers (his own commands are not saved, only the finished
   figure), where upload sits next to "Already have a draft of the figure?", consent wording,
   untrusted files, versions of the file format, and which endpoint pays.
13. A saved file holds the researcher's own words and research ideas as plain text. The consent
   notice does not say so, and it is waiting on the notice owner (see R11, Not changed).
14. In the saved file the grey tool notes and the figures show a time, but in the chat they do
   not (R15). Decide whether to keep that or drop the times from those two kinds of entry.
15. TD-26 asks for the tool's window to use more of the page. In this file the chat screen already
   fills the window, so R17 changed only the consent card. The box on the live landing page
   (the frame or container around the tool on gendairesearch.com) was not seen. Decide whether
   TD-26 is closed by R17 or still needs a change to the site's embed.
16. After R17 the consent checkbox and Continue are below the full consent text, so a reader
   scrolls past the text to reach them. Decide whether that is wanted, or whether the checkbox
   should stay in view.
17. The private test artifact was republished on Dec 17 without declaring `downloads`, so Save
   chat and the figure exports fall back to a plain download inside it (R16, Publishing).

## Test results

### Published artifact, Oct 14, 2026 (commit `d08fc58`: R1 to R3)

`index.html` from `d08fc58` was published as a private artifact from Claude Code, with the
wrapper stripped and capabilities `{"sample": {}, "downloads": true}` as `PUBLISHING.md`
says, and driven in Chrome by the account that published it.

| Check | Result |
| --- | --- |
| TD-10 note under the sign-in notice | Shown as the second line of the consent screen |
| TD-21: no names in the consent notice | Notice ends at "Check journal policy"; no "Questions?" block |
| `PUBLISHING.md` check 1: tick, Continue | Intake screen opens scrolled to its top |
| First message (intake sent to Thea) | claude.ai's "Use Claude" prompt opened during the call; after it was granted the call failed: "Trouble reaching Claude: Claude access isn't confirmed for this artifact right now" (open item 3) |
| `PUBLISHING.md` check 2: Thea replies | Second message ("Let's keep going.") got a reply in under 10 seconds; it answered the failed intake (open item 2) |

Not tested: Drew, voice, SVG/PNG/PPTX export, PDF or PPTX upload (`PUBLISHING.md` checks
3 to 6), and a real rate-limit error (R3).

### Headless Chrome, Dec 1, 2026 (ALL-07: R14)

`index.html` from `71c76d1` (before) and the R14 file (after), opened from disk in headless
Chromium through Playwright, each at four window sizes, plus one keyboard session at 1280×800.
Not the hosted site and not a published artifact.

| Check | Result |
| --- | --- |
| Links per page | Before 0; after 3 (one per screen) at every width |
| Link text, `href`, `target`, `rel` | "← Back to homepage", `https://gendairesearch.com`, `_blank`, `noopener` on all three |
| Link visible and fully on screen | Yes on consent, intake and workspace at 1280, 768, 400 and 320 wide |
| Link clear of the Continue / Thea thinks / send buttons | Yes at every width |
| Horizontal scroll | None before or after, either screen group, any width |
| Console or page errors | None before or after |
| Consent tick, then Continue | Enabled, and the intake screen opens, before and after |
| Header height | 45px at 1280 and 768, 97px at 400 and 320, same before and after |
| Transcript height (empty) | 1280×800: 644 → 614. 768×1024: 868 → 838. 400×800: 592 → 561. 320×640: 432 → 401 |
| Contrast, `--ink-soft` text | 6.53 on `--paper`, 7.12 on white |
| Tab order, consent screen | Tick box, Continue, link |
| Keyboard focus | Colour `--ink`, underlined (`:focus-visible` true) |
| Enter and mouse click | New tab; original tab stays on the consent screen; the one request was `https://gendairesearch.com/` |
| Size and hash | 655781 → 656517 bytes; SHA-256 in R14 |

Not tested: the hosted site, a published artifact, other browsers, a screen reader, a long
conversation, and everything R14 does not touch (Thea, Drew, voice, exports, uploads).

### Headless Chrome, Dec 15, 2026 (TD-27: R15)

`index.html` from the R15 file, opened from disk in headless Chromium through Playwright at
1100×800 with the browser time zone set to America/New_York, and a stand-in answering every POST
to the endpoint with a short Thea reply. The clock was controlled for the midnight run. Not the
hosted site.

| Check | Result |
| --- | --- |
| Messages stamped | Every reader and Thea message showed a time ("6:31 PM"); 4 of 4 in the first run |
| Hover text | "12/15/2026, 6:31:07 PM" |
| Date line at the top | "Tuesday, December 15, 2026", once, above the grey intake note |
| Past midnight (clock 11:58:30 PM, run forward 2 minutes) | Second date line "Wednesday, December 16, 2026" before the first new-day message; times "11:58 PM" ×4, then "12:00 AM" ×2 |
| Layout | Time line 16px with a 5px gap; date line 19px; assistant bubble 82px; pane 614px |
| Console or page errors | None, in either run |
| Diff against the uploaded file | 41 lines added, 2 edited, 0 removed; `claude.use('downloads')` unchanged |
| Size and hash | 656517 → 658561 bytes; SHA-256 in R15 |

Not tested: Drew's replies, an error notice, the hosted site, other browsers or languages, a
screen reader, a long conversation, and everything R15 does not touch (voice, exports,
uploads, the Bedrock request).

### Headless Chrome, Dec 15, 2026 (TD-28: R16)

`index.html` from the R16 file, opened from disk in headless Chromium through Playwright, with
a stand-in answering every POST to the endpoint (a Thea reply containing `</script><b>x</b>` and
a Drew reply with two shapes and one arrow) and, in one run, a stand-in for the `downloads`
capability. Not the hosted site.

| Check | Result |
| --- | --- |
| Button on an empty chat, and after only a grey tool note | Hidden both times |
| Button after a reply | Shown; click downloads `thea-drew-chat-2026-12-15.html` |
| Saved file contents | One `<svg>` and one `<script>` (the data block); title, date line, four messages with times, three notes, one figure with its legend |
| Data block | Valid JSON: format `figure-agent-chat`, version 1; entries reader, Thea, reader, Drew, 3 notes, figure with shapes "Workload" and "Burnout — 熱" and arrow s1 → s2 "increasing" |
| Hostile and non-English text | `</script>` and tags shown as text; accents and Chinese characters intact |
| With a `downloads` stand-in | `save` called with the file name; status "Saved thea-drew-chat-2026-12-15.html." |
| Without it | Plain download; status "Downloaded …" |
| Console or page errors | None |
| Diff against the R15 file | 141 lines added, 0 edited, 0 removed; no `@` or `mailto` in the added lines |
| Size and hash | 658561 → 666039 bytes; SHA-256 in R16 |

Not tested: real Claude replies or real figures from Drew, a long chat, other browsers, the
hosted site, printing the file, reading the file back (TD-30), and everything R16 does not touch
(voice, figure exports, uploads, the Bedrock request).

### Headless Chrome, Dec 17, 2026 (TD-26: R17)

`index.html` from the R17 file, opened from disk in headless Chromium through Playwright, with
network requests blocked, at four window sizes (1440×900, 700×600, 500×500, 390×780). The
consent card's size and its text area were measured on load. Not the hosted site and not the
requester's own pane.

| Check | Result |
| --- | --- |
| Card width | 620px at 1440 and 700 wide; 452px at 500 wide; 342px at 390 wide (unchanged) |
| Card height | 1260 (1440×900 and 700×600), 1551 (500×500), 1931 (390×780) |
| Text area | 939px at 1440 wide, before capped at 396px (44% of 900); no inner scroll at any width |
| Sideways scroll | None at any width |
| Diff against the R16 file | 3 lines added, 0 edited, 0 removed; no name, `@` or `mailto:` in them |
| Size and hash | 666039 → 666308 bytes; SHA-256 in R17 |

Not tested: the consent tick and Continue in a browser after this change, the intake and chat
screens after this change, the hosted site and its embed, other browsers, a screen reader, and
everything R17 does not touch.

## History

| Date | Rule | Change | Tracker |
| --- | --- | --- | --- |
| Oct 14, 2026 | R1 | Authors' names and emails removed from the consent notice | TD-21 |
| Oct 14, 2026 | R2 | Try-another-browser note added under the sign-in notice | TD-10 |
| Oct 14, 2026 | R3 | Recorded that the rate-limit handling already meets TD-08 (`823b3b1`); no page change | TD-08 |
| Oct 14, 2026 | — | Published-artifact test of R1 to R3; open items 3 and 4 added | TD-21, TD-10, TD-08 |
| Oct 15, 2026 | R4 | Clear messages when Claude access is missing; access requested again at send | TD-20 |
| Oct 15, 2026 | R5 | Microphone and dictation removed; voice toggle is replies only, speaker icon | TD-19 |
| Oct 15, 2026 | R6 | Nudge moved into the message box; transcript 38px taller | TD-12 |
| Oct 15, 2026 | R7 | "Whose call it is": Thea makes her case once, then defers; tested against the current prompt | TD-14 |
| Oct 15, 2026 | R8 | Thea attributes Drew's word choices to Drew; tested against the current prompt | TD-06 |
| Oct 16, 2026 | R2 | Browser note also added to the upload field's hint | TD-10 |
| Oct 20, 2026 | R9 | Rate-limit fallback says the message is kept | TD-22 |
| Oct 20, 2026 | R10 | After a decline, say how to turn access back on, not "reload" | TD-23 |
| Oct 27, 2026 | R11 | Claude reached through a Bedrock endpoint (IT placeholders); R4 and R10 replaced | TD-24 |
| Oct 27, 2026 | R12 | "Signed in to Claude" line removed from the consent screen | team request |
| Oct 29, 2026 | R13 | Thea checks the researcher's own words before calling one Drew's; v4 (Vanessa's wording plus a check-first sentence) passed the test page, hosted-site re-test pending | TD-25 |
| Dec 1, 2026 | R14 | "← Back to homepage" link at the bottom of the consent, intake and workspace screens; transcript 30 to 31px shorter | ALL-07 |
| Dec 15, 2026 | R15 | Time on every reader, Thea and Drew message; date line at the top of the chat and after midnight | TD-27 |
| Dec 15, 2026 | R16 | "Save chat" button downloads the conversation and its figures as one web page file, with the data inside for a later upload | TD-28 |
| Dec 17, 2026 | R17 | Consent card is as tall as its text; the inner scroll box is gone and the page scrolls instead; card width unchanged | TD-26 |

## Considered, not built

- Replacing the contact line with a generic address. There is no team address, and the
  task asks only for removal.
- Adding the browser advice to the upload field's "Couldn't read" error as well. That is
  where a reader meets the problem, but the task places the note on the consent screen.
- A link to the other tool (Casting Call) beside the home link. ALL-07 mentions the other
  tool, but the suggested fix is a link to gendairesearch.com, which is the page that leads
  to both. It is a one-line addition if wanted.
- The link in the workspace header, where it did not take transcript height. Built first
  (Dec 1) and replaced when the bottom of the page was asked for. At phone widths it also
  squeezed the title and the voice toggle, so it needed its own row.
- A centred link (built, then left-aligned as asked), and a link fixed to the corner of the
  screen. Neither was needed once the link was in the footer.
- Opening the home page in the same tab. A reader in a conversation would lose the chat and
  the figure, so it opens in a new tab.
- A "you will leave this page" warning or confirmation. The new tab makes it unnecessary.
- Changing README.md. Nothing in it describes navigation.
- A date on every message instead of a date line. It would repeat the same text on every
  bubble, and the line also covers a chat that runs past midnight.
- Times on the grey tool notes, Drew's diagram cards and error notices. TD-27 names the message
  boxes of the reader, Thea and Drew only.
- Relative times ("2 minutes ago") or seconds. They go stale on screen or add clutter; the full
  time to the second is in the hover text.
- A fixed 24-hour or 12-hour form. The browser's own setting for the reader's language is used.
- Putting the date in the header. The request was for the top of each chat, in the feed with the
  messages, and a header date would not change at midnight.
- Adding the times to a download. Built under R16.
- A plain `.txt` transcript. Built first on Dec 15 and replaced the same day: text cannot hold
  the figures, and a transcript is hard to read back.
- A second "Save with figures" button next to the text one. Dropped when the web page file became
  the only option, to keep one clear button.
- A `.docx` or PDF file. Each needs a library loaded on demand, and neither can be read back with
  the figures still editable.
- A JSON-only download. Easy to read back, but not something a researcher opens; the web page file
  carries the same data inside it.
- Drawing the figures into the file as PNG pictures. The SVG is sharper, smaller and can be
  copied out of the file.
- Making the consent and intake cards wider (620px to 960px) and the chat column wider (720px to
  1100px). Built first on Dec 17 and reverted when the request was for a longer box, not a wider
  one. The widths are back to 620px and 720px.
- Letting the consent card fill the window height with its text area taking the spare room
  (a flex column, `height:max(560px, calc(100dvh - 48px))`). Built second and replaced: in a
  short window, such as the artifact pane beside the chat, the heading, checkbox, fine print and
  buttons use up most of the card, so the text area was not taller than before.
- A fixed-height consent box made taller (a larger `max-height` or `vh`). Needs a rough window
  height to choose; in a short window a box that is tall enough to read in leaves no room for the
  checkbox and Continue. Removing the inner scroll box avoids the choice.
- Widening or lengthening the intake card. It has no inner scroll box, so it was not the box
  described.
- Changing the chat screen. It already fills the window height (R6, R14, R15).
