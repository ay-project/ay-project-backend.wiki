The CLI UI uses a limited range of commands presented here.

### Connection 
Connect as a user

`connect username <password> `

### Game starting
Ask matchmaking to find a match using the given deck

`start-game deck_id`

### Card swaping
Swap the given cards, can only be done once as the first command of a game

`swap-cards <id1> <id2> <id3> <id4>`

### Playing a card
Plays a given card on the given index, spells also require an index (any). An optional target can be given

`play-card card_from_hand_uid board_index <target_id/local/adversary>`

### Attacking with a card
Attack a card using one of your creature cards. -1 will attack the opponent directly

`attack attacker_uid defender_uid/-1`

### Ending a turn
End your current turn, giving control to the adversary

`end-turn`

### Using hero power
Use your hero power. Some hero powers require targets, others do not.

`hero-power <target_id/local/adversary>`


***

```
Legend
<...> optional parameter
.../.../... multiple possible values parameters
```