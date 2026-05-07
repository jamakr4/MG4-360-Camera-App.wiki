# MG4 Display — Technical specs

## Physical display
- Screen size: 10.25"
- Resolution: 1920×720px
- DPI: 160

## Effective working area for apps

The left side of the screen is permanently occupied by the SAIC icon bar (navigation, home, back, etc.). This bar is **142×720px** and cannot be overlaid by apps.

| | Width | Height |
|---|---|---|
| Full display | 1920px | 720px |
| Icon bar | 142px | 720px |
| **App working area** | **1778px** | **720px** |

⚠️ All layouts, dimension values, and GLSurfaceView sizes must be designed for **1778×720px**, not the full 1920×720px. Using full width will cause elements to be obscured by the icon bar.

## Emulator setup

To match the real MG4 display in Android Studio, create an AVD with:
- Resolution: **1778×720px**
- DPI: **160**
- Device type: Automotive

This ensures layouts render at the correct dimensions during development.