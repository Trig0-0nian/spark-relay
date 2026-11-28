# Spark Relay

**Learn it, then pass the spark.**

Spark Relay is a peer-to-peer learning tool for classrooms. The student who just learned a topic teaches it to the next student stuck on it, in a short, guided, five-minute relay. No accounts, no server, no live AI inside the app. It runs entirely offline from a single HTML file.

Built for the CSC Winter Sparkathon.

## The problem

In Bangladesh, families carry most of the cost of education themselves, and a large share of that goes to private tutors. The students who need help the most are often the ones who can least afford one.

But every classroom already has a free tutor in it: the classmate who learned that exact topic last week. They remember what was confusing, they explain it in the same language, and they're sitting one desk away. Spark Relay is a simple, safe way to connect the two.

## What it does

A full relay takes about five minutes:

1. **Ask.** A student picks a topic they're stuck on and writes the doubt in plain words.
2. **Match.** The app suggests the classmate who learned that topic most recently. Each student teaches at most 3 relays a week, so nobody gets overloaded.
3. **Accept or decline.** The carrier can say no, with no penalty.
4. **Session.** A guided 5-minute script walks the carrier through one example, the common mistake, and a quick try for the learner.
5. **Spark Check.** The learner answers 3 short questions. 3 out of 3 passes the spark on, so the learner can now carry that topic to the next person.

Around that core loop:

- **Class map** — how knowledge moved through the class, topic by topic.
- **Practice** — rounds of 5 new problems per topic, generated on the device from templates we built and verified, with answers the app computes itself. Every wrong option comes from a known trap, and each answer shows a worked solution.
- **My sparks** — each student's own page with spaced review reminders, topics learned, hints, and a printable summary.
- **Class view for teachers** — which topics are moving, coverage gaps, a relay-hour planner, and questions nobody could answer yet.
- **5 languages** — English, Bangla, Spanish, French, and Arabic (right-to-left).
- **Comfort settings** — larger text, reading spacing, calm motion, and sound on or off.
- **Fully offline** — one HTML file, no server, no accounts, no tracking. Everything stays on the device.

### How a relay decides

A declined request moves on without the learner ever seeing a no.

```mermaid
flowchart TD
    A[Learner asks a doubt] --> B[Ask the freshest carrier]
    B --> C{Accepts?}
    C -- yes --> D["Meet at a school spot<br/>5 minutes, in person"]
    C -- "declines, or 48h" --> E[Next carrier with room]
    E -- asks again --> B
    E -- nobody free --> F["Curated lesson<br/>from the topic pack"]
    D --> G{3 of 3 right?}
    F --> G
    G -- no --> H[Re-read the trap card]
    H -- study it again --> D
    G -- yes --> I[Pass: they can carry it]
```

## Running it

The whole app is `index.html`. Open it in any modern browser, on a phone or a laptop. There's nothing to install and no sign-in. Use **Start fresh** at the bottom of the page to reset demo data at any time.

## How it's built

Plain HTML, CSS, and JavaScript in one file. SVG and Canvas for the map and visuals, Web Audio for sound, `localStorage` to save progress, and the browser's `Intl` APIs for language and number formatting. No frameworks, no build step for the end user, and no network calls at all.

This repo also includes the build script and test files, so you can see how it was assembled and tested:

- `build/` — the source files and `build.py`, which assembles everything into `index.html`.
- `tests/` — a Python test suite using Playwright, plus a Node.js script that verifies every practice-problem generator.

## Testing

736 automated checks run against the built app in a real browser, covering every step of the relay, all 5 languages, phone-sized screens, and the offline rule (zero network requests, zero console errors).

A separate check generates over 16,000 practice problems from the generators and verifies each one independently, including running every generated Python snippet for real to confirm its output matches the expected answer.

## Why the Spark Check uses fixed questions

The Spark Check is a gate, not a test of mastery. Its 3 questions are written by hand to catch the best-known mistakes in each topic, so the gate is always correct, and passing needs 3 out of 3 because a pass makes you the next teacher.

Deeper practice lives in the Practice section, where the app generates new problems every time. We chose not to use a live AI to write questions: an AI-written question can be wrong and still sound right, and the learner is the person least able to notice.

## AI-use disclosure

All the ideas, product design, rules, and features of Spark Relay are my own. I used Claude (made by Anthropic) strictly for coding and writing automated tests based on my instructions, testing builds, spotting issues, and asking for changes along the way. No AI runs inside the app itself; all matching, checks, and guidance come from fixed, pre-written logic.

## What's next

- Real sync between devices, so a relay can happen across two phones instead of one.
- Teacher accounts, so a teacher can set up and monitor their own class instead of using demo data.
- Optional AI support that only turns on with a teacher's approval and stays inside clear limits, rather than a general chatbot.

## License and credits

- Fonts: Young Serif and Hanken Grotesk, both under the SIL Open Font License, embedded in the file.
- Linked, not copied: Khan Academy, PhET simulations, and the Python docs, as free lessons to go deeper.
- Quotes: short motivational lines from public-domain writers (Seneca, Ovid, Laozi, Horace).
