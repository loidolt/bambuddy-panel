# CYD printer corner mount

A tilting case for the ESP32-2432S028R ("Cheap Yellow Display"). It goes on the upper-right front
corner of an X1C or H3C, across from the stock screen. The hinge follows the stock screens: a
barrel across the middle of the case's back, on a short neck, turning between two round end caps
on the base. The barrel is its own part, glued into a recess in the case back, so every part prints
without supports.

The barrel and end caps sit 6 mm inside the case outline. The base plate is just inside it too.
Looking at the display, you see the case and not the hinge. Swing the bottom out to tilt the
display up toward you.

![hinge from below](preview-hinge.png)

![preview](preview.png)

## Parts

| File | What it is |
|---|---|
| `cyd-bezel.stl` | Front bezel. The window frames the LCD's lit area, and four posts clamp the board at its corner holes. Each post is joined into its corner of the bezel wall, as the standoffs are in the back shell. |
| `cyd-back-shell.stl` | Back shell. It has four standoffs with heat-set inserts, a USB slot in the right end and a 1 mm recess across the middle of the back that the hinge flange is glued into. |
| `cyd-hinge.stl` | Hinge: the barrel on a short neck, with a 20 mm flange that is glued into the case back. It has an insert in each barrel end for the hinge screws. |
| `cyd-tilt-base.stl` | Base: an 86.6 × 50.6 mm plate, 2 mm inside the case outline, with two round end caps that hold the barrel. Tape the whole plate to the printer with VHB. |
| `cyd-tilt-mount.3mf` | All four parts on one 256 mm plate (X1C, H2, H3C), each already lying in its print orientation. Open it in Bambu Studio and slice. |
| `cyd-tilt-mount.step` | All four parts in the assembled position |
| `cyd-tilt-mount.sc` | Editable SolidCraft design |
| `knuckle-v3/`, `slide-in-v2/`, `wedge-v1/` | Earlier versions (v3: same case, two short knuckles instead of the barrel) |

## Hardware

All threads are M3, in brass heat-set inserts: the standoffs and the barrel ends, the joints you
may undo later. The hinge goes on once, so it is glued to the case back. Use two-part epoxy; it
bonds PETG and ASA. On ASA, ABS cement or CA glue works too.

| Qty | Part | Used for |
|---|---|---|
| 6 | M3 heat-set inserts, standard size: 5.7 mm long, 4.6 mm OD, in a 4.2 mm hole | 4 in the back-shell standoffs, 1 in each end of the barrel |
| 4 | M3×10 socket-head screws (ISO 4762) | bezel and board into the standoff inserts, heads sunk in the bezel |
| 2 | M3×10 button-head screws (ISO 7380) | hinge: through the end caps into the barrel inserts |

Screw lengths are chosen so no screw bottoms out:
- **Case screws:** an M3×10 socket head reaches 5 mm into the standoff insert. An M3×12 would
  bottom out in the pocket.
- **Hinge screws:** an M3×10 reaches 5.85 mm into the barrel's 7 mm insert pocket, 5.25 mm of it
  in the insert. An M3×12 would bottom out in the pocket before it clamped, so don't use one.

## Assembly

1. Press the inserts into the four standoffs and the two barrel ends with a soldering iron.
   - Each hole has a shallow Ø5.4 mm, 0.6 mm deep pocket around its mouth. Stop when the insert
     sits flush with that pocket's floor, 0.6 mm below the face.
   - The plastic the insert pushes up then stays in the pocket, below the face. Otherwise it
     stands proud of the standoff tops and holds the board up, so the bezel doesn't close, or it
     rubs on the end caps of the hinge.
   - If a ridge still stands proud, shave it flat with a knife before assembling.
   - The holes are 7 mm deep, 1.3 mm longer than the insert, so plastic pushed ahead of the insert
     has somewhere to go at the bottom too.
   - Each standoff is Ø8 mm and joined to the two walls behind it, leaving at least 1.7 mm of
     plastic around the insert.
   - The barrel ends leave 2.7 mm around each insert.
2. Glue the hinge to the case back:
   - The flange drops 1 mm into a recess in the back. The recess locates it, so the barrel ends
     up square and centred. There is 0.2 mm all round for glue.
   - Dry-fit it first. Then scuff the flange face and the recess floor with sandpaper and wipe
     both with isopropyl alcohol.
   - Spread epoxy thinly over the recess floor, press the flange in and wipe off what squeezes
     out. Don't let glue reach the barrel.
   - Lay the case back up with a weight on the flange and let it cure fully, a day for most
     epoxies, before hanging the case.
   - Inside, a 1 mm pad over the recess keeps the floor 2 mm thick there. It leaves 6 mm of the
     7 mm space under the board.
3. Set the board on the standoffs, display up.
4. Put the bezel on and screw it down through the board's corner holes. The screw heads sit in
   flat-bottomed pockets, 0.2 mm below the face.
5. Hang the case on the base:
   - Drop the barrel between the two end caps. There is 0.15 mm of play at each end.
   - Drive an M3×10 screw through each cap into the barrel's insert. Reach the screws with a hex
     key from the side, in the gap between the case back and the plate.
   - Tighten both screws evenly until the case holds its angle. The screws clamp each cap against
     its barrel end, and that plastic-on-plastic friction holds the tilt.
   - Stop as soon as it holds. Closing the 0.15 mm play bends each cap only slightly. Tightening
     well past that bends them further and can crack them at the base.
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

- **Bezel:** print it face down. It needs no supports. The screw-head pockets open on the bed.
  Their floor, 3.2 mm up, is a 1.4 mm wide ring around the screw hole that prints as a short
  overhang.
- **Back shell:** print it floor down. It needs no supports.
  - The standoffs and insert pockets build straight up.
  - The hinge recess is on the bed side. The floor above it bridges its 20.4 mm width. The
    bridged face comes out slightly rough, which suits glue.
  - The USB slot is open at the top.
- **Hinge:** print it with the flange face down. It needs no supports.
  - The neck rises from the flange, and the barrel's outer half is a dome, so nothing overhangs.
  - The barrel-end insert holes are Ø4.2, which prints cleanly lying sideways.
  - The flange face comes off the bed flat, so it seats flat on the recess floor.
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
| `aaX` | −1.8 mm | how far the lit area's centre sits from the board's centre along its length; negative is toward the SD-card end |
| `winM` | 1.5 mm | how far the window extends past the lit area on each side |
| `cbD`, `cbH` | 6.2, 3.2 mm | screw-head pocket diameter and depth, for M3 socket heads (Ø5.5 × 3 mm) |
| `bpD` | 7.2 mm | bezel post diameter around each screw: `cbD` plus 1 mm, for a 0.5 mm wall round the pocket |
| `usbY`, `usbW`, `usbH` | 0, 36, 5 mm | USB slot position, width and depth |
| `insDia`, `insD` | 4.2, 7 mm | heat-set insert hole diameter and depth. Depth is insert length plus about 1 mm. If inserts go in too hard, try 4.3 mm; if they spin, 4.1 mm |
| `relD`, `relH` | 5.4, 0.6 mm | relief pocket at each insert hole's mouth, `insDia` plus 1.2 mm wide. It holds the plastic the insert pushes up below the face |
| `soD` | 8 mm | standoff diameter around the insert |
| `flW`, `flT` | 20, 2 mm | hinge flange width, and its thickness below the case back. The flange is `recD` thicker, the part that sits in the recess |
| `recD`, `glcl` | 1, 0.2 mm | depth of the hinge recess in the case back, and the glue gap round the flange |
| `yh` | 0 mm | hinge axis height on the case. 0 is the middle; positive moves it toward the top |
| `hOff` | 8 mm | case back to hinge axis. More gives more tilt, and the case sits further off the printer |
| `pD` | 8.5 mm | hinge axis to the front of the base plate. More gives more tilt |
| `hIn` | 6 mm | how far in from each side of the case the end caps sit. The barrel is 70.3 mm long by default |
| `Rk` | 5 mm | hinge barrel and end-cap radius |
| `hg` | 0.15 mm | play between each barrel end and its end cap. The hinge clamp closes it by bending the caps, so more play makes assembly easier but bends them further |
