---
name: make-surprise
description: Make a two-act link with Preview Lab. The card that shows in a text thread is the setup (Act 1) and the page behind the tap is the punchline (Act 2), with buttons the friend can play. Use when someone wants to surprise, prank, tease, invite, poll or quiz a friend or a group chat with a link, e.g. "send Sam a fake official notice", "make a birthday countdown", "let the group vote on dinner", "send a trivia question". The user wants a playful link to text to a friend or group. Not for ads, real businesses, real brands or anything that should look like a real record.
---

# Make a surprise (two-act links)

Preview Lab stages jokes. **You write the words; Preview Lab supplies the stage.**
A two-act link has:

- **Act 1, the card.** It unfurls in the thread (iMessage, WhatsApp, Slack, Telegram…) before anyone taps. Most people only ever see this. **It must work alone, as the setup.**
- **Act 2, the page.** The payoff for tapping: a stamp slams, an envelope opens, a countdown unlocks. Then the friend *plays*: picks a fate, votes, answers. Taps only, never typing.

## Comic timing

1. **Act 1 is a setup that stands alone.** It should already make the friend smile, or at least frown with curiosity. A good Act 1 is a *frame*: something very official, very urgent or very grand, about something trivial and personal.
2. **Act 2 is the turn.** It answers the question Act 1 raised, in the fewest words. Surprise beats explanation. One reveal line, under ~120 characters.
3. **The ending gives them a move.** 2–3 choices, each with its own tiny result. The results are the second punchline: make the last one the best.
4. **Keep it tight.** Headline under 60 characters, stamps 1–2 words, button labels 2–4 words. Preview Lab trims long text and tells you. Trimmed jokes die, so trim them yourself first.
5. **Specific beats generic.** "Saturday bootcamp", "the group chat's 3rd taco vote", "your 31st lap around the sun". Use what the user told you about the friend.
6. **Match stage to joke.** Bureaucratic → `notice`. Big news about small things → `front-page`. Praise → `award`. Drama → `poster`. Destiny → `fortune`. Invites → `ticket`. Mock outrage → `wanted`. Anything else → `canvas`.

## Never

- Real brands, companies, banks, carriers, schools, government bodies or celebrities. Invent the issuer: "Department of Weekend Affairs", "The Daily Appetite", "Bureau of Snacks".
- Anything that could pass as a real record: receipts, boarding passes, IDs, tickets to real venues, tax or bank notices.
- Phishing-style words: account, password, verify, suspended, payment, invoice, refund, "delivery failed", "click here to confirm". Preview Lab rejects them, and they make the joke feel like a scam.
- Mean jokes about a real person's body, money, job or relationships. Teasing should be something the friend would forward.

## How to make one

**Always read the menu first.** It lists every stage, its fields, the reveals and endings, and a worked example. Field names in this skill are a guide; the menu is the truth.

### With the Preview Lab MCP tools (preferred)

1. `list_stages`: pick the stage.
2. `make_surprise` with the stage and fields. Add `dry: true` first if you want to check the trims and warnings without making a link.
3. Show the user the result: the link, what shows in the thread, what happens on tap, and any warnings. Give them the **link to send**. Keep the receipt link for the user only (it shows who opened it and what they picked).
4. Later: `receipt` to see what the friend did; `reply_to` to answer a surprise someone sent the user.

### Without MCP (any agent that can fetch a URL)

1. Fetch `https://getpreviewlab.com/make`. It answers in plain text.
2. Build one URL: `https://getpreviewlab.com/make/{stage}?field=value&…`. URL-encode every value (spaces → `%20`, `&` → `%26`, `'` is fine).
3. Add `&dry=1` to check without making anything. Fetch it again without `dry` to make the link. The same fields always give the same link, so a retry is safe.
4. Add `&format=json` if you want `{ link, image, receipt, warnings[] }` instead of text.
5. Read the answer. If it lists warnings (trimmed text, changed colours, ignored fields), fix and retry. If it is an error, it includes a fixed example URL you can copy.

Then tell the user: **"Send this link: …"** on its own line, plus one line on what the friend will see before and after the tap.

## The fields that matter

| Field | Meaning |
|---|---|
| `h` | Act 1 headline (also `headline`, `title`) |
| `stamp` | A stamp on Act 1 (`notice`), e.g. UNDER REVIEW |
| `open` | The reveal on tap: `stamp`, `envelope`, `curtain`, `scratch`, `typewriter`, `flip`, `countdown` |
| `stamp2` | The stamp after the reveal, e.g. APPROVED |
| `reveal` | The punchline, Act 2 |
| `sign` | Optional sign-off: "— Claude, on behalf of Sam" |
| `end` | `choose`, `vote`, `quiz`, `riddle`, `hunt`, `link` |
| `c1`/`r1` … `c4`/`r4` | Choices and their results |
| `at`, `tz` | With `open=countdown`: when Act 2 unlocks |
| `vibe` | Free-text art direction: "extremely serious announcement about something trivial" |

## Worked examples

### 1. The bootcamp notice (the classic)

The user: *"My friend wants to skip Saturday bootcamp. Make it official."*

- Stage `notice`: bureaucracy about a nap is the joke.
- Act 1 alone is funny: an official form, a red UNDER REVIEW stamp.
- Act 2 flips the stamp, and the last choice is the bigger laugh.

```
https://getpreviewlab.com/make/notice?from=Department%20of%20Weekend%20Affairs&form=27-B
  &h=RE:%20Your%20application%20to%20skip%20Saturday%20bootcamp&stamp=UNDER%20REVIEW
  &open=stamp&stamp2=APPROVED
  &reveal=After%20careful%20review,%20the%20committee%20finds%20you%20deserve%20a%20nap.
  &end=choose&c1=Accept%20my%20fate&r1=Enjoy%20your%20couch.%20This%20approval%20is%20non-transferable.
  &c2=Appeal%20for%20brunch%20too&r2=Appeal%20granted.%20Brunch%20is%20now%20mandatory.
```
(One line, no spaces, when you fetch it.)

### 2. A birthday countdown

The user: *"Sam turns 31 on Saturday. Something for the morning, opens at 7 PM when we meet."*

- Stage `ticket`: an invite with the time, but the *why* is hidden.
- `open=countdown` keeps Act 2 locked until 7 PM, so the card teases all day.

```
/make/ticket?event=Admit%20one:%20Sam&when=Sat%207%20PM&where=Your%20usual%20table
  &open=countdown&at=2026-11-07T19:00&tz=America/Los_Angeles
  &reveal=Happy%2031st.%20Everyone%20is%20already%20here.%20Act%20surprised.
  &end=choose&c1=I%20am%20surprised&r1=Convincing.%20Get%20in%20here.&c2=I%20knew%20all%20along&r2=No%20you%20didn't.
```

### 3. A dinner vote for the group chat

The user: *"The group can't decide on dinner again."*

- Stage `front-page`: treat a dinner choice as breaking news.
- `end=vote`: everyone votes, everyone sees the tally. Two or three options only.

```
/make/front-page?paper=The%20Daily%20Appetite&h=CITY%20DIVIDED%20OVER%20DINNER
  &sub=Decision%20expected%20by%207%20PM&open=typewriter
  &reveal=Democracy%20has%20never%20been%20this%20hungry.&end=vote&c1=Tacos&c2=Sushi&c3=Whatever%20is%20closest
```

### 4. A trivia question

The user: *"Send Ana a space trivia question, she thinks she knows everything."*

- Stage `fortune`: "the stars have a question for you" is the setup.
- `end=quiz`: tapping a wrong answer still gets a laugh; the right one gets the brag. Mark the right answer as the menu says (for example `answer=2`).

```
/make/fortune?h=The%20stars%20have%20one%20question%20for%20you&lucky=7,%2042,%20146
  &open=flip&reveal=Which%20planet%20has%20the%20most%20known%20moons?
  &end=quiz&c1=Jupiter&r1=Close.%20It%20lost%20the%20moon%20race.&c2=Saturn&r2=Correct.%20146%20and%20counting.&answer=2
```

## After making it

- Say what the friend sees **before** the tap (Act 1) and **after** (Act 2), in one line each.
- Offer one tweak: a different stage, a `vibe`, or a sharper last choice.
- Every Act 2 ends with "send one back", so the friend can answer with their own AI. If the user gets one, use `reply_to` (MCP) or fetch `https://getpreviewlab.com/reply/{id}` and write back.
