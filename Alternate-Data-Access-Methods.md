# Accessing the SQLite Database Directly

This page discusses alternate ways to extract the cards and review
data needed to generate the statistical reports. We chose to modify 
existing export programs to get the data, as that seemed the fastest
route to a functional program. However, the run-time is relatively
slow.

The run-time could be improved by following the suggestion in
the [Anki Manual](https://docs.ankiweb.net/stats.html#manual-analysis)
and accessing the SQLite database directly.

Note that Anki will lock the database when it uses it, so Anki
[must be closed](https://forums.ankiweb.net/t/sqlite-busy-on-database-access/4295)
before accessing the database externally. Similarly,
if you access the database externally and open Anki when the 
connection is open, you will get an error (or at least, we did
while testing).

The Anki documentation [warns against](https://addon-docs.ankiweb.net/the-anki-module.html)
directly writing to the database. However, in our case, only 
read access is required. We therefore strongly recommend opening
a read-only connection when connecting to the database. In the
code below, using `uri=True` with `?mode=ro` appended to the file name
will open the database read-only.

The SQLite database file is named `collection.anki2` in a directory
whose name is your Anki profile name (one database file per profile).
Refer to the [Anki Manual](https://docs.ankiweb.net/files.html#file-locations)
for the location of these profile directories.

Since we are already using `pandas` in our analysis program `stats.py`,
it seems logical to use it when extracting the data as well. We provide
code for extracting all the records from each table with the expectation
it will be easy to restrict to the necessary records using `pandas`.
However, users who only want to analyze a fraction of the records in
a large database may want to limit the records requested in the query.

```python
import sqlite3
import pandas as pd

con = sqlite3.connect("file:/path/to/my/TEST/collection.anki2?mode=ro", uri=True)

#Uncommenting this line should give an error.
#con.execute("CREATE TABLE test_readonly (test_col)")

df_col = pd.read_sql_query("select * from col", con)
df_revlog = pd.read_sql_query("select * from revlog", con)
df_cards = pd.read_sql_query("select * from cards", con)
df_decks = pd.read_sql_query("select * from decks", con)
df_config = pd.read_sql_query("select * from config", con)
df_deck_config = pd.read_sql_query("select * from deck_config", con)
# an automatic table created by SQLite that lists the DB objects
df_master = pd.read_sql_query("select * from sqlite_master", con)
con.close()

print(df_col)
# etc...
```
We intend to try to create working code over the next weekend or two using 
this method. We made an effort when writing the companion export program
to simply pass through each variable it receives from the Rust backend, so we
suspect at least half of the tables and figures will work with little effort.

The expected pain points when generating the tables and figures directly from the
database are:
- Deck configuration information is stored in a protocol buffer and will need to 
be deserialized (e.g., to get the FSRS parameters to calculate retrievability)
- Even once the FSRS parameters are obtained, the algorithm needs to be obtained
and implemented.
