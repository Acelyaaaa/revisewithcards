# revisewithcards

**Turn any PDF into flashcards, review them with spaced repetition, and ask an AI tutor when you get stuck.**

### -> Live demo: [revisewithcards.com](https://revisewithcards.com)

![revisewithcards landing page](docs/screenshots/landing.png)

---

## Try it in two minutes

1. Open [revisewithcards.com](https://revisewithcards.com) and create a free account.
2. Upload any PDF under 3 MB. Lecture slides work well.
3. Get 5 flashcards covering the key ideas, saved to your account automatically.
4. Go to **Study**, flip a card and rate how well you remembered it. Each button shows when the card will come back.
5. Open **Export notes** on a deck to download your questions and answers as a one-page PDF.
6. Ask the **AI tutor** to explain anything you didn't understand.

It's a free showcase, so usage is capped at 5 PDFs and 2 tutor sessions a month per account.

---

## Why I built it

Re-reading long lecture slides is slow, and most of it doesn't stick. I wanted a tool that picks out what matters, then brings it back at the right moment, so studying takes less time and more of it is remembered.

---

## What it does

- **PDF to flashcards.** Upload a document and get five question-and-answer cards with a difficulty rating.
- **Spaced repetition.** Cards come back just before you'd forget them. The more you remember, the longer the gap.
- **"Due today" overview.** The dashboard shows what's waiting for review, plus your streak and accuracy.
- **AI tutor.** Chat about any topic, or pick a deck so the tutor knows what you're revising. Your conversations are saved privately.
- **Export.** Download any deck as a clean, one-page PDF of notes.
- **Progress tracking.** See cards reviewed, accuracy, streaks and mastery for each deck.
- **Your data, your control.** Delete a single deck or your whole account and everything in it, from Settings.

---

## Screenshots

| | |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) **Dashboard** | ![Upload](docs/screenshots/upload.png) **Upload and generated cards** |
| ![Study](docs/screenshots/study-answer.png) **Study session** | ![Tutor](docs/screenshots/tutor.png) **AI tutor** |
| ![Export](docs/screenshots/export.png) **Export notes** | ![Mobile](docs/screenshots/mobile.png) **On mobile** |

---

## What this project shows

- **A complete product, built and shipped by one person.** Designed, coded, tested and deployed on its own domain.
- **Real accounts and private data.** Sign-up and sign-in, with every deck, chat and statistic tied to its owner and invisible to everyone else.
- **AI used with care.** Outputs are checked before they're saved, failures never cost a user their allowance, and spending is capped so a free app can't run up a bill.
- **Product thinking.** Usage limits, free and paid plans, a privacy policy, terms of service and a working "delete my account" button.
- **Front-end craft.** A calm, custom visual design with smooth animation that respects reduced-motion settings, and a layout that works on phones.
- **Back-end fundamentals.** A relational database for users, decks, cards and progress, plus a documented set of API routes.

---

## Tech stack

| | |
|---|---|
| **Front end** | Next.js, React, TypeScript, Tailwind CSS, Framer Motion |
| **Back end** | Next.js API routes, Postgres (Neon) |
| **Authentication** | Clerk |
| **AI** | Anthropic API |
| **Hosting** | Vercel, on a custom domain |

---

## Problems I solved

- **Keeping a free AI app affordable.** Each account has monthly limits, the whole app has daily limits, and an allowance is only used once a PDF has been successfully turned into cards.
- **Upload size on serverless hosting.** Vercel caps request sizes, so I set a safe 3 MB limit and show a clear message if a file is too large.
- **PDF export that looks right.** Early versions dropped characters like subscripts and arrows. Embedding a full font fixed it, and the notes now fit on a single page.
- **Making "due" make sense.** The study screen shows exactly when each rating will bring a card back, so the app behaves the way its buttons say it will.
- **Real-world deployment.** Moving from my laptop to a live site meant fixing sign-in, environment settings and database connections, which taught me how to read production logs and trace a problem to its source.

---

## Roadmap

- Paid plans with Stripe
- Daily email reminders for cards that are due
- Shared decks, so classmates can study together
- Support for larger PDFs
- Automated tests and a build check on every push

---

## What I learned

- Building and shipping a full-stack app end to end, from the database to a live website.
- Designing secure sign-in and keeping each user's data private.
- Using an AI model reliably: structured results, validation, error handling and cost controls.
- Turning a learning technique (spaced repetition) into software that behaves predictably.
- Writing a privacy policy and terms, and handling data protection from the start.
- Debugging a live deployment instead of just a local one.

---

## Contact

**Acelya Ilik**

- Email: acelyai2003@gmail.com
- GitHub: [@Acelyaaaa](https://github.com/Acelyaaaa)
- LinkedIn: https://www.linkedin.com/in/YOUR-PROFILE
