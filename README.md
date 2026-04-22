# MoneyMoves

Single-file financial literacy app aimed at teens and young adults: budgets, debt, savings, bite-sized lessons, and a scenario game—no build step, no `node_modules`, no framework.

Coach Quinn (Groq, Llama 3.3 70B) reads the numbers you enter and answers in context. Everything else runs fine with the file opened straight from disk.

---

## What’s inside

- **Dashboard** — Health-style score, quick stats, rotating money facts  
- **Budget planner** — Income vs needs / wants / savings, live donut chart, 50/30/20 check  
- **Debt tracker** — APR, payoff timeline, extra-payment slider, avalanche vs snowball  
- **Savings goals** — Named goals, progress, milestones, rough “done by” dates  
- **Learn** — Five lessons, searchable glossary (16 terms), six formulas with examples  
- **Game** — Four personas, eight scenarios, XP and letter grades  
- **Coach Quinn** — Floating chat tied to your live inputs  
- **Themes** — Light/dark with preference remembered  

---

## Stack (deliberately small)

| Piece | Role |
|--------|------|
| HTML5 | Page shell + inlined sections |
| CSS3 | Layout, motion, theme variables |
| JavaScript (ES6+) | All behavior in plain `<script>` blocks—no bundler |
| Canvas | Donut chart |
| Google Fonts (CDN) | Syne + DM Mono |
| Groq REST API | Coach Quinn |

No React, Vue, Angular, jQuery, Bootstrap, or package manager.

---

## Run it

### Fast path (double-click)

1. Grab `moneymoves.html` from this repo.  
2. Open it in a normal browser window.  
3. Every module except the AI coach works without a server.

Some browsers tighten `file://` for `fetch`; if Coach Quinn fails to reach Groq, use the local server below.

### Local HTTP (recommended for the coach)

```bash
cd /path/to/Money-Moves
python3 -m http.server 8000
```

Visit `http://localhost:8000/moneymoves.html` (adjust path if you renamed the file). Stop the server with `Ctrl+C`.

---

## Groq API key (Coach Quinn)

Keys are **not** stored in the HTML file (keeps GitHub happy and your repo safe).

1. Create a key at [console.groq.com](https://console.groq.com).  
2. With the app open in the browser, open DevTools → Console and run:

   ```js
   localStorage.setItem('groq_api_key', 'paste_your_key_here');
   ```

   Reload the page. Coach Quinn will pick it up on the next message.

**Optional (automation / embeds):** before the page scripts run, you can set `window.MONEYMOVES_GROQ_KEY` from a server-rendered snippet—still avoid committing that value.

Treat the key like a password: don’t commit it, don’t paste it into issues or screenshots.

---

## How the single file is organized

`moneymoves.html` inlines what would otherwise be separate assets:

- One large `<style>` block for all UI chrome and themes  
- `<script>` sections in order: shared helpers and navigation, dashboard, budget, debt, savings, learn, game, then AI coach wiring and startup  

Think of it as a portable “folder app” compressed into one document you can email or drop on static hosting.

---

## Deploying

Any static host works: upload `moneymoves.html`, enable HTTPS, and you’re done. Users still configure their own Groq key in the browser unless you inject `MONEYMOVES_GROQ_KEY` server-side for a private deployment.

---

## Demo

**Walkthrough:** [MoneyMoves on YouTube](https://youtu.be/3DdkBBJOHsM)

*(Optional: add screenshots—dashboard, budget donut, game results.)*

---

## Possible next steps

- Persist budget / debt / goal state in `localStorage` across refreshes  
- Confirm before destructive clears or resets  
- Stronger accessibility: ARIA, focus order, keyboard-only paths  
- Standalone compound-interest widget  
- Lesson progress + simple badges  
- User-controlled font size / contrast bump  
- Game branches that remember earlier choices  
- Export budget or game summary as PDF  

---

## License

Academic / learning prototype—fork, remix, or borrow patterns as you like.

---

*Vanilla web platform only. Frameworks were not invited to this repo.*
