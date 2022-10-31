# Statements
* Each card MUST have unique ID in set scope
* ID MAY be used for saving and sharing roasters
* Cards with same names, types, kinds, descriptions and contents MAY have different IDs in different sets
* ID SHOULD be as short as possible
# How it builds
`card_kind-wave_name-card_number`

1. `card_kind` MUST contains on of next values:

**Battle mode:**
* u (Uint)
* **Items**
  * rf (Rifle)
  * pi (Pistol)
  * hw (Heavy Weapon)
  * me (Melee)
  * mi (Mine)
  * tw (Thrown Weapon)
  * ar (Armor)
  * cl (Clothing)
  * pa (Power Armor)
  * al (Alcohol)
  * ch (Chem)
  * ed (Food and Drink)
  * jk (Junk)
  * md (Mods)
  * gr (Gear)
  * tr (Turret)
  * ss (Subsystem)
* h (Heroic)
* l (Leader)
* p (Perk)

**Story mode:**
* b (Boost)
* ev (Event)
* ex (Explore)
* d (Danger)
* s (Stranger)
* cr (Creature)
* q (Quest)

2. `wave_name` – The wave when card was added. MUST Contains at least one character and MUST NOT contain '-' character. Usually it SHOULD be a number form 1 to 99, but sometimes it MAY contains 0 or other symbols, include character.
3. `card_number` – The number on card by order. MUST Contains at least one number. MUST be in range from 1 to 99. SHOULD NOT contains leading zeros.