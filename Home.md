## Statuses
In `res://resources/statuses/`

To create a status you need : 
1. A text for the tooltip formatted with [BBcode](https://docs.godotengine.org/en/stable/tutorials/ui/bbcode_in_richtextlabel.html)
2. A textual unique identifier ("Spike", "Restrained", "Enrage")
3. An icon (16x16 px)
4. If needed connect to the `Events.player_turn_ended` signal to decrease stacks on player turn ending

## Effects
In `res://effects/`

Effects are the building blocks of a card. If the effect you want doesn't already exist, you have to create it first.
If used by an enemy, you will need an icon for the intent (16x16 px). 

## Card
You have to create 2 files :
1. Script (.gd in `res://characters/warrior/cards/rewards/`) :
    Here you assemble the effects in an array and use them in the `apply_effects` function.
2. Resource (.tres in `res://characters/warrior/cards/rewards/`) :
    Copy another card resource and replace the script attached to it and other data in the editor.

## Help with testing
* Change `wave_max` to limit the number of waves per stages (`scenes\battle\enemy_spawner.gd` in the `_ready()` function)
* Add newly created cards cards to the `characters\warrior\warrior_starting_deck.tres` Resource to have them in the deck at the start