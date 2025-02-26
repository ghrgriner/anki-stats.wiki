# Rationale

Anki is flashcard software written in Python, Qt, Rust, Svelte,
and other languages. The software supports add-ons where users can 
include their own code or third-party code through a Python interface.
Python is a language commonly used in the data science field, while
Rust is less widely adopted.

The purpose of this repository and documentation is to: 

1. describe the statistics included in Anki in greater detail than
that provided by the application (e.g., to describe the analysis
population and methods used for each table), and 

2. provide Python code that generates similar output as the 
application reports, with the expectation that this will be 
an easier starting point for users who wish to create similar
reports than the Svelte and Rust code.

## Anki Statistical Reports
The table below lists the statistical reports generated in
Anki when the `Stats` button is clicked in the window
where the deck is selected.

| Title | Population | Comments |
|:------ | :--------- | :------- |
| Today | Reviews | Manual and Reschedules Excluded | 
| Future Due | Cards | Omits new cards (type=0), suspended cards (queue = -1), and buried cards due today (queue = -2 or -3) |
| Calendar | Reviews | Omits `Manual` and `Rescheduled` reviews. |  
| Reviews | Reviews | Same population as 'Calendar' figure |
| Card Counts | Cards | If 'excluding inactive' is checked, cards omitted when queue is -1, -2, or -3 (suspended, buried by the scheduler, or buried by the user) |
| Review Intervals | Cards | Type = `Review` or `Relearn` | 
| Card Stability | Cards | Stability is rounded to the nearest integer in the back-end [a] |
| Ease (non-FSRS decks) | Cards | |
| Difficulty (FSRS decks) | Cards | Type = `Review` or `Relearn` | 
| Retrievability | Cards | TBD, complicated |
| Hours | Reviews | Omit: `Filtered`, `Manual`, and `Rescheduled`. Not yet reproduced |
| Answer Buttons | Reviews | Omit: `Manual` and `Rescheduled`. `Learning`, `Relearning`, and `Filtered` are all counted in `Learning` bucket. `Review`: put in `Young` or `Mature` bucket based on whether `review.last_interval < 21`.
| Added | Cards | No exclusions | 
| True Retention | Reviews | `button_chosen > 0` (not rescheduled) and (not `Filtered` or `review.ease_factor != 0`) and (`Review` or `last_interval <= -86400` or `last_interval >= 1` |

[a] For other histograms, the variable is binned without rounding.

