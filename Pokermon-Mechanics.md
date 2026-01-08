## Pokermon mechanics
### Ancient
A Joker with Ancient [Rank, Suit, Enhancement, Edition...] has an effect based on how many cards matching the Ancient are in the scoring hand.

### Drain
Drain removes sell value from cards. Depending on which card "drains", it might add the sell value to itself. A card with $1 or less of sell value can't be drained.

### Energizing
Energizing a Joker increases its Chips, Mult, XMult and $ values (not sell value!). Unless unlimited energy scaling is on, a Joker can only be energized a certain amount of times, which starts at 3 but can change during a game.

### Evolution
Some Pokémon Jokers can evolve through different conditions, changing the Joker's effect. Common evolutions methods are:
- After X rounds
- By using an item
- By scaling a value
- By having a certain type

Other conditions exists. Except in certain circumstances, an evolution only happens at the end of a round, even if the condition has been fulfilled much earlier.
Some Jokers can change form, which internally is no different than evolving.
#### Stages
A Joker is partially defined by its stage: Baby, Basic, One, Two, Mega or Other (non-Pokermon jokers are treated as "Other" by default). A Stage Two Joker is the evolution of a Stage One which itself is the evolution of a Basic, which itself can be the evolution of a Baby. Mega is a special stage used by Mega Evolutions. Some cards care about a Joker's stage.

#### Baby
A Baby Joker gets debuffed when playing a hand, unless it's the rightmost Joker or it only has Baby Jokers on its right. It also usually comes with XMult < 1, and evolves quickly. A debuffed Joker doesn't progress its rounds, so you need to keep a Baby on the right for it to evolve.

### Foresight card area
Foresight is a new card area displayed above the deck. It shows the cards at the top of the deck. The amount of cards to display is defined in `G.GAME.scry_amount`. The card area itself is `G.scry_view`. You can access its cards, like any other card area, by using `G.scry_view.cards`. Some cards increase its size, and some cards use it for calculation.

### Holding
A Joker with Holding generates the Holding card when it is acquired, if there's room.

### Nature
A Nature is an element or set of elements (rank, suits, types, whatever you want really) randomly picked when the Joker is created, that'll be use to determine the Joker's behavior.

A Nature is stored under `ability.extra.targets`, with each element being a table
  - a Rank nature is defined as `{value = "Ace", id = 14}`
  - a Suit nature is defined as `{suit = Spades}`
  - a Type nature is defined as `{type = Colorless}`
  - You can define yourself other kinds of natures, though they might not be compatible with everything

A Joker with a Nature has a `set_nature(self,card)` function used to calculate its Nature.

### Type
Pokémon Jokers start with a type. Types can be used for different interactions. Through varied methods, it is possible to give a Joker a Type sticker, changing its type or giving it one if it had none.

### Volatile
A Volatile ability is an ability that triggers when the Joker is the leftmost or rightmost one, ignoring other Volatile jokers. A Volatile Joker must have `volatile = true` set.
