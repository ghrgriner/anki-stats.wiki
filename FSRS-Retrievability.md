This page discusses the various ways FSRS retrievability is presented or made available in Anki.
As noted below, the values calculated differ in three cases. We mention on this page only the
differences.

* In the statistics window: for cards not meeting (`CardQueue::DayLearn` or `CardQueue::Review` or (`CardType::Review` and card is buried or suspended)), the days elapsed is set to zero and 
retrievability is therefore 100%. We think it is likely this is an unintended bug as it occurs
by calling the same function as the second bullet but with the start of the next day set to 0
(i.e., January 1, 1970).

* In the browser: for the cards mentioned in the previous bullet, the difference in seconds is
calculated based between the start of the next day (today or tomorrow at the rollover hour)
and the timestamp indicating when the card is due (from the `odue` or `due` variable) and then
rounded down to the nearest day.

* By calling `col.card_stats()`: here the time since last review is obtained by finding the
  last review where: `ease` is between 1 and 4 and (not `ReviewKind::Filtered`) and `factor != 0`.
  The difference between this and the start of the next day (today or tomorrow at the rollover hour)
  is then calculated as in the previous bullet. The first two cases are [intentionally](https://forums.ankiweb.net/t/bug-retrievability-in-browser-doesnt-match-retrievability-in-stats-histogram/56547/3)
different from the third to avoid the performance penalty of accessing the `revlog` table for thousands
  of cards.