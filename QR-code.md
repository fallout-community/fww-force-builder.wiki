# Statements
* QR-code MUST contains [mobile-deep-link](https://en.wikipedia.org/wiki/Mobile_deep_linking) to specified roster
* QR-code MUST contains whole roster
* QR-code must be recognized and displayed on any device in the same way or not displayed at all
* The application should ask the user what to do when opens deep-link. Add new, update existing or add to specified battle

# Structure
## Example
`fwwForceBuilder://roster_uuid$roster_name$set_uuid$fraction+card_id*2<included_card_id*3<mod_card_id+card_id<included_card_id<mod_card_id!<mod_card_id!!<included_card_id+...`
## What it meaning
* Roster:
  - UUID
  - Name
  - Fraction
  - Set UUID
  - Cards:
    + Card 1 (Count=2)
      + Included:
        * Card 2 + included card. (Count=3, Total=6)  _Each of the three cards contains included card. i.e. Total count of included card on this level is: 2*3=6_
    + Card 3
      + Included:
        * Card 4 + included card + included card
        * Card 5

### Delimiters
* `$` – delimiter for meta data
* `*` – delimiter for show card count. MUST be afteer card_id which to be multiplied. Multiplier will be applied for whole card, include mods and e.t.c.
* `<` – delimiter for including one card to other. Right part will be include to left part. MAY be used few times for N-tier tree structure
* `!` – delimiter for to stop including-sequence. Shows that next element will not be included to left.
* `+` – delimiter for show that starts new card.
### Placeholders
* `fwwForceBuilder://` - deep link prefix
* `roster_uuid` – unique roster identifier. It helps update existing roster
* `roster_name` - Just for convenience
* `set_uuid` – unique set identifier for which the roster is builded
* `fraction` – fraction name which used in set
* `card_id` – card identifier.  See [here](https://github.com/fallout-community/fww-force-builder/wiki/IDs-for-cards)
* `included_card_id` – same that above, but shows card which included to other card.