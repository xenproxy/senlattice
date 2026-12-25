# senlattice

senlattice is a touch instrument for phones. The screen is a lattice (grid) of square cells. Each cell plays one note.

This is an unofficial fan app not made by hand. Neither LΛMPLIGHT nor Hojo Minori made it.

## How to use

### Install on an iPhone

1. Open the [app page](https://xenproxy.github.io/senlattice/) in Safari.
2. Select **Share**, then **Add to Home Screen**.
3. Open the app from the new icon while you are online. After that, it also works offline.

### Play

Touch a cell to play it. You can touch many cells at the same time.

The center cell is the tonic. Each step to the right adds the Host interval. Each step up adds the Guest interval.

### Open the menu

Touch the outline of the circle in the center and hold for 1 second. To close the menu, touch outside it.

| Control | Function |
|---|---|
| `!` | Sets the tonic frequency. You can type a number or a formula. |
| Quantization | Snaps dimension ratios to equal divisions of 1D (an "edo"). Type `0` for no quantization. |
| Three bars | Shows teleportable cells (see below). |
| Host, Guest | Set the dimension of each axis. |
| Definition chord | Records a new Definition chord. |
| Chevrons (bottom left) | Starts voicing mode. |
| Half circle (top left) | Changes between the dark theme and the light theme. |
| Ring (top right) | Toggles the Pitch Class Diagram. |

To leave a mode, touch the X or hold the circle.

The [Reference](#reference) section explains dimensions, colors, voicing, and the Pitch Class Diagram.

## Credits

All core concepts in senlattice come from two creators.

### LΛMPLIGHT

Website: <https://lamplight0.sakura.ne.jp/a/>

YouTube: <https://youtube.com/@l4mplight>

These concepts come from the Shasavistic music theory of LΛMPLIGHT:

- The tonic (written `!`)
- Dimensions, Host and Guest, and the Definition chord
- The root and the base note
- The cell lattice, with Guest in the upward direction
- [Voicing, with dots and chevrons](https://twitter.com/lamplight_music/status/2033834562854461589)
- The triangle, minus, and plus icons
- Quantization and teleportable cells
- Coloring lattice cells by function
- The hex values of the colors for the background and dimensions 1-5

### Hojo Minori (mino-ri)

Website: <https://mino-ri.github.io/>

YouTube: <https://youtube.com/@hojominori>

These concepts come from Hojo Minori:

- The [Pitch Class Diagram](https://mino-ri.github.io/music/pitch_class.html), with its muted notes and connection lines
- A color for each prime, with a hue angle that comes from the octave-reduced prime

### My interpretations

These parts are not exact statements of the original theory:

- **Host to the right:** LΛMPLIGHT only states that left and right are the second dimension, which is the Host dimension that LΛMPLIGHT actively uses. The rightward direction, and the use of other Host dimensions, are my extrapolation.
- **Octave reduction:** I made the results of my formula agree with the voicings on LΛMPLIGHT's website.
- **Lattice cell colors:** My two-row method is only an approximation to guess the functions in a set of pitches.

## Code

A large language model that worked as a coding agent wrote all of the code while I directed the design. The model made these contributions:

- The touch controls, which stop page movement and the press-and-hold menus of the phone
- A port of the color wheel generator that I supplied
- The soft start and end of each note
- The quantization method: it rounds each interval, then adds the intervals
- The search for the path with the fewest muted cells in the Pitch Class Diagram
- The pedal icon and the Home Screen icon
- Offline support
- The first proposals for many sizes and timings
- The first drafts of this README.md

## Reference

### Dimensions

Dimension *n* uses the *n*th prime number, *p*. The app divides *p* by 2 once or twice to make the interval smaller.

| Dimension | 2D | 3D | 4D | 5D |
|---|---|---|---|---|
| Ratio | 3/2 | 5/4 | 7/4 | 11/4 |

The list continues with more primes. Dimension 1D is known as the "octave".

### Colors and icons

The app reads the cells that you hold in pairs of rows, from the bottom. If the number of rows is odd, the top two pairs share a row. Empty rows also count.

- **White (dark gray-blue in the light theme):** the root, which is the leftmost cell in the lower row of a pair
- **Host color:** the other cells in the lower row
- **Guest color:** the cells in the upper row

If a cell has two possible colors, the lower dimension wins.

- **Triangle:** the base note (the lowest pitch)
- **Plus:** a root with no Host or Guest note of its own
- **Minus:** a muted note

### Definition chord

Hold these three cells for 1 second:

1. The center cell
2. The cell to its right
3. One cell in the row above

The app saves this shape. In this version, the shape does not change the colors.

### Voicing

A voicing sets the 1D positions that each note of a chord plays. Each 1D position is one octave higher or lower than the next. The central position is 0D. A voice is a position that plays.

1. Start voicing mode from the menu.
2. Hold a chord.
3. Move a finger up or down to move that note to a different 1D position.

To add or remove a voice of a note:

1. Tap the cell, then touch it again quickly. A square appears.
2. Move the square to a 1D position.
3. Lift your finger.

If you do not move the square, this mutes or unmutes the central position (0D).

The app uses the voicing only when you hold exactly the same cells. Small chord shapes at the bottom left show your saved voicings. To delete a voicing, set each note to play only its central position.

The **pedal button** works like the sustain pedal of a piano for easier voice editing. Tap it to switch it on or off.

| Mark | Meaning |
|---|---|
| Center disk | The note plays in its central position. |
| Center circle | The note does not play in its central position. |
| Chevron | The note plays in this higher or lower position. |
| Small dot | This position is silent. |

### Teleportable cells

Teleportable cells are other cells that play the same pitch or pitch class. A pitch class is a note in any 1D position.

This switch works only with Quantization. Swipe or hold and move your finger up or down on the three bars.

- **Top:** shows cells with the same pitch classes as the playing cells
- **Middle:** off
- **Bottom:** shows cells with the same exact pitch as the playing cells

### Pitch Class Diagram

The top of the ring is the tonic. Pitch rises clockwise, and one turn is one 1D interval. With Quantization, small dots show the steps.

- **Large dot:** a note that plays
- **Large dot with a ring:** the base note
- **Hollow dot:** a muted note
- **Colored line:** a Host or Guest interval between the notes of your chord
- **Thin line:** the missing path from the tonic to the chord
