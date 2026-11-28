# Intro Text

**Editor class:** `MEH_ModuleIntroText`

Displays a formatted title, subtitle and additional intro text.

## Setup

Set the three text fields, font, size and color. A synchronized trigger can delay presentation.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Title | First line in sequence | `Altis` |
| Title Font | Font of the first line of the cinematic. | `4` |
| Title Font Size | Size of the first line of the cinematic. | `1` |
| Title Font Color | Color of the first line of the cinematic. | `0` |
| Subtitle | Second line in sequence | `Pyrgos Military Base` |
| Subtitle Font | Font of the second line of the cinematic. | `6` |
| Subtitle Font Size | Size of the second line of the cinematic. | `0.7` |
| Subtitle Font Color | Color of the second line of the cinematic. | `0` |
| Additional Line | Additional line in sequence | `2 Hours Before Operation` |
| Additional Font | Font of the third line of the cinematic. | `6` |
| Additional Font Size | Size of the third line of the cinematic. | `0.5` |
| Additional Font Color | Color of the third line of the cinematic. | `0` |

## Module properties

- `isGlobal = 1`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
