# Idleon Justice Solver

Tells you whether to approve, reject or dismiss each case in the Monument of Justice, the Legends of Idleon minigame.

**[Open the solver](https://algreion.github.io/justice-helper/)** (PC or phone)

![The characters of the Monument of Justice lined up in court](og.png)

## How to use it

1. On case 1, set your starting counters, or enter your monument hours to fill them in.
2. Pick who is in court, then their case. The gavel marks the best choice.
3. Pick what you did in the game. If luck decides the result, also pick what you got.

If a counter stops matching the game, correct it on the page. Joining midway works too: set the case number, your counters and any loans or deals.

## Features

- **Two goals:** as many chests as possible, or Little Timmy's ice cream achievement.
- **Undo and history:** go back to any earlier case.
- **Saving:** a refresh keeps your run. To keep it after closing the page, tick "Keep my run" in **Cases**. You can also export and import runs there.
- **Offline:** everything is in `index.html`, so you can download it and open it without a connection.

### Keyboard

| Key | Action |
| --- | --- |
| Letters and numbers | Search every case |
| `1` `2` `3` | Approve, reject, dismiss |
| `1` to `9` | Pick from a character's cases, or what luck gave you |
| `Enter` | First result, or the advised choice |
| `Esc` | One step back |
| `Ctrl` + `Z` | Undo |

## How it decides

The amounts in each case depend only on the case number, so the page can work them out. For each choice, it calculates where you would end up, averages over luck where needed, and picks the choice with the best expected result. The advice is the best bet on average, so a single run can still go badly.

Judging how good a position is takes a small neural network, trained with reinforcement learning (TD(λ)) on simulated games. It started out knowing nothing and improved by simulating thousands of games. There are two networks, one for chests and one for Timmy's ice cream achievement, with around 10k parameters each. Since they're so small, they can run just fine in the browser.

## Credits

Case data comes from the [Idleon wiki](https://idleon.wiki/wiki/The_Caverns/Glowshroom_Tunnels#Monument_Of_Justice). This is an unofficial fan project.

The code is under the [MIT License](LICENSE). The game and its art belong to their creator.

Congratulations on reading this far. Here's a cookie: 🍪