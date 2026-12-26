# How OPTIMA / LOCATE Works

Deciding *"where should we put this facility?"* depends on what you mean by **best**. OPTIMA / LOCATE compares three classic operations-research objectives on the exact same inputs so teams can see the trade-off instead of guessing.

| Objective | Plain-Language Question | Trade-Off | Synthetic Winner (p=1) |
| --- | --- | --- | --- |
| **p-median** | How do we minimize **total/average** weighted travel distance? | Efficient overall, but a distant district may travel farther. | **Site A** |
| **p-center** | How do we protect the **worst-served / farthest** district? | Fairer worst-case guarantee, often slightly higher total travel. | **Site B** |
| **Maximal Covering** | How do we cover the **most demand within threshold T** (e.g., 4 units)? | Strong inside the threshold; always exposes uncovered demand honestly. | **Site A** (2 of 3 districts) |

## Core Principle

- **The optimization solver (HiGHS) is the numerical source of truth.** AI may help gather requirements and explain results in plain language, never invent distances, feasibility, or objective values.
- **Ease of use comes first.** Visual maps and minimal-screen workflows help real teams make and act on decisions instead of reverting to texts and spreadsheets.

*All Rights Reserved. Synthetic data only.*
