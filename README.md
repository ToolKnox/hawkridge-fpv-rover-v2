# 3D Printed FPV RC Tank Rover V2

![Photo of the finished rover on a concrete path: black printed body with vented top cover and a white dome on top, between two tracks of black printed links with blue rubber pads](images/cover.jpg)

A 3D printed tracked rover you drive through its own camera. Two 540 brushed motors turn the tracks through printed 4:1 bevel gears, a micro servo tilts the front camera, and a small switch lets you flip to a rear camera from the transmitter. Video goes out on 5.8 GHz to FPV goggles. There is no microcontroller and no code: a hobby RC receiver drives the speed controllers, the servo and the camera switch, and the transmitter mixes the two tracks so the right stick steers it like a tank.

Remix of [3D Printed FPV Rover V2.0](https://www.instructables.com/FPV-Rover-V20/) by markus.purtz, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

This rover needs no code: the RC receiver drives the speed controllers, the servo and the camera switch. The 22 print files this guide uses are in `print-files/`. The 9 alternative print files (2:1 gears, wide tracks, taller inner frames) and the author's radio model file `rover v2.0.eepe` are in `source/upstream/files/`, unchanged. Six upstream file names contained `:` (the 2:1 and 4:1 bevel gears), which Windows and zip downloads cannot store, so this repository names them with `-` instead (for example `big bevel gear 4-1 V1.3.stl`); the file contents are unchanged and the mapping is listed under `renamed_in_this_repository` in `docs/upstream-mirror-manifest.json`.

### 1. How it works

The rover is a printed body between two track frames. Each track has its own 540 brushed motor. The motor drives a small bevel gear, which turns a big bevel gear on the rear sprocket (4:1). Eight road wheels on ball bearings carry each track, and a front sprocket guides it. Each track is 32 printed links joined with M3 x 14 screws.

There is no microcontroller and no code. A hobby RC receiver drives everything directly:

- Channel 1 and channel 2 each drive one brushed speed controller (ESC). The transmitter mixes them, so the right stick drives forward and back and turns the rover on the spot like a tank.
- Channel 3 (the left stick, which does not spring back) moves a 9 g servo that tilts the front camera.
- Channel 5 (switch SwA) flips a small video switch between the front and the rear camera.

The selected camera feeds a 5.8 GHz video transmitter under the top cover. You watch the picture in 5.8 GHz FPV goggles. One 2S LiPo powers the rover. The ESCs make 5 V for the receiver, the servo, the fans and the cameras.

This guide builds one version of the original design: the normal-height inner frames (v1.5), the 4:1 bevel gears and brushed 540 motors, as in the author's own build. The 2:1 gears, wide tracks and taller inner frames are in this repository (`source/upstream/files/`) as alternatives.

### 2. Set up the radio first

These steps are for the FlySky FS-i6X with the FS-iA6B receiver. Do them on the bench before the receiver goes into the rover, with no motors connected.

1. Bind the receiver: plug the bind plug into the B/VCC port, power the receiver from a 5 V servo lead, hold BIND while you switch the transmitter on, then remove the plug and power-cycle both.
2. Make a new model in System setup and give it a name.
3. In Functions setup, open Elevon and switch it on. Elevon mixes channels 1 and 2. On this rover, the right stick then drives both tracks: forward/back moves both, left/right turns them against each other.
4. In Functions setup > Aux. channels, set channel 5 to SwA. This switch picks the camera.
5. Channel 3 is the throttle stick. It does not spring back, so it holds the camera tilt where you leave it. The transmitter warns at power-on if this stick is not at the bottom. Move it down, then tilt the camera once the rover is running.
6. Set the failsafe. Open Functions setup > Failsafe. Set channels 1 and 2 to the stick-centre position, so both ESCs stop when the signal is lost. The receiver holds the last command by default, and a rover that keeps driving after a signal loss is the main risk of this build. Test it in section 12.
7. Optional: put dual rates and expo on SwD for gentler steering while you learn to drive.

The author's original Taranis/OpenTX model file (`rover v2.0.eepe`) is in this repository (`source/upstream/files/`) for OpenTX or EdgeTX radios with a PWM receiver. It uses the same channel plan: right stick drives, left stick tilts, switch A picks the camera.

### 3. Print the parts

The author printed the body and frames in PETG and the track links in PLA. PLA also works for the body. Print the small bevel gears as strongly as you can: 100 % infill, in nylon if your printer handles it, otherwise PETG. Print the rubber track pads in TPU 95A.

| Part (file) | Qty | Notes |
|---|---|---|
| body rover V1.3 | 1 | needs support |
| outer frame V1.3 | 2 | |
| inner-frame-left-v1.5, inner-frame-right-v1.5 | 1 each | |
| front main cog V1.3 | 2 | |
| rear main cog V1.3 | 2 | needs support |
| small cog V2 | 16 | road wheels, 8 per side |
| big bevel gear 4-1 V1.3 | 2 | the 4:1 gear set |
| small bevel gear 4-1 V1.1 | 2 | strong material, 100 % infill |
| motor mount V1.3 | 2 | |
| esc mount left V1.2, esc mount right V1.2 | 1 each | |
| front cover V1.3 | 1 | needs support |
| rear cover V1.2 | 1 | |
| top parts V1.5 | 1 | top cover, two-part locks, VTX bracket |
| camera mount main, left, right V1.1 | 1 each | front camera tilt holder |
| led mount V1.2 | 1 | fills the second front opening |
| tow-bar plug V1.2 | 1 | closes the tow-bar hole |
| track V1.3 | 64 | 32 per side |
| rubbertrack V1.2 | 32 to 64 | TPU; the author glued one on every second link |

### 4. Motors and bevel gears

1. Press two M3 nuts into the hex pockets of each motor bracket.
2. Fix each motor to its bracket with two M3 x 10 button head screws into the threaded holes on the motor face.
3. Press an M2 nut into the side pocket of each small bevel gear and push the gear onto the motor shaft. Start an M2 x 6 screw into the nut as a set screw, but do not tighten it yet. You set the gear mesh in section 6.
4. Take the fan off each heatsink and keep it and its screws. Clamp the heatsink around the motor can. If the fan holder ears of the heatsink are in the way in the frame, cut them off with the flush cutter.

### 5. Sprockets and road wheels

1. Press one 6802 bearing (15 x 24 x 5 mm) into each side of every main sprocket: two per sprocket, eight in total.
2. Press one 688 bearing (8 x 16 x 5 mm) into each of the 16 road wheels.

### 6. Track frames

Do this twice, once for each side.

1. Screw the 30 mm fan from the heatsink set into the fan opening of the inner frame with two M3 x 12 button head screws. It must blow air into the rover; the arrow on the fan frame shows the airflow.
2. Set the ESC switch to ON and fix it inside the frame with hot glue: the battery plug is the on/off switch of this build. Stick the ESC to the frame with a thick double-sided foam pad, then hold it down with the ESC bracket and two M3 x 8 countersunk screws.
3. Plug the motor into the ESC, set the motor bracket into the frame and fix it with two M3 x 8 countersunk screws.
4. Put the road wheels and the two main sprockets into the outer frame, then set the inner frame on top so it captures them.
5. Fix the big bevel gear to the rear sprocket with an M3 x 10 button head screw.
6. Slide the small bevel gear along the motor shaft until it meshes with the big gear with a hair of play, then tighten the M2 set screw on the flat of the shaft.

### 7. Body, cameras and tilt

1. Press twelve M3 nuts into the pockets along both sides of the body. The long frame screws go into these.
2. Glue ten 4 x 2 mm magnets into the holes in the body ends with CA glue. They hold the front and rear covers. Check the poles against the cover magnets before the glue sets (section 9).
3. Centre the servo with the transmitter (left stick in the middle), fit the horn, then cut one mounting ear off the servo case with the flush cutter so it fits its pocket. Hot-glue it into the body.
4. Fix the front board camera into the camera holder with four M2 x 6 screws. Push the LED mount into the second opening. Put the left bracket on the far side of the LED mount, set the camera holder into it, push the right bracket onto the other side of the holder, and hot-glue both brackets to the body. The holder must still tilt freely.
5. Bend a Z at each end of a 45 mm piece of 0.8 mm spring wire and link the servo horn to the camera holder. Move the left stick and check the camera tilts over its whole range without binding.
6. Hot-glue the rear camera into its slot in the rear wall, and the video switch to the right of the front camera.

The author's LED mount was made for an LED light that he never wired. This build leaves it unpowered.

### 8. Top cover

1. Glue the two-part locks together: a magnet in each part, the L-shaped part pushed into the other so the magnets hold, then glue the lock to the back of the top cover. Use four 4 x 2 mm magnets.
2. Hot-glue the 40 mm fan under its grille.
3. Glue the VTX bracket under the top cover and put the VTX in it. Both VTX picks have a small MMCX antenna socket, not SMA. Click the MMCX end of the 15 cm pigtail onto the VTX, screw the antenna onto the SMA end of the pigtail, and hot-glue the antenna into the round ring of the top cover with its connector pointing down. Never power the VTX without the antenna connected: it can burn out the transmitter.

### 9. Wiring

Plug both ESC leads into the receiver. Both ESCs have a 5 V regulator (BEC). Use only one: pull the red wire out of the second ESC's plug with a needle and tape it back. All other 5 V parts take power from the receiver's +/- pins, which are joined inside the receiver.

| From | To | Notes |
|---|---|---|
| Battery (XT60) | XT60 Y lead | the battery plug switches the rover on and off |
| Y lead, male 1 | left ESC power input | fit XT60 to the ESCs if they came with other plugs |
| Y lead, male 2 | right ESC power input | |
| Left ESC servo lead | receiver CH1 | |
| Right ESC servo lead | receiver CH2 | red wire pulled out of this plug |
| Tilt servo | receiver CH3 | |
| Video switch control lead | receiver CH5 | |
| Two heatsink fans + 40 mm fan | receiver CH6 + and - | a cut-open servo extension lead; signal wire not used |
| Rear camera power | receiver + and - (5 V) | via a servo extension lead |
| Step-up module input | battery, soldered to the Y lead | set the output to 12.0 V first |
| Step-up module output | front camera power | only for a 12 V camera; a 5 V camera goes on the receiver bus |
| Front camera video | video switch input 1 | |
| Rear camera video | video switch input 2 | |
| Video switch output | VTX video input | |
| VTX power | battery, soldered to the Y lead | both VTX picks take 7-26 V; a 2S pack gives 7.4-8.4 V |

All grounds must meet: the camera, switch and VTX grounds join the battery minus through their leads. Insulate every joint with heat-shrink.

Before the cameras go on: connect the battery with the tracks off the ground, measure 5 V on a free receiver pin and 12.0 V on the step-up output, then unplug the battery and connect the cameras.

### 10. Assemble the rover

1. Put a 2S LiPo flat into the body bay. A hard-case 2S pack up to 140 x 48 x 26 mm fits.
2. Hold each track frame against the body and fix it with six M3 x 50 socket head screws through the outer frame, the inner frame and into the body nuts.
3. Glue a magnet into each magnet hole of the front and rear covers and of the tow-bar plug, poles matching the body magnets. The covers and the top are held by magnets only.

### 11. Tracks

1. Lay out 32 links per side. Join them with two M3 x 14 socket head screws per link: 64 screws per track.
2. Glue a TPU pad on every link, or on every second link, with CA glue.
3. Close each track loop around its sprockets and road wheels with the last two screws.

### 12. First drive

1. Lift the rover so the tracks are off the ground. Switch the transmitter on with the left stick down, then plug in the battery.
2. Push the right stick forward. Both tracks must run forward. If one runs backwards, reverse that channel in Functions setup > Reverse. If forward and turning are swapped, swap the CH1 and CH2 plugs.
3. Test the failsafe: with the tracks running slowly, switch the transmitter off. Both tracks must stop. If they keep running, set the failsafe again (section 2).
4. With the antenna connected, set the VTX to a free channel and the lowest power your local rules allow, put the same channel on the goggles, and check both cameras with SwA.
5. Drive on the floor first. Check the motors after a few minutes: warm is fine, too hot to touch means stop and let them cool.
6. Stop and recharge when the pack reaches 7.0 V (3.5 V per cell). Below that the video transmitter can drop out and the LiPo is damaged.

Charge the LiPo only on a balance charger, outside the rover, on a fire-safe surface. Never leave it charging alone.

### 13. Troubleshooting

- One track jumps or clicks: the bevel gears mesh too loosely. Move the small gear closer and tighten the set screw on the shaft flat.
- A track runs while the stick is centred: re-centre the trims, then calibrate the ESC neutral as its manual describes.
- The receiver resets when the motors start: a weak battery, or both BECs connected. Check that the red wire is pulled from one ESC plug.
- No picture: check that the pigtail is clicked onto the VTX, the VTX and goggles channel, the camera power (5 V or 12 V as the camera's label says) and the switch input/output leads.
- The picture is fine on the bench but breaks up when driving: mount the antenna upright and away from the motor wires.
- The camera does not tilt: the wire link binds. Bend the Z ends a little wider and check that the holder turns freely without the link.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-fpv-rover-v2/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=fpv-rover-v2)
- [Bill of Material (PDF)](docs/3D%20Printed%20FPV%20RC%20Tank%20Rover%20V2%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/3D%20Printed%20FPV%20RC%20Tank%20Rover%20V2%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 22 print files (STL) this build uses: body, normal-height inner frames v1.5, outer frames, sprockets, road wheels, 4:1 bevel gears, motor and ESC mounts, covers, top parts, camera mounts and the track links with their rubber pads, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2018-06-14`): in `files/` all 31 STL files (including the 2:1 gears, wide tracks and taller inner frames) and the author's Taranis/OpenTX model file `rover v2.0.eepe`; the author's step photos in `images/`. Names with `:` are written with `-`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: markus.purtz, 3D Printed FPV Rover V2.0 - https://www.instructables.com/FPV-Rover-V20/ (Instructable `Instructable, published 2018-06-14`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, radio model file and photos were published by markus.purtz under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). It builds on Drogerdy and Drogerdy 2.0 by timmiclark (CC BY-SA). This remix is shared under the same licence: credit the original authors, non-commercial use only, and share changes under the same terms.

Changes in this repository: one build version chosen and explained (normal-height frames, 4:1 gears, brushed 540 motors), a Bill of Material with US-available parts and every screw size and bearing named, current radio gear (FlySky FS-i6X with a PWM receiver) with the tank mix and failsafe written out, an MMCX to SMA antenna lead for the video transmitter, a wiring table, first-drive checks and a rewritten build guide. Six file names with `:` renamed to `-`. Print files unchanged.
