<p align="center">
  <img src="https://github.com/user-attachments/assets/44ee8453-91e0-4144-92bc-250cb8cfe2d1" width="120" alt="An Otter Time app icon: a pixel art rocket">
</p>

<h1 align="center">An Otter Time (and Again)</h1>

<p align="center">
  A game that teaches recursive functions, made for Apple's <strong>Swift Student Challenge 2024</strong>.<br>
  🏆 Swift Student Challenge 2024 winner
</p>

![Joy, the astronaut otter, waving next to a rocket on the launch pad](https://github.com/user-attachments/assets/c969fb98-9bfc-40fd-a588-9c30e1e26c82)

## About

**An Otter Time (and Again)** is an app playground that teaches the concept of recursive functions through a game.

It's 2050 and you are NASA's new space navigator. Your job is to fly a futuristic spaceship that runs on recursive instructions, overcoming challenges along the way, and keeping your captain, Joy the otter, happy at all costs.

I made it solo: code, script and pixel art illustrations.

▶️ [Watch the video](https://www.youtube.com/watch?v=FNJ-XY34Hrs) · 🎓 [WWDC Scholars profile](https://www.wwdcscholars.com/s/E7638444-5A03-437F-B131-A73470E48044/2024)

## How it works

### 1. The lesson

Before the simulation, Joy gives a short slide lesson about recursion:

- **What a function is:** one or more actions performed every time it's called, like a baker who frosts a cake every time she's asked to.
- **What makes it recursive:** after doing its job, the function calls itself, like a snake chasing its own tail.
- **The three rules** that keep a recursive function out of an infinite loop:
  1. A base case (a stopping condition)
  2. A call to itself
  3. Getting closer to the final result with every call

The rules are shown with a ball of yarn being wound up by a recursive `Wind Thread` function, one step at a time, until the ball is complete.

<p align="center">
  <img src="https://github.com/user-attachments/assets/88975b7f-ae73-4b7f-a946-83d3cf36e52a" width="340" alt="Joy explaining that NASA is studying intergalactic travel through recursive functions">
  <img src="https://github.com/user-attachments/assets/d12127ba-540e-4842-b506-b082185c1caf" width="340" alt="Instructions screen with arrows, the rocket, the goal star and a rock">
</p>

### 2. The simulation

- Build a sequence of up to **four arrows** (up, down, left, right) and press **SIMULATE**.
- The rocket runs the sequence, then **calls it again from wherever it stopped**, over and over.
- Reach the **star** to clear the level.
- The rocket's sensors stop it from moving into a **rock**: it simply stays in place for that step, which is what turns each level into a puzzle.
- You lose if the rocket leaves the map, or if it finishes a full run of the sequence back where that run started, because that means it's stuck in an infinite loop.

There are four levels, each with more rocks in the way.

The movement itself is written as a recursive function, so the game follows the same rules it teaches. The win condition is the base case, every step moves the rocket, and a full cycle that ends where it began is caught as an infinite loop (simplified from `GameScene.swift`):

```swift
func RecursionFunction(_ rocketPosition: CGPoint, recursionCounter: Int) {
    let desiredPosition = getDesiredPosition(moveSequence[recursionCounter], position: rocketPosition)

    if isPositionViable(desiredPosition) {
        rocket.run(SKAction.move(to: desiredPosition, duration: animationTime))
        DispatchQueue.main.asyncAfter(deadline: .now() + animationTime + 0.05) { [self] in
            if rocket.position == exit.position {
                won.toggle()                       // base case: reached the star
            } else if recursionCounter == moveSequence.count - 1 {
                if rocket.position == startPosition {
                    lost = true                    // a full cycle changed nothing: infinite loop
                } else {
                    startPosition = rocket.position
                    RecursionFunction(rocket.position, recursionCounter: 0)
                }
            } else {
                RecursionFunction(rocket.position, recursionCounter: recursionCounter + 1)
            }
        }
    } else {
        lost = true                                // left the map
    }
}
```

## Built with

- **Swift** and **SwiftUI** for the screens, dialogue and slide lesson
- **SpriteKit** for the simulation grid, the rocket and its animations
- **AVFoundation** for the soundtrack

## Running it

Requirements: iOS / iPadOS 16 or later. The experience is designed for **iPad in portrait**.

1. Clone the repository:
   ```bash
   git clone https://github.com/rinaldosbj/An-Otter-Time.git
   ```
2. Open `An Otter Universe.swiftpm` in **Swift Playgrounds** (iPad or Mac) or in **Xcode 14.3 or later**.
3. Run it on an iPad or on the iPad simulator.

## Project structure

| File | What it does |
|---|---|
| `MyApp.swift` | App entry point |
| `ContentView.swift` | Home screen with Play and Credits |
| `PositionView.swift` | Asks the player to hold the iPad in portrait |
| `GameView.swift` | Dialogue with Joy, the slide lesson and the level flow |
| `GameViewModel.swift` | Dialogue and level state |
| `GameModel.swift` | Dialogue text, level layouts (start, star and rocks) and grid sizes |
| `GameSceneView.swift` | Hosts the SpriteKit scene inside SwiftUI |
| `GameScene.swift` | Simulation: instruction input, recursive movement, win and lose |
| `GameScene+setup.swift`, `GameScene+infoSetup.swift` | Builds the grid, buttons and the in-game instructions panel |
| `SoundManager.swift` | Background music |
| `CreditsView.swift` | Credits |

## Credits

- **Code, script and illustrations:** Rinaldo Júnior
- **Music:** "Classical 1" by Jonny S., royalty free, from [Mixkit](https://mixkit.co)
- **Font:** [VT323](https://fonts.google.com/specimen/VT323) by Peter Hull, from Google Fonts

Made especially for Apple's WWDC Swift Student Challenge 2024.
