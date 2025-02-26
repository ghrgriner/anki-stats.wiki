# Relevant Data Structures

## Anki Database Structure 

The data for an Anki collection is stored in a sqllite database.

Relatively complete documentation of the Anki schema is available 
elsewhere on the web at:

- https://github.com/ankidroid/Anki-Android/wiki/Database-Structure

which was based on the work of Shawn A Williams at:

- https://gist.github.com/sartak/3921255

We will not duplicate the above documentation here.
However, note the above documentation is not up-to-date.
For example, the page above states that `cards.data` is unused,
but this field is now a string in JSON format containing information
about the FSRS scheduler.

User information and (sometimes) technical information is also
available in the [Anki Manual](https://docs.ankiweb.net/).

## Cards 

# Anki Statistical Reports

The table below lists the statistical reports generated in
Anki when the `Stats` button is clicked in the window
where the deck is selected.

| Title | Population | Comments |
|:------ | :--------- | :------- |
| Today | Reviews | Omits `Manual` and `Rescheduled` reviews. | 
| Future Due | Cards | Omits new cards (type=0), suspended cards (queue = -1), and buried cards due today (queue = -2 or -3) [a] |
| Calendar | Reviews | Omits `Manual` and `Rescheduled` reviews. |  
| Reviews | Reviews | Same population as 'Calendar' figure |
| Card Counts | Cards | If 'excluding inactive' is checked, cards omitted when queue is -1, -2, or -3 (suspended, buried by the scheduler, or buried by the user) |
| Review Intervals | Cards | Type = `Review` or `Relearn` | 
| Card Stability | Cards | Stability is rounded to the nearest integer in the back-end before binning. [b] |
| Ease (non-FSRS decks) | Cards | |
| Difficulty (FSRS decks) | Cards | Type = `Review` or `Relearn` | 
| Retrievability | Cards | TBD, complicated |
| Hours | Reviews | Omits `Filtered`, `Manual`, and `Rescheduled` reviews. Not yet reproduced |
| Answer Buttons | Reviews | Omits `Manual` and `Rescheduled` reviews. `Learning`, `Relearning`, and `Filtered` reviews are all counted in the `Learning` bucket, while `Review` reviews (i.e., reviews of cards of type `Review`) are counted in the `Young` or `Mature` bucket based on whether `review.last_interval < 21`.
| Added | Cards | No exclusions | 
| True Retention | Reviews | `button_chosen > 0` (not rescheduled) and (not `Filtered` or `review.ease_factor != 0`) and (`Review` or `last_interval <= -86400` or `last_interval >= 1` |

[a] Previously, new cards were also excluded using `queue`, so that it was sufficient to exclude when `queue <= 0`. It's not clear to me why it was necessary to change the exclusion to use `type`.

[b] This is unusual. For other histograms in the report, the variable is binned without rounding.
