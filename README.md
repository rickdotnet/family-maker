# Family Maker

Family Maker is a cozy, colorful 2D pretend-play game for kids, built with [b2d](https://github.com/bjarneo/b2d). Create families of girls, boys, and pets, then move them around a little neighborhood of four houses, a schoolhouse, and a sunny park. Everyone has a name, and the characters have little needs you can help with.

## Features

- **4-house neighborhood.** The Neighborhood Street shows four different pastel houses: Peachy Cottage, Mint Farmhouse, Lavender Townhouse, and Sunny Bungalow. Click a house to look inside it.
- **Cutaway homes.** Each home is a two-story cutaway with bedrooms, a bath, a kitchen, a sofa, a toy rug, stairs, and a front yard with a puppy bowl.
- **Schoolhouse.** A cutaway school with a classroom, art and lunch areas, a library, a music and science room, and a playground. Click the chalkboard to open the **math sheet**, a small addition and subtraction game that earns Gold Stars.
- **Sunny Park.** A treehouse with a slide and swing, a picnic blanket, benches, a duck pond, an ice cream cart, and a puppy lawn.
- **Family Car with a 6-destination picker.** Drag characters into the car, then click the loaded car to choose where to drive: any of the 4 houses, the School, or the Park. Only the riders travel, so you can set up playdates.
- **School Bus.** Call the bus with its top-bar button. Load riders, then click the bus or its green GO badge to ride between home and school. The bus waits patiently and never leaves on its own.
- **Character Maker.** Make each family member a Girl, Boy, or Pet (Puppy or Kitty). You can change age, hair, colors, outfits, and accessories, and each house can have up to 9 members. Click the name pill to type a name, or use the dice to pick a new one.
- **Pull-out Character Tray.** Tap the tab at the bottom of the screen at Home, School, or the Park to open the tray. It has tabs for all 4 houses and shows named portraits, with a green dot marking anyone already in the current scene. Drag anyone out into the scene, or drop someone on the tray to send them back home.
- **Day/Night, palettes, and backdrops.** Switch between day and night, cycle through 4 color palettes, and choose the Suburb, City, or Farm backdrop. Each house remembers its own palette and backdrop.
- **Auto-save.** Progress is saved automatically to `save.txt` in the app's data folder (`~/.local/share/Family Maker/` on Linux) and loaded again on the next launch.

## Controls

| Input | Action |
| --- | --- |
| Drag a character | Move them, or drop them on a spot, the bus, or the car |
| Drop a character on the tray | Send them back to their own home |
| Right-click a character or their thought bubble | Gently dismiss their need |
| Click the sun/moon, or press **N** | Toggle Day/Night |
| **P** | Next color palette |
| **B** | Next backdrop (Suburb, City, Farm) |
| **S** | Call the School Bus |
| **M** | Open the Character Maker |
| **Tab** | Cycle Home, School, Park, Neighborhood |
| Top icon bar | Day/Night, palette, backdrop, Neighborhood, School, Park, School Bus, Character Maker (plus the Math Sheet at School) |
| Click a house on the Neighborhood Street | Look inside that house |
| Click a loaded Family Car | Open the 6-destination picker |
| Click the chalkboard at School | Open the math sheet |
| **Esc** | Close the Character Maker or math sheet |

## Build and run

You need the [Blood](https://github.com/anomalyco/blood) toolchain. The b2d dependency is fetched automatically from the version pinned in `package.lock`.

```sh
blood build --release
./family_maker
```

`blood check` type-checks the project without producing a binary.

## Headless screenshots and self-test

Setting the `FAMILY_SCENE` environment variable loads a fixed scene for screenshots and turns off loading and saving, so the results are repeatable:

| `FAMILY_SCENE` | Scene |
| --- | --- |
| `v5_neighborhood` | Neighborhood Street |
| `v5_car_picker` | Home with the Family Car destination picker open |
| `v5_tray_open` | Sunny Park with the Character Tray open |
| `v5_playdate` | A playdate at House 2 |
| `v5_school` | Schoolhouse |
| `v5_preview` | Scripted preview sequence |
| `v5_selftest` | Logic self-test that draws PASS/FAIL lines on the frame |

```sh
FAMILY_SCENE=v5_selftest B2D_SHOT=30:selftest.png ./family_maker
```

## Project layout

| File | Contents |
| --- | --- |
| `src/main.blood` | Entry point, main loop, auto-save |
| `src/world.blood` | Types, layout constants, town roster, sounds |
| `src/sim.blood` | Input, drag and drop, car and bus trips, needs |
| `src/tray.blood` | Family Car destination picker and Character Tray |
| `src/maker.blood` | Character Maker overlay |
| `src/math_sheet.blood` | Math sheet mini-game |
| `src/render.blood`, `src/school_render.blood`, `src/park_render.blood`, `src/street_render.blood` | Scene rendering and HUD |
| `src/theme.blood` | Palettes, day/night blending, backdrops, character drawing |
| `src/save.blood` | Save format, loading, and auto-save |
| `src/scenes.blood` | Headless `FAMILY_SCENE` presets and self-test |
| `src/kit.blood` | Sound synthesis and bloom helpers |
