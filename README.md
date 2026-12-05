# WebMorph

**An adaptive web interface that changes according to user intent.**

Type what you want to do, such as *"Investigate today's failed transactions"*, and the dashboard rebuilds
its hierarchy, arrangement, navigation, task sequence, density and controls around that goal.

## Run it

You need Node.js 20 or newer.

```bash
npm run install:all
npm run dev            # open http://localhost:5173
```

Production build (one server, one port):

```bash
npm run build
npm start              # open http://localhost:4000
```

### MongoDB (stores preferences and history)

Without a database the app still runs and keeps data in memory until the server stops.

1. Start MongoDB: install it locally, run `docker compose up -d`, or create a MongoDB Atlas cluster.
2. Copy `server/.env.example` to `server/.env` and set `MONGO_URI`.
3. Restart. `http://localhost:4000/api/health` should show `"storage":"mongodb"`.

## How it works

```
User text ──> Intent engine ──> Layout composer ──> Layout spec (JSON) ──> React renders it
              rules + learned    mode, device,
              weights, filters   urgency, history
```

| Requirement | How WebMorph does it | File |
|---|---|---|
| Intent detection | Weighted keywords and phrases, typo tolerance, filter extraction, confidence score | `server/src/intent/engine.js` |
| Dynamic UI generation | The server returns widgets, spans, steps, navigation and density. React has no fixed per-mode page | `server/src/layout/composer.js` |
| Component prioritization | Base score per mode, plus pins and usage; three emphasis levels | `composer.js`, `WidgetFrame.jsx` |
| Task-specific navigation | Sidebar and phone bar switch from sections to numbered task steps | `Sidebar.jsx` |
| Interaction sequence | All steps on one page, or one step at a time (automatic on phones and urgent tasks) | `App.jsx` |
| Adaptive density | Chosen from task, urgency, device and user setting | `composer.js` |
| Real-time transformation | Animated rearrangement, live intent preview while typing, live data | `useFlip.js`, `CommandBar.jsx` |
| Feedback and adaptation | Confirm or correct intent, pin, hide, restore, next-task suggestion | `engine.js`, `app.js` |
| Task history | Recent tasks can be run again | `Sidebar.jsx` |
| Accessibility | Larger text, high contrast, reduced motion, keyboard shortcut `/`, table view for line, area and column charts | `Settings.jsx`, `charts.jsx` |

### The intent score

`score(intent) = matching rule weights + weights learned from your corrections`

`confidence = best / (best + second best + 0.6)`

Below 50% confidence, WebMorph asks instead of guessing.

## Demo script (about 4 minutes)

Open **Settings > Restart demo data** and **Forget my preferences** first.

1. **Overview:** point out the 20 widgets and general navigation.
2. Type `I want to investigate today's failed transactions.` Watch the layout rebuild.
3. Open **Why this layout?** to show the matched words and what changed.
4. Follow the steps: failed list, root cause (SwiftPay bank timeouts), related events (a config change).
5. **Reroute UPI**, then **Retry payments**. The failure count drops.
6. Type `How are sales doing this month?`
7. Type `Generate a report of failed UPI payments for last week`. The filters are already filled in. Download the CSV.
8. **Adaptation:** type `check money leaks`. It asks. Choose *Transaction investigation*. Type it again.
9. Pin one widget, hide another, then restore it.
10. Type `urgent: investigate failed payments`: fewer extras, compact, one step at a time.
11. Narrow the browser window or use phone emulation, then turn on high contrast.

## Tests

```bash
npm test
```

## Limitations (say these openly)

- All business data is **synthetic**, with one planted incident. Reroute, retry and notify are simulations.
- Intent detection is rule-based with simple learning, **not a language model**. It understands English
  phrases for four tasks and does not handle negation ("not sales").
- There is no login. A random ID in the browser separates preferences. Do not deploy it with real data
  without authentication.
- Demo data and actions are shared by everyone connected to the same server.

## Possible next steps

- Plug a language model in behind `detectIntent`, keeping the rules as a fallback.
- Add authentication and a real payments data source.
- Run a user study comparing task completion time against a static dashboard.

## Questions you may be asked

- **How is this different from responsive design?** Responsive design reacts to screen size. WebMorph
  also changes which components exist, their order, the navigation and the steps, based on the goal.
- **Why generate the layout on the server?** One source of truth, easy to test, and new modes are
  mostly catalog entries.
- **How does it learn?** Each confirmation adds +1 to the words you used for that intent; a rejected
  intent gets -1. Weights are limited to the range -4 to 4.
