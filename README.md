# Modern Wisdom year review workbook

A single-page workbook for reviewing 2026 and planning 2027. It uses the questions from Chris Williamson's Modern Wisdom annual review template, then helps you turn the answers into a plan with dates.

This is an unofficial project. It is not affiliated with or endorsed by Chris Williamson or Modern Wisdom.

## What it does

1. **Memories, Looking back, Looking ahead.** Answer the review questions, or show only the ones that matter most.
2. **Voice interview.** Claude reads each question aloud, listens to your answer, and asks up to two follow-ups.
3. **Patterns.** Claude reads across your answers for what helped, what got in the way, and where they disagree.
4. **2027 plan.** Up to three goals, each with a first step, a likely obstacle and a deadline, plus habits, quarterly focus and monthly check-ins.
5. **Schedule.** Milestones and weekly sessions for each goal, shown on a year timeline.
6. **Export.** A calendar file (`.ics`) for Apple Calendar and other calendar apps, and a one-page plan to print.

Claude only fills empty boxes, so it doesn't replace what you wrote.

## Where to run it

The workbook is built to run as a [Claude](https://claude.ai) artifact. What works depends on where you open it:

| Feature | Claude artifact | `index.html` opened directly |
| --- | --- | --- |
| Questions, plan, timeline, finished page | Yes | Yes |
| Copy plan or everything | Yes | Yes, if the browser allows it |
| Saving | To your Claude account | In that browser only |
| Claude's drafting and follow-ups | Yes | No |
| Calendar file and plan download | Yes | No |
| Voice | Chrome on a computer, or the Claude desktop app | No |

To run it as an artifact, publish `index.html` with these capabilities declared:

```json
{"db": {}, "user": {}, "sample": {}, "downloads": true, "dictation": {}, "tts": {}}
```

## Privacy

- Your answers are not stored in this repository or in `index.html`.
- As an artifact, answers save to a private area for each signed-in user.
- Answers are sent to Claude when you use the interview, follow-ups, patterns, drafting or scheduling.
- The "Best sex" answer is left out of everything sent to Claude, copied or downloaded.
- The calendar file contains your goals, first steps, obstacles, milestones and quarterly focus, but none of your review answers.

## Calendar notes

The calendar file is a one-time import, not a live sync, and the workbook can't see your existing events. Import it into its own calendar so it is easy to delete and replace if your plan changes.

## Editing

Everything is in `index.html`: plain HTML, CSS and JavaScript, with no build step. The only outside resource is the Outfit font from Google Fonts. The years 2026 and 2027 are written into the page, so reusing it for another year means updating them.

## Credit

Review questions: Chris Williamson's [Modern Wisdom annual review template](https://chriswillx.com/review). The patterns, plan and scheduling sections were added for this workbook.
