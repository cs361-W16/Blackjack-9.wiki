## Initial Deal
**Card:** As a user, I want to be able to have the initial deal happen when the hand starts.

**Conversation:**

-When the hand is started, the dealer and the player should each be dealt 2 cards

-The player should be dealt 2 face up cards

-The dealer should be dealt 1 face down card and 1 face up card

**Confirmation:** When the hand starts and the initial deal happens, there should be 2 face up cards on the player's side and a face up and face down card on the dealer's side.

## Hit, Stay, Double Down, and Split
**Card:** As a user, I want to be able to hit, stay, double down, or split during my turn so that I can play blackjack by the correct rules

**Conversation:**

-If the player's cards add up to less than 21, they can choose to hit, receiving another card from the dealer. If this causes their total to exceed 21, they bust and lose the hand

-If the player decides to stay, they are dealt no more cards and their turn is over for this hand

-If the player decides to double down, they double their bet, receive a new card from the dealer, and stay. If this causes their total to exceed 21, they lose the hand

-If the player has 2 cards of the same value, they can choose to split, turning their hand into 2 separate hands which they play separately. The player must pay another ante for the new hand

**Confirmation:** Upon selecting the hit, stay, double down, or split options, the correct blackjack rules are followed as described.

## Dealer Rules
**Card:** As a user, I want the dealer to follow the proper dealer rules while playing blackjack so that I as the player can properly compete with them.

**Conversation:**

-When the player is done with their turn, the dealer should show all their cards

-The dealer should then add up their cards, counting Aces as 11 unless this causes them to bust

-If the dealers total is less than 17, they should hit

-If the dealers total is 17 or more, they should stay

-The dealer cannot split or bet or take actions based on the player's turn

-If the dealer's total exceeds 21, they bust and the player wins

-If at the end of the hand the player has a greater total than the dealer, but not greater than 21, the player wins

-If the dealer and the player end on the same total, the money stays and the next hand starts

**Confirmation:** Once the player's turn ends, the dealer should automatically follow the blackjack dealer rules correctly as described.

## Initial Bet
**Card:** As a user, I want each hand of blackjack to start with an initial bet, or ante, from the players so that the pot always starts with money in it.

**Conversation:**

-The player should start with $100. The dealer's money is unknown and assumed to be unlimited

-The player starts each hand by automatically betting $2. This is the ante

**Confirmation:** At the start of each hand, the pot should increase by $2 automatically, while the player's money should decrease by $2 automatically, indicating that the initial bet was successfully made. 