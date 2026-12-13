# CYD printer corner mount

A tilting case for the ESP32-2432S028R ("Cheap Yellow Display"). It goes on the upper-right front
corner of an X1C or H3C, across from the stock screen. The hinge follows the stock screens: a
barrel across the middle of the case's back, on a short neck, turning between two round end caps
on the base. The barrel is its own part, screwed to the case back, so every part prints without
supports.

The barrel and end caps sit 6 mm inside the case outline. The base plate is just inside it too.
Looking at the display, you see the case and not the hinge. Swing the bottom out to tilt the
display up toward you.

![hinge from below](preview-hinge.png)

![preview](preview.png)

## Parts

| File | What it is |
|---|---|
| `cyd-bezel.stl` | Front bezel. The window frames the LCD's lit area, and four posts clamp the board at its corner holes. |
| `cyd-back-shell.stl` | Back shell. It has four standoffs with heat-set inserts, a USB slot in the right end and three screw holes down the middle of the floor for the hinge. |
| `cyd-hinge.stl` | Hinge: the barrel on a short neck, with a 20 mm flange that screws flat to the case back. It has an insert in each barrel end for the hinge screws and three more in the flange. |
| `cyd-tilt-base.stl` | Base: an 86.6 × 50.6 mm plate, 2 mm inside the case outline, with two round end caps that hold the barrel. Tape the whole plate to the printer with VHB. |
| `cyd-tilt-mount.3mf` | All four parts on one 256 mm plate (X1C, H2, H3C), each already lying in its print orientation. Open it in Bambu Studio and slice. |
| `cyd-tilt-mount.step` | All four parts in the assembled position |
| `cyd-tilt-mount.sc` | Editable SolidCraft design |
| `knuckle-v3/`, `slide-in-v2/`, `wedge-v1/` | Earlier versions (v3: same case, two short knuckles instead of the barrel) |

## Hardware

All threads are M3, and every threaded joint goes into a brass heat-set insert, never into plastic.

| Qty | Part | Used for |
|---|---|---|
| 9 | M3 heat-set inserts, standard size: 5.7 mm long, 4.6 mm OD, for a 4.0 mm hole | 4 in the back-shell standoffs, 1 in each end of the barrel, 3 in the hinge flange |
| 4 | M3×12 button-head screws (ISO 7380) | bezel and board into the standoff inserts |
| 3 | M3×8 button-head screws (ISO 7380) | from inside the case, through the floor into the hinge flange |
| 2 | M3×10 socket-head (ISO 4762) or button-head screws | hinge: through the end caps into the barrel inserts |
| 4 | M3 flat washers, 0.5 mm thick (DIN 125 / ISO 7089) | 2 under the hinge screw heads, 2 as friction washers between each cap and barrel end |

Screw lengths are chosen so each screw ends inside its insert:
- **Case screws:** an M3×12 reaches 4.4 mm into the standoff insert.
- **Hinge mounting screws:** an M3×8 reaches 6 mm into the flange, past the end of its insert.
  The pocket is 7 mm deep, so it doesn't bottom out. An M3×10 would bottom out.
- **Hinge screws:** an M3×10 reaches 4.9 mm into the barrel insert. An M3×12 would bottom out in the
  pocket before it clamped, so don't use one.

## Assembly

1. Press the inserts into the four standoffs, the two barrel ends and the three flange pockets
   with a soldering iron. Stop
   when each insert sits flush. The pockets are 7 mm deep, 1.3 mm longer than the insert, so
   melted plastic has somewhere to go.
   - Each standoff is Ø8 mm and joined to the two walls behind it, leaving at least 1.7 mm of
     plastic around the insert.
   - The barrel ends leave 2.7 mm around each insert.
2. Screw the hinge to the case back:
   - Set the flange against the back, its holes lined up with the three floor holes.
   - Drive the M3×8 screws from inside the case.
   - Do this before the board goes in, because the board covers the screw heads. The heads stand
     1.65 mm off the floor, leaving 5.3 mm of the 7 mm space under the board.
3. Set the board on the standoffs, display up.
4. Put the bezel on and screw it down through the board's corner holes.
5. Hang the case on the base:
   - Drop the barrel between the two end caps. Each cap leaves a 0.6 mm slot at the barrel end.
   - Slide a friction washer into each slot, lined up with the insert. Tweezers help.
   - Put a washer on each M3×10 screw and drive it through the cap and the friction washer into
     the barrel's insert. Reach the screws with a hex key from the side, in the gap between the
     case back and the plate.
   - Tighten both screws evenly until the case holds its angle. The screws clamp each cap, friction
     washer and barrel end together, and that friction holds the tilt.
   - Stop as soon as it holds. The friction washers fill the gap, so the caps barely flex.
     Without them, tightening bends the caps toward the barrel and can crack them at the base.
   - Tilting turns one screw slightly tighter and the other slightly looser. If they work loose
     over time, add a drop of medium threadlocker once the stiffness is right.
   - The case tilts about 36° either way from parallel with the printer face. It stops when the
     case back meets the edge of the base plate.
6. Stick the base to the printer:
   - Wipe the printer panel and the plate with isopropyl alcohol.
   - Cover the whole back of the plate with VHB tape and press it on hard for 30 seconds.
   - Let the tape cure for a day before tilting the case hard.

## Print

Open `cyd-tilt-mount.3mf` in Bambu Studio. It holds only the parts, no printer or filament settings, so Bambu Studio may ask whether to load it as geometry only: say yes, then pick your printer, filament and the settings below. The STLs are in the same orientation, for printing one part again.

- **Bezel:** print it face down. It needs no supports.
- **Back shell:** print it floor down. It needs no supports.
  - The standoffs, insert pockets and screw holes all build straight up.
  - The USB slot is open at the top.
- **Hinge:** print it with the flange face down. It needs no supports.
  - The neck rises from the flange, and the barrel's outer half is a dome, so nothing overhangs.
  - The barrel-end insert holes are Ø4, which prints cleanly lying sideways.
  - The flange face comes off the bed flat, so it seats flat against the case back.
- **Base:** print it flat with the taped face down. It needs no supports. The bed side comes out
  flat and smooth, which is what VHB tape needs.
- The front and back outer edges are 1 mm, 45° chamfers rather than rounds. A chamfer on an edge
  that sits on the bed prints as a clean 45° slope. A round there curls up at the first layers.
- Black or grey PETG or ASA is closest to the stock screen. Both hold up near the printer's warm
  panels; PLA can creep under the hinge clamp and the tape over time.
- For strength, use 4 walls and 30–40% gyroid infill on the hinge, back shell and base. The hinge
  loads run through the walls of the neck, barrel and caps.
  - The hinge clamp pulls the barrel inserts along the layers.
  - The neck and the cap roots are filleted where they meet their flange and plate.

## Fit

- **Board:** the outline and corner holes follow the published drawing: 86 × 50 mm, with Ø3.2
  holes 4 mm in from each edge, spaced 78 × 42 mm
  ([mischianti.org](https://mischianti.org/esp32-2432s028-cheap-yellow-display-high-resolution-pinout-datasheet-schema-and-specs)).
- **Window:** placed from typical 2.8″ LCD module figures, not measured on this board. If the
  window clips the picture, measure your board and set `aaX`.
- **USB slot:** sized to cover both ports of the two-USB board. If it ends up at the wrong end for
  `PANEL_ROTATION=1`, mirror the bezel and back shell on X.

| Parameter | Default | Meaning |
|---|---|---|
| `lcdT` | 4 mm | PCB front face to the LCD glass. This sets how hard the bezel presses on the glass. |
| `backD` | 7 mm | space under the board for the ESP32, USB, SD card and JST plugs |
| `aaL` × `aaW` | 57.6 × 43.2 mm | the LCD's lit area |
| `aaX` | −2.8 mm | how far the lit area's centre sits from the board's centre along its length; negative is toward the SD-card end |
| `winM` | 1.5 mm | how far the window extends past the lit area on each side |
| `usbY`, `usbW`, `usbH` | 0, 36, 5 mm | USB slot position, width and depth |
| `insDia`, `insD` | 4.0, 7 mm | heat-set insert hole diameter and depth. Depth is insert length plus about 1 mm. If inserts go in too hard, try 4.2 mm |
| `soD` | 8 mm | standoff diameter around the insert |
| `flW`, `flT` | 20, 2 mm | hinge flange width and thickness |
| `mS` | 20 mm | hinge mounting screws sit at the centre and this far either side of it |
| `yh` | 0 mm | hinge axis height on the case. 0 is the middle; positive moves it toward the top |
| `hOff` | 8 mm | case back to hinge axis. More gives more tilt, and the case sits further off the printer |
| `pD` | 8.5 mm | hinge axis to the front of the base plate. More gives more tilt |
| `hIn` | 6 mm | how far in from each side of the case the end caps sit. The barrel is 69.4 mm long by default |
| `Rk` | 5 mm | hinge barrel and end-cap radius |
| `hg` | 0.6 mm | gap between each barrel end and its end cap: a 0.5 mm friction washer plus 0.1 mm clearance. Match it to your washers |
