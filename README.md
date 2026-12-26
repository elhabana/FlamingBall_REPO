# Flaming Ball

3D ball game made with **Unity 6**. Roll through a world of lava, collect all 32 points and get to the end before you run out of lives.

![Flaming Ball: a red ball surrounded by points, mushrooms and lava walls](docs/cover.jpg)

> The latest version of the game is in the [`Ramadecambios`](https://github.com/elhabana/FlamingBall_REPO/tree/Ramadecambios) branch.

## What it does

- **Collect to advance:** the points you pick up open the lava walls to the next area.
- **Three lives:** obstacles and falls cost you one, and you go back to the last area you reached.
- **Mushrooms:** each one gives you a shield that takes one hit for you.
- **Hardcore mode:** unlocked when you finish the game.
- **Timer:** the end screen shows how long you took.
- **Ball colours:** choose from six colours.

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | WASD | Left stick |
| Jump | Space | South button |
| Pause | Esc | |

## Code

All in [`Assets/Scripts`](https://github.com/elhabana/FlamingBall_REPO/tree/Ramadecambios/RollaBall_CristianRiveroLlacer/Assets/Scripts):

| Script | Role |
|---|---|
| [`PlayerController`](https://github.com/elhabana/FlamingBall_REPO/blob/Ramadecambios/RollaBall_CristianRiveroLlacer/Assets/Scripts/PlayerController.cs) | Movement, jump, lives and respawn |
| [`PlayerInteractor`](https://github.com/elhabana/FlamingBall_REPO/blob/Ramadecambios/RollaBall_CristianRiveroLlacer/Assets/Scripts/PlayerInteractor.cs) | Points, lava walls and timer |
| [`Mushroom`](https://github.com/elhabana/FlamingBall_REPO/blob/Ramadecambios/RollaBall_CristianRiveroLlacer/Assets/Scripts/Mushroom.cs) | Shield pickup |
| [`HardcoreMode`](https://github.com/elhabana/FlamingBall_REPO/blob/Ramadecambios/RollaBall_CristianRiveroLlacer/Assets/Scripts/HardcoreMode.cs) | Unlocks the hard mode |
| [`SceneManagement`](https://github.com/elhabana/FlamingBall_REPO/blob/Ramadecambios/RollaBall_CristianRiveroLlacer/Assets/Scripts/SceneManagement.cs) | Scene changes and final time |

## Open the project

1. Clone the branch with the game: `git clone -b Ramadecambios https://github.com/elhabana/FlamingBall_REPO.git`
2. Open the `RollaBall_CristianRiveroLlacer` folder with Unity **6000.0.49f1**.
3. Open `Assets/Scenes/Menu_SCNs/SCN_MainMenu.unity` and press Play.

## Credits

Academic project by [@elhabana](https://github.com/elhabana), [@BREADfox27](https://github.com/BREADfox27), [@LemonTrx-x](https://github.com/LemonTrx-x) and [@Maordel](https://github.com/Maordel).

It also uses third-party asset packs: Low Poly Mushrooms Pack, Decorative Plant Assets (Ultrasonic) and World Materials Free.
