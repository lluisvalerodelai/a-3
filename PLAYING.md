# Echo Escape

The campaign has ten chambers. The first four teach the controls and echo mechanics. The last six are full puzzles.

Restart any game session that was already running before these changes. Use **Chambers** in the top right to start a particular puzzle. Choosing a chamber clears the current recordings; opening the picker pauses the game and timer.

## Controls

- A and D: move.
- Space: jump.
- E: pick up or release a crate.
- Left mouse: shoot toward the pointer.
- Right mouse: throw toward the pointer.
- 1, 2, 3: select a recording slot. Press a committed slot twice to begin replacing it.
- C: commit the current recording and restart with its echo.
- X: clear the selected slot.
- R: restart the attempt, keeping committed recordings.
- Escape: pause or resume.
- M: toggle sound.
- Enter after clearing a chamber: continue.

After committing all three slots, the live player can still act without making a fourth recording. Finished echoes stay physical. Replacing a slot leaves the old recording active until the replacement is committed; clear the slot first when that old body would interfere.

## Campaign order

1. Movement and jumping
2. Pressure plates and echo recording
3. Carrying and throwing crates
4. Aiming and shooting
5. Same Walk, Different Floor
6. Repossession
7. A Shot into Tomorrow
8. The Door That Must Close
9. Delete the Ladder
10. The Last Rehearsal

The [level guide](NEW_PUZZLE_LEVELS.md) has maps and solutions. Look up the puzzles by name.

## Verification

Run the checks from this directory:

```sh
python3 tests/run_all.py
```

The suite includes complete input-driven solutions for all ten campaign chambers. Each of the six puzzles replays its solution twice from reset and checks that its echoes survive and finish their recordings.

The chamber scenes remain normal, editable Godot assets. The checks use the existing controller, interactions, memory bank, and chamber runner.
