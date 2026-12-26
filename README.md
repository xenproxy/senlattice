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

Touch the tonic circle (the circle outline in the center) and hold for 1 second. A confirmation wedge shows your progress. To close the menu, touch outside it.

| Control | Function |
|---|---|
| `!` text box | Sets the tonic frequency. You can type a number or a formula. |
| Quantization text box | Snaps dimension ratios to equal divisions of 1D (an "edo"). Type `0` for no Quantization. |
| show teleports switch | Shows teleportable cells (see below). |
| Host, Guest | Set the dimension of each axis. |
| edit Definition chord button | Records a new Definition chord. |
| edit voicings button (bottom left) | Starts voicing mode. |
| theme toggle (top left) | Changes between the dark theme and the light theme. |
| diagram toggle (top right) | Shows or hides the Pitch Class Diagram. |

Each button at a screen edge also responds between the button and that edge.

To leave a mode, touch the close to menu button or hold the tonic circle.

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
- A color for each prime, with a hue angle that comes from the prime after 1D reduction

### My interpretations

These parts are not exact statements of the original theory:

- **Host to the right:** LΛMPLIGHT only states that left and right are the second dimension, which is the Host dimension that LΛMPLIGHT actively uses. The rightward direction using other Host intervals is my extrapolation.
- **1D reduction:** I made the results of my formula agree with the voicings on LΛMPLIGHT's website.
- **Lattice cell colors:** My two-row method is only an approximation to guess the functions in a set of pitches.

## Code

A large language model that worked as a coding agent wrote all of the code while I directed the design. The model made these contributions:

- The touch controls, which stop page movement and the press-and-hold menus of the phone
- A port of the color wheel generator that I supplied
- The soft start and end of each note
- The Quantization method: it rounds each dimension, then adds the results
- The search for the path with the fewest muted cells in the Pitch Class Diagram
- The sustain pedal icon and the Home Screen icon
- Offline support
- The first proposals for many sizes and timings
- The first drafts of this README.md

## Reference

### Dimensions

A **dimension** is a reduced prime ratio. It works in both directions: you can multiply by the ratio or divide by it. An **interval** is more general. It can combine dimensions, and it is mainly a ratio from 1 upward.

Dimension *n* uses the *n*th prime number, *p*. The app divides *p* by 2 once or twice to make the ratio smaller.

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

A confirmation wedge goes around the chord. The app saves this shape. In this version, the shape does not change the colors.

### Voicing

A voicing sets the 1D positions that each note of a chord plays. Each 1D position is 1D (one octave) higher or lower than the next. The central position is 0D. A voice is a position that plays.

1. Start voicing mode from the menu.
2. Hold a chord.
3. Move a finger up or down to move that note to a different 1D position.

To add or remove a voice of a note:

1. Tap the cell, then touch it again quickly. A square appears.
2. Move the square to a 1D position.
3. Lift your finger.

If you do not move the square, this mutes or unmutes the central position (0D).

The app uses the voicing only when you hold exactly the same cells. Your saved voicings show as small chord shapes at the bottom left. To delete a voicing, set each note to play only its central position.

The **sustain pedal button** works like the sustain pedal of a piano for easier voice editing. Tap it to turn sustain on or off. Or hold it, and sustain releases when you lift your finger.

| 1D position icon | Meaning |
|---|---|
| unmuted center (disk) | The note plays in its central position. |
| muted center (circle) | The note does not play in its central position. |
| unmuted chevron | The note plays in this higher or lower position. |
| muted dot | This position is silent. |

### Teleportable cells

Teleportable cells are other cells that play the same pitch or pitch class. A pitch class is a note in any 1D position.

The show teleports switch works only with Quantization. Swipe it, or hold it and move your finger up or down.

- **Top:** shows cells with the same pitch classes as the playing cells
- **Middle:** off
- **Bottom:** shows cells with the same exact pitch as the playing cells

### Pitch Class Diagram

The top of the ring is the tonic. Pitch rises clockwise, and one turn is 1D. With Quantization, small dots show the steps.

- **Large dot:** a note that plays
- **Large dot with a ring:** the base note
- **Small ring:** a muted note, or a note on the path to the base note
- **Colored line:** a Host or Guest interval between the notes of your chord
- **Thin line:** the missing path from the tonic to the base note

The app joins the tonic and all the notes of your chord with as few muted intervals as possible. Between equal paths from the tonic, it takes the lower dimension before the higher, and goes up before down
