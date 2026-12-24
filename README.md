# Two-seat cars in Fallout: New Vegas split screen

[The Frontier](https://www.nexusmods.com/newvegas/mods/68009) is a huge New Vegas mod with cars you can drive, but only one player can use them. I got them working in [NVForever](https://github.com/LootJunkieAzza/NVForever) split screen, so both players can ride in the same car and either one can drive.

This repo explains how it works and has the new scripts I made for it. **It isn't a mod you can install.** The car models and the original driving scripts belong to The Frontier's team, so they aren't here.

## What it does

- Car keys in the Pip-Boy call one of seven cars, put it away, or bring it back to you.
- Either player can get in and drive. The other one can ride along.
- When the driver gets out, the passenger takes the wheel.

## The problem

NVForever is a fan-made rebuild of the New Vegas engine. In split screen it runs two copies of the game. Player 1's copy is the host, and it owns everything in the world, including the car. Player 2's copy is a guest. If a script on the guest moves the car, the host puts it right back.

Mod scripts can't send messages between the two copies either. So player 2's game had no way to know who was driving, and player 1's game had no way to know player 2 wanted to.

## How the two games talk

I used things the game already shares between the copies.

| From | Signal | Meaning |
|---|---|---|
| Player 1's game | The car's lock level is 11 | Player 1 is driving |
| Player 1's game | The car's lock level is 12 | Player 2 is driving |
| Player 2's game | Player 2 floats 30 units up in the middle of the car | Player 2 is taking the wheel or giving it back |

Nobody picks a lock on a car, so the lock level is a free number that both games can see.

The other direction was harder. Player 1's game knows where player 2 is, but it can't see their button presses. Nobody on foot floats in the middle of a car, though, so that works as a signal that can't happen by accident.

## Riding along

The car's position only reaches player 2's game about ten times a second, so the real car would look choppy. On the passenger's screen, the script hides it and shows a copy that moves smoothly instead.

## Player 2 driving

Player 2's own game runs the driving and draws the car around them, so their steering has no lag. Player 1's game puts the real car wherever player 2 goes.

## Things I learned

- Use `GameGetSecondsPassed`, not `GetSecondsPassed`. NVForever counts the second one in steps of 1/64 of a second, which made the car shake.
- Don't lock the movement controls while someone is in the car. That hides the compass and health bar. Calling `SetPlayerMovementFlags 0` every frame stops them from walking and keeps the HUD.
- `GetFormRefs` takes about 50 ms per call here, so keep it out of anything that runs every frame.

## Files

- [`NFCarMateScript.txt`](NFCarMateScript.txt): the keys, riding, player 2 driving, and handing over the wheel
- [`NFCarHoldFn.txt`](NFCarHoldFn.txt): stops the player from fighting or crouching in the car

I made this for NVForever 0.9.2 with Tale of Two Wastelands. I haven't tried it on newer versions.

## Credits

- **The Frontier's team** made the cars.
- **NVForever** is by LootJunkieAzza and its contributors.

Made by Jacob Borton with assistance from Claude.
