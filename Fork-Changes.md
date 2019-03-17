A quick walk through of all changes with this fork and some information about them. 

_In Progress_

**Fixing 1.13 Swimming**

_Information:_ 1.13 Allows the player to toggle into swimming. When the player toggles their swim, they move positions similar to toggling elytra and the player can also move faster than previous versions. This aquatic update also included new blocks and entity's. Swimming near a dolphin gives the player the 'dolphins grace' effect, allowing them to move even faster. 

_The Issue:_ With the new swimming ability, it allows faster speeds. This faster speed is faster than the speed allowed by NoCheatPlus. Dolphins Grace allows an even faster speed, which NoCheatPlus thinks the player is speeding in water. The new blocks in 1.13 have not been added to NoCheatPlus's block list, therefore, it did not have any block flags. Without any block flags, NoCheatPlus does not have any information on how to handle these blocks.

_The Fix:_ The new swimming speed was fixed by raising the allowed speed for NoCheatPlus. Faster speeds also needed to be applied to different movements/transitions in water, such as allowing a faster vertical speed. Dolphins Grace effect was fixed by... (will be done later)