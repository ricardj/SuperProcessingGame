# SuperProcessingGame

A university coursework game (2020) built with **Processing**, featuring webcam-based motion interaction inspired by EyeToy. Players trigger four on-screen corner buttons via live video capture across timed gameplay and sequence modes.

## Key Components

- **Main Sketch** (`SuperProcessingGame.pde`): Initializes a `640x360` window and 30 FPS webcam capture (`processing.video.Capture`), manages scenes (`StartScene`, `GameScene`, `SequenceScene`, `EndScene`), creates four corner EyeToy buttons, and dispatches keyboard and capture events.
- **Webcam Button Engine** (`EyeToyEngine.pde`, `EyeToyButton.pde`, `EyeToyListener.pde`): Processes incoming video frames and triggers listener callbacks when motion activates any of the four corner buttons (`upLeft`, `downLeft`, `upRight`, `downRight`).
- **Gameplay & Sequence Logic** (`GameManager.pde`, `SequenceManager.pde`, `Note.pde`): Implements score tracking, note/button targets, and sequence-based gameplay listening to `EyeToyButton` events.
- **Scenes & Audio** (`StartScene.pde`, `EndScene.pde`, `MusicManager.pde`): Start and end screen rendering with keyboard navigation, plus a `MusicManager` class using `processing.sound` (note: audio playback calls in `SuperProcessingGame.pde` are currently commented out).

## Project Structure

```text
SuperProcessingGame/
├── SuperProcessingGame.pde   # Entry point, setup(), draw(), captureEvent(), keyPressed()
├── EyeToyEngine.pde          # Webcam motion detection engine
├── EyeToyButton.pde          # Interactive corner button definition
├── EyeToyListener.pde        # Listener interface for button triggers
├── GameManager.pde           # Standard game mode manager
├── SequenceManager.pde       # Sequence mode manager
├── MusicManager.pde          # Music playback helper
├── Note.pde                  # Note/target entity
├── StartScene.pde            # Start screen
├── EndScene.pde              # End/score screen
└── data/                     # Button sprites (Boton*.png) and Gamegirl.ttf font
```

## Requirements & Tech Stack

- **Processing** (Processing 3 / 4 IDE)
- **Processing Libraries**:
  - `Video` (`processing.video.*`)
  - `Sound` (`processing.sound.*`)
- **Hardware**: A working webcam

## How to Run

1. Install the [Processing IDE](https://processing.org/).
2. Install the **Video** and **Sound** libraries via **Sketch → Import Library → Add Library...**
3. Clone this repository into a folder named `SuperProcessingGame`.
4. Open `SuperProcessingGame.pde` in Processing, connect a webcam, and press **Run**.
