# Die Again Inspired Troll Game

A simple Android game inspired by "Die Again" where you must strategically die to progress through levels.

## Features

- **Tap to Move**: Tap adjacent grid squares to move your character
- **Multiple Hazards**: 3 moving hazards that reset when touched
- **Contextual Trolling**: Humorous messages that adapt to your performance
  - First death gets special messages
  - Proximity-based teasing when you're close to the goal
  - General taunts for repeated deaths
- **Visual Feedback**: 
  - Hazards flash when moving to new positions
  - Death counter displayed
  - Win screen with performance-based commentary
- **Sound Effects**: Troll sound plays with each taunt (requires audio file)

## Gameplay

1. Start at top-left corner (blue square)
2. Reach bottom-right corner (green square) to win
3. Avoid red hazard squares - touching them:
   - Increases death counter
   - Causes all hazards to move to new random positions
   - Triggers a trolling message and sound effect
   - Respawns you at the start position
4. Strategic dying is required to navigate around hazards

## Technical Details

- **Language**: Kotlin
- **Minimum SDK**: 21 (Android 5.0)
- **Target SDK**: 34 (Android 14)
- **Architecture**: Single Activity with custom View for game logic
- **Rendering**: Android Canvas API
- **Input**: Touch events converted to grid movement
- **Audio**: SoundPool for troll effects

## Files

- `app/src/main/java/com/example/diegame/GameView.kt` - Core game logic and rendering
- `app/src/main/java/com/example/diegame/MainActivity.kt` - Launcher activity
- `app/src/main/res/raw/troll_sound.ogg` - Placeholder for troll sound effect
- `app/src/main/AndroidManifest.xml` - Standard Android manifest

## Setup & Running

1. Replace `troll_sound.ogg` with an actual audio file (short .ogg recommended)
2. Open project in Android Studio
3. Build and run on emulator or device
4. Tap adjacent squares to move and avoid hazards

## Extending the Game

- Add more levels with different grid sizes or hazard patterns
- Implement hazard movement patterns (chasing, patrolling, etc.)
- Add power-ups or temporary invincibility
- Create level progression with increasing difficulty
- Add save/load functionality for best scores
- Implement different visual themes or character skins

## Notes

This is a minimal viable product demonstrating the core "die to progress" mechanic with trolling feedback. The game is fully functional but designed to be expanded upon for a Play Store release.
