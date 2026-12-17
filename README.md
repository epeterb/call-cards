# Call cards

A Claude skill that turns your call prep into one screen of cue cards. This repo stays free and open source.

> [!NOTE]
> A hosted web version is now live at [https://www.callcards.app/](https://www.callcards.app/) for anyone who wants to try the interactive sample immediately or build a board without setting up Claude skills.
>
> It adds drag-and-drop card reordering with automatic renumbering and time slots, split-screen Focus Mode beside Zoom or Meet, Presentation Mode (hides private cards), a searchable objection bar, and beta browser-local Follow Along mic mode. Preview is free for 3 cards. Each full board is a $9 one-time unlock, with no subscription.

**[Open the live sample board](https://claude.ai/artifact/TwdV7q52moRNp3hcsro5QW)** and click around. Press Start to watch the timer walk the call.

Give Claude your notes, transcripts, the deck, the CRM record. It builds a board you keep open during the call:

- **Numbered cards on one screen.** Click any card, or press its number, to read it large.
- **A call timer.** It lights up the card you should be on.
- **Your opening, word for word.** The first 90 seconds, ending with a question that hands them the floor.
- **Discovery before pitch.** The pricing card comes after the questions.
- **Pocket answers** for the objections you can see coming.
- **A "do not say" card** and a **private notes card**, so you walk in knowing the landmines.
- **The follow-up,** so the next step is set before you hang up.

12 to 17 cards. Not 60. The detail lives inside each card.

![Sample call cards](examples/sample-call-cards.png)

See `examples/sample-call-cards.html` for a full board. The company and people in it are fictional.

## Install

**Claude (web or desktop app)**
1. Download `call-cards.zip` from this repo. If you zip it yourself, the folder inside must stay named `call-cards`.
2. In Claude, go to **Customize > Skills**.
3. Click **+**, then **+ Create skill**, then **Upload a skill**.
4. Pick the ZIP. Code execution needs to be on in your settings.

**Claude Code**
Copy the `call-cards` folder into `~/.claude/skills/`.

## Use

> Make call cards for my Thursday 2 PM call with Dana at Cedar Ridge. 30 minutes. Here are my notes and the transcript from our first call.

Claude asks for anything it's missing, builds the board, and publishes it as a page you open in any browser.

## Who made this

Built by Peter Belanger at [Syndesi](https://syndesi.io). We build AI revenue systems for growing businesses. This is one of the tools we use on our own calls.

More tools we've built on Claude: [claude.ai/u/syndesi](https://claude.ai/u/syndesi)

MIT License.
