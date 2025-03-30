This page is intended to provide a non-technical summary of how we set up
flashcards to learn a foreign language. Code is provided in this package
that implements the principles described here.

For the sake of concreteness, and for consistency with the example provided
in this package, we describe the situation where an English language speaker
is learning German.

# Input 
1. We have a flat input file that maps English word(s) or phrase(s)
to German word(s) or phrase(s). For the same of simplicity, we will only
mention word) in the remainder of this document, but this also applies
to phrases. The file has other fields that are described
here (TBD: add link).  From this file, we first generate two types of cards:

* **Card Type 1**: Cards where the prompt is in English and the answer is in German, and

* **Card Type 2**: Cards where the prompt is in German and the answer is in English

For both these previous card types, we also have prompts for related words,
expressions using the word, perhaps compounds words that include the base word.
We present these prompts and answers in a table, so we will refer to this as a
'table of expressions'.

For a given note (input row), we do not in general study both cards. Instead,
we assign each note a chapter that represents the order we are studying the
words. For the notes below some chapter cut-off that we define, we study the
cards with English on front, and above the cut-off, we study the cards with
German on front. We use a cut-off a little above the CEFR B1 level.

If there was a one-to-one relationship between German and
English word(s) and phrase(s), this file would be sufficient. However, there
are sometimes cases where there are many German synonyms for the same English
word. We want to be able to recognize these synonyms, but in many situations
we do not care about being able to produce them all. Therefore, we mark these
synonyms with a special character (e.g., '°' or '†'). The purpose for this
is twofold. First, when we study the card, we do not require ourselves to 
produce these words for the answer. We might try to do so anyway, but if we
fail, we don't count it wrong. Second, the example code will generate notes
for a third type of flashcard for these flagged words.

* **Card Type 3**: These cards have the German word on the front. The back
will be a German or English word, and perhaps additional information. However,
they will not have a table of expressions. 

This third type is generated automatically. We have a field where the definitions
of the German words can be stored, and we use shorthand, such as '4=2 (additional comment)'
to indicate that the answer for the fourth German word in the primary answer field
is the second German word in the same field. The additional comment is also automatically
placed on the backside of the card. We also allow the shorthand '4: definition and comment'
for the cases where we don't think any of the other German words in the primary answer field
would be a suitable definition for word 4.

The advantage of this approach is it is reusing information that is already on
**Card Type 1**. The disadvantages are that (1) we must be careful to update the definition
field when we add or remove words from the primary answer, (2) giving hints and providing
the table of expressions would be complicated and it is therefore not done.

This brings us to the last card type. This card type is created from a second input file.
The expectation is that a German word or phrase will be on the front, or perhaps a cloze
phrase. This input file has fields that support adding hints and a table of expressions.

* ** Card Type 4 **:  one note for every row in the additional input file.