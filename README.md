# Round Robin — the circle party game

Sit in a circle. Everyone gets **one free pass**. Go round-robin through the prompts —
if someone spends their pass, the group picks a harmless **dare** or a **bonus question**
instead. One phone, passed around.

**Play:** https://nygma-8.github.io/RoundRobin/ (or open `index.html` in any browser)

## Rules as built

| Rule | Where it lives |
|---|---|
| 18 prompts in 3 categories (Warm-Ups, Roasts & Hot Takes, Absurd Scenarios) | `BATCHES[0..2]` |
| One free pass per player | `players[].passes`, shown as ● / ○ |
| Pass → group chooses dare **or** bonus question | `#passchoice` → `draw()` / `BONUS[]` |
| Skip → mild funny dare | `#a-skip` → `DARES[]` |
| Round-robin turn order | `playerIdx` rotates after every resolved turn |
| Second batch for later in the night | `BATCHES[3..5]`, toggled by the batch chip |
| Most Likely To round (rapid-fire, everyone votes) | `MLT[]` + sequential voting + results bars |
| **Truth or Dare mode** (house rule: two truths max in a row — the third consecutive turn locks Truth and forces a dare) | `#tod` + `TRUTHS` / `TDARES`, per-player `truthStreak` |
| Spicy set (bolder truths & dares) | `SPICY_T` / `SPICY_D` behind the "Spicy set" chip |
| Trivia tie-breaker for refusing a dare | `TRIVIA[]` — right = off the hook, wrong = the dare stands |
| Team dares for pairs | `TEAM[]` — current player + next in the circle, named on the card |
| End-of-night summary + copy for the group chat | `#sum` (pass / dare / skip / truth / MLT columns) + clipboard |
| Circle survives a refresh | `localStorage.roundrobin` |

## Files

```
RoundRobin/
└── index.html    # the whole game — self-contained, no build step
```

Design language: warm cream + coral (the party sibling of Nearlink's slate/teal),
Bricolage Grotesque / DM Sans / JetBrains Mono. Mobile-first: the phone lives in the circle.

## Extending

- More prompts: append to `BATCHES` (a batch = 3 category sections × 6 prompts).
- More dares / bonus questions / MLT lines: append to `DARES` / `BONUS` / `MLT`.
- Everything is data — the engine reads it at render time.
