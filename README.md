![Pixel art of a cargo ship and cranes at sunset](harbour.png)

# Hi, I'm Mahfuzur

I'm learning **C# and Unity** to explore gameplay programming and simulation. I like working out how a small change in the rules affects the choices a player makes.

## One loading bay, two drivers

*A design exercise for the Kotka Port Simulator*

The first truck has just left the bay. Truck B has waited five minutes and needs five minutes to unload. Truck C has waited two minutes and needs only two to unload. Who goes next?

| Player's choice | B's total wait | C's total wait | Combined wait |
| --- | ---: | ---: | ---: |
| First arrival (B) | 5 min | 7 min | 12 min |
| Shorter job (C) | 7 min | 2 min | 9 min |

Sending C first saves three minutes overall, but B's driver waits two minutes longer. I'd show both drivers' waits alongside the score and test whether that changes the player's next decision.

## Finding your way around

I use `learn-` for guided exercises and `tool-` for utilities. For original projects, my goal is to show the playable result, the rules behind it and how I tested them.
