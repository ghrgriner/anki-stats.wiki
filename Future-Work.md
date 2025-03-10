Not much work is planned in the future on this package.

- Add the card type to the `cards_df`. Here we mean the types defined in `Tools > Manage Note Types > Cards`
  in Anki, and not the `type` field in the `cards` database table which
  is already included as `cards_df.c_type`. This latter is what is described
  on the [Card Type](Card-Type) wiki page.
- Add interesting custom graphs as we create them.
- Improve the documentation by adding docstrings to
  function definitions.
- Update the `DECK_NAME` parameter to filter for
  exact matches and also the subdecks it is a parent of.