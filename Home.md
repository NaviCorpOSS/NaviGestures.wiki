# NaviGestures - Usage and Settings

This page explains how to use NaviGestures and how each setting works.

## Basic usage

1. Hold the configured trigger mouse button (default: right button).
2. Move the mouse to draw a direction pattern.
3. Release the trigger button to run the matching action.
4. For OSes that support a right-click context menu, use a right double-click to show it.

Direction tokens used by gesture mappings:

- `U` up
- `D` down
- `L` left
- `R` right
- `UL`, `UR`, `DL`, `DR` diagonals

Examples:

- `D U`
- `UR`
- `D,R`

## Middle-rock usage

NaviGestures supports middle-rock actions for left and right.

- Middle + left rock -> `Middle-rock left action`
- Middle + right rock -> `Middle-rock right action`

On some hardware/Wayland setups, middle-rock is emitted as horizontal wheel tilt events instead of mouse button presses. NaviGestures supports this and maps tilt left/right to the same middle-rock actions.

## Default gesture mappings

- Reload page: `D U`
- Close tab: `D R`
- Go forward: `R`
- Go back: `L`
- Open new tab: `UR`
- All other actions: unassigned by default

## Available actions

- Reload page
- Close tab
- Go forward
- Go back
- Open new tab
- Zoom in
- Zoom out
- Scroll left
- Scroll right
- Toggle maximize window
- Maximize window
- Minimize window
- Toggle fullscreen

## Settings reference

### Gesture mappings

Each action has a text field where you define the gesture path using direction tokens.

- Invalid tokens are ignored.
- If no valid tokens remain, NaviGestures falls back to that action's default gesture.

### Movement threshold (px)

Minimum distance for a segment to be counted as a direction.

- Range: `8` to `80`
- Default: `18`

### Inaccuracy tolerance (deg)

Allowed angular deviation when matching observed direction vs expected direction.

- Range: `10` to `85`
- Default: `50`

### Trail color

Color of the on-screen gesture trail.

- Accepts short and full hex forms (`#abc` and `#aabbcc`)
- Default: `#24a1ff`

### Trail width (px)

Stroke width for the gesture trail.

- Range: `1` to `16`
- Default: `3`

### Trigger mouse button

Mouse button used to start tracking gestures.

- Options: right, middle
- Default: right

### Required modifier key

Optional modifier that must be held while starting the gesture.

- Options: unset, alt/meta, shift, ctrl
- Default: unset

### Middle-rock left/right action

Actions fired by middle-rock left and right input (including wheel-tilt fallback).

- Default left: Go back
- Default right: Go forward

### Show debug log window

Shows an on-page debug panel with gesture traces, matching decisions, and action events.

- Default: disabled

## Notes and behavior details

- If a gesture path can no longer match any configured action, the trail turns red and the gesture is rejected on release.
- Right-click context menu is suppressed during recognized gesture interaction to avoid accidental menu popups.
- Some actions may be unavailable on restricted pages or when browser APIs block the operation.
