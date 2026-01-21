# Interactive Starfield

An animated HTML5 canvas starfield simulation with real-time customizable controls.

## Features

- Animated stars flying through space toward the viewer
- Collapsible control panel with live adjustments
- Responsive design that adapts to window size

## Controls

| Control | Description | Range |
|---------|-------------|-------|
| **Trail Length** | How quickly star trails fade (lower = longer trails) | 0.01 - 0.5 |
| **Star Count** | Number of stars in the simulation | 50 - 2000 |
| **Star Speed** | How fast stars move toward the viewer | 0.5 - 20 |
| **Spawn Radius** | How spread out stars spawn from center | 50 - 800 |
| **Color Intensity** | Brightness/vibrance of the stars | 0.1 - 2.0 |
| **Star Color** | Color picker to change star color | Any color |

## Usage

1. Open `starfield.html` in a web browser
2. Use the control panel on the right to adjust settings
3. Click the × button to collapse the panel
4. Click "☰ Controls" to reopen it

## Technologies Used

- HTML5 Canvas
- Vanilla JavaScript
- CSS3 (with backdrop blur and transitions)

## How It Works

The starfield uses a 3D projection technique where each star has x, y, and z coordinates. Stars move along the z-axis toward the viewer, and their screen positions are calculated using perspective projection. Trails are created by drawing lines between the current and previous positions of each star.
