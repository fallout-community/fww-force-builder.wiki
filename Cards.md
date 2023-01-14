This article contains information about cards, their kinds and structure.
## Icons on a card
## Images on a card
## Text formatting on a card
## Text semantic on a crd
## Card entities
### Unit card
```
{
    'id': string,                        // Mandatory, Template: "u-<wave_name>-<card_number>"
    'name': string,                      // Mandatory
    'cost': number,                      // Mandatory, value greater than 0
    'awareness': number,                 // Mandatory, enum (rulers)
    'speed': number,                     // Mandatory, enum (rulers)
    'charge': number,                    // Mandatory, enum (rulers)
    'faction_ids': [number]              // Id from factions in current set, Optional (Default:[])
    'unit_type': [number],               // Enum (Unit type), Optional (Default:0=None)
    'unit_type_icons': [number],         // Enum (Unit type), Optional (Default:0=None)
    'img': string,                       // Name of file with extension, Optional (Default:'')
    'unique': true                       // Optional (Default:false)
    'legendary': true                    // Optional (Default:false)
    'special:' {
        'sv': number,           // Optional (Default: 0)
        'sk': [number],         // Array of enums (icons), Optional (Default: []), max length: 4 items
        'pv': number,           // Optional (Default: 0)
        'pk': [number],         // Array of enums (icons), Optional (Default: []), max length: 4 items
        'ev': number,           // Optional (Default: 0)
        'ek': [number],         // Array of enums (icons), Optional (Default: []), max length: 4 items
        'cv': number,           // Optional (Default: 0)
        'ck': [number],         // Array of enums (icons), Optional (Default: []), max length: 4 items
        'iv': number,           // Optional (Default: 0)
        'ik': [number],         // Array of enums (icons), Optional (Default: []), max length: 4 items
        'av': number,           // Optional (Default: 0)
        'ak': [number],         // Array of enums (icons), Optional (Default: []), max length: 4 items
        'lv': number,           // Optional (Default: 0)
        'lk': [number]          // Array of enums (icons), Optional (Default: []), max length: 4 items
    },
    'armor': {
        'p': [number],    // first element: Phys.Armor Rating, second element: Phys.Strong Armor. Optional (Default: []), max length: 2 items, values greater than 0
        'e': [number],    // first element: En.Armor Rating, second element: En.Strong Armor. Optional (Default: []), max length: 2 items, values greater than 0
        'r': [number],    // first element: Rad.Armor Rating, second element: Rad.Strong Armor. Optional (Default: []), max length: 2 items, values greater than 0
    },
    'description': [string],     // Optional (Default:''), replaceable tags in {{number}}; each item - new bullet
    'icons': [number],           // Optional (Default:[]), Array of enums (icons), max length: 7; Items without awareness icon
    'free_cards': [strings],     // Optional (Default:[]), Array of unit id 
}
```
There is dividing card by kind. Card kind is combination of card's type (e.g. Item card) and subtype which represents by Icon in The Header (e.g. Pistol icon).

Some unit cards MAY have a special attribute - the type of unit: creature, robot, dog, synth. Cards that do not have a special type are of type 'no_type'. In future we can add one or more addition special types which have not representation in game, but needed for correct validation in fore builder e.g. Liberty Prime. This type has representation as icon in card header.

Some units MAY have override for icon. Now this icons override have no effect on validation and use only for during-the-game mechanics.

Some item cards MAY have limitations by unit type: robot, creature, dog, synth.


Some cards have limitations by unique: 'in force SHOULD be added only one unique card' (but there are exceptions). Card uniqueness validation is represented by the uniqueness dictionary. By default each item (Card name) with 'card_uniqueness': true flag added in dictionary as key, and in value put 1. Some cards MAY have a special description (MUST have a special attribute-tree: 'extends_uniqueness': { 'card_name ': number, 'card_name': number}) that can increase the value in the uniqueness dictionary. For example: 'NCR VETERAN RANGER' has the description: > Anti-Materiel Rifle and Ranger Sequoia used by Veteran Ranger are additional to Unique limit. Technically it represents with attribute-tree: 'extends_uniqueness': { 'Anti-Materiel Rifle': 1, 'Ranger Sequoia': 1}. It will add Anti-Materiel Rifle to uniqueness dictionary with value equals 1 if it was not already in the dictionary and for each NCR VETERAN RANGER will increase value from 1 to 2. The same thing will happen with a Ranger Sequoia. But this validation apply separately to each item and for each unit if item with same name included to the unit card.

Also there are special cards which cant be added to force:
* Reference cards – this cards represent fractions and sub-fractions and their rules.
* AI card – you can just open it from library or open from battle-state.

Each card has a cost, but few of then have 0 cost.

Each card has a header, which contains Name, background color and item. Also UI represent of header can contains special symbols: heroic, uniqueness, leadership, unit type (or limitations).
### Item card