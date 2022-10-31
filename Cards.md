This article contains information about cards, their kinds and structure.

There is dividing card by kind. Card kind is combination of card's type (e.g. Item card) and subtype which represents by Icon in The Header (e.g. Pistol icon).

Some unit cards MAY have a special attribute - the type of unit: creature, robot, dog, synth. Cards that do not have a special type are of type 'no_type'. In future we can add one or more addition special types which have not representation in game, but needed for correct validation in fore builder e.g. Liberty Prime.
Some item cards MAY have limitations by unit type: robot, creature, dog, synth.

Some cards have limitations by unique: 'in force SHOULD be added only one unique card' (but there are exceptions). Card uniqueness validation is represented by the uniqueness dictionary. By default each item (Card name) with 'card_uniqueness': true flag added in dictionary as key, and in value put 1. Some cards MAY have a special description (MUST have a special attribute-tree: 'extends_uniqueness': { 'card_name ': number, 'card_name': number}) that can increase the value in the uniqueness dictionary. For example: 'NCR VETERAN RANGER' has the description: > Anti-Materiel Rifle and Ranger Sequoia used by Veteran Ranger are additional to Unique limit. Technically it represents with attribute-tree: 'extends_uniqueness': { 'Anti-Materiel Rifle': 1, 'Ranger Sequoia': 1}. It will add Anti-Materiel Rifle to uniqueness dictionary with value equals 1 if it was not already in the dictionary and for each NCR VETERAN RANGER will increase value from 1 to 2. The same thing will happen with a Ranger Sequoia. But this validation apply separately to each item and for each unit if item with same name included to the unit card.

Also there are special cards which cant be added to force:
* Reference cards – this cards represent fractions and sub-fractions and their rules.
* AI card – you can just open it from library or open from battle-state.

Each card has a cost, but few of then have 0 cost.

Each card has a header, which contains Name, background color and item. Also UI represent of header can contains special symbols: heroic, uniqueness, leadership, unit type (or limitations).